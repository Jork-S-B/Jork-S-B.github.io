## 基本概念

- NameServer（命名服务）: 轻量级路由中心，无状态。Broker启动时向其注册，Producer/Consumer启动时从其拉取最新的路由信息（Topic与Broker的映射）。
- Broker（消息代理）: 核心消息存储与转发节点。Master处理读写请求，Slave仅同步Master数据，提供高可用。
- Topic（主题）: 逻辑上的消息集合。生产者在发送时必须指定Topic。
- MessageQueue（消息队列）: Topic下的物理分区，顺序写入、并发读取。RocketMQ的并发吞吐量由Queue数量决定，**一个Queue同一时刻只能被同一个Consumer Group内的一个消费者实例占用**。
- Tag（标签）: 二级过滤标签，方便Consumer根据业务只订阅感兴趣的数据（如订单Topic下的“付款成功”Tag）。
- ProducerGroup（生产者组）: 同一类生产者的集合。事务消息中，若生产者宕机，Broker会回调组内其他实例进行状态回查。
- ConsumerGroup（消费者组）: 同一类消费者的集合。组内消费者分摊Queue消费（集群模式），组间互不干扰。
- Offset（消费位点）: 由Broker（服务端）管理。集群模式下，Group内的每个Queue的消费进度存储在Broker，重启不丢进度。

!!! tip "消费者扩容"

    特性: 一个Queue同一时刻只能被同一个Consumer Group内的一个消费者实例占用。
    
    因此，与Kafka类似，扩容消费者实例的同时需要扩容Queue数量（新建Topic分区），但要注意，动态增加Queue会导致顺序消息乱序（避免动态扩容，配合消费端做幂等控制）。

## 消息传递流程

- 启动时，Broker向NameServer注册路由
- 发送时，Producer拉取路由，根据负载均衡选一个Queue，将消息顺序追加到CommitLog
- 消费时，Consumer拉取路由，通过Queue索引拉取消息，处理完成后提交Offset

```mermaid
sequenceDiagram
    participant P as Producer
    participant NS as NameServer
    participant BrokerM as Broker(Master)
    participant BrokerS as Broker(Slave)
    participant C as Consumer

    Note over BrokerM,NS: 启动阶段: 注册路由
    BrokerM->>NS: 注册Topic路由信息
    BrokerS->>NS: 注册Topic路由信息

    Note over P,BrokerM: 阶段一: 消息发送
    P->>NS: 拉取Topic路由
    NS-->>P: 返回Queue列表与Broker地址
    P->>P: 负载均衡（轮询/哈希）选定Queue
    P->>BrokerM: 发送消息（同步/异步/单向）
    BrokerM->>BrokerM: 1. 顺序写入CommitLog<br>2. 异步构建ConsumeQueue索引
    BrokerM-->>P: 返回消息ID（MsgId）与发送状态
    Note right of BrokerM: 若开启同步复制，等待Slave确认

    Note over BrokerM,C: 阶段二: 消息消费
    C->>NS: 拉取Topic路由
    NS-->>C: 返回Queue列表
    C->>BrokerM: 拉取消息（指定Queue&Offset）<br>或Broker主动推送（长轮询）
    BrokerM-->>C: 返回消息体（含Tag过滤）
    C->>C: 执行业务逻辑
    C->>BrokerM: 提交消费位点（Offset）<br>或发送ACK（集群模式由Broker管理）
```

## 存储与高可用

- 存储结构: 所有消息顺序写入一个物理文件（CommitLog），再异步生成ConsumeQueue（逻辑索引）。这种设计保证了极高的写入吞吐量（远超随机写）。
- 高可用模式
  - 同步复制: Master收到消息后等待Slave写入成功才返回ACK（数据0丢失，但延迟稍高）。
  - 异步复制: Master写入本地即返回ACK（性能极高，异常时可能极少量丢失）。

## 与Kafka对比

### 1.路由发现

RocketMQ: 自研的NameServer，极简的KV存储，无选主逻辑，Broker定时心跳上报。无状态，挂了一台不影响整体路由，部署极其轻量。

Kafka: 依赖ZK或KRaft，维护Controller节点进行Leader选举和集群元数据管理。一旦Controller发生Rebalance，集群会有短暂“不可用”震荡。

结论: RocketMQ去掉了复杂的“共识算法”依赖，牺牲了部分集群自动弹性能力，换来了极致的稳定性和运维友好性。

### 2.队列分配

RocketMQ: 队列数量固定，消费者启动时采用“平均分配”（类似插槽），分配完即固定。新消费者加入或宕机，需停止所有消费者再重平衡（或等待30秒），即“先停再分”。

Kafka: 动态重平衡（Rebalance）。新消费者加入/退出时，消费者组内部“抢着认领”分区，过程中会中断消费（Stop-The-World），但支持分区数动态增加。

结论: RocketMQ牺牲了分区的动态伸缩灵活性，换来了极低的重平衡复杂度和性能开销（避免了Kafka常见的Rebalance风暴）。

### 3.消息确认

RocketMQ: 消费成功后由Broker服务端统一管理Offset（位点），客户端只需发送ACK请求即可。模型清晰，像“取件码”取快递。

Kafka: Offset由消费者客户端自行提交（自动/手动），且支持“至少一次”或“精确一次”的复杂语义，依赖事务日志。

结论: RocketMQ把复杂逻辑收归服务端，消费者变得更“傻”更轻量，消息状态管理极其透明。

### 4.存储模型&适用场景

Kafka 只承诺日志和 offset，重试、事务、延迟、精确一次交给消费组和外部生态（Flink / Connect）；RocketMQ 把这些做成 broker 内置的消息级能力。

适用场景:

- **海量日志、数仓接入、流计算**：Kafka 的分区并行 + 批压缩吞吐上限更高，保留期长、可重放，一次写入多消费组各读各的进度，Flink / Connect / 湖仓生态最全。
- **交易场景（订单、库存）**：看重单条消息的事务语义、延迟投递、失败重试与死信、队列级有序；这些在 RocketMQ 是 broker 内置，在 Kafka 要自建或靠 Flink 补。

总结: Kafka 是“为吞吐与重放优化的分布式日志，语义靠生态补”；RocketMQ 是“把交易需要的消息级语义做进 broker 的队列”。
事件流日志与流计算(数据一到达就处理)选 Kafka，强事务 / 延迟 / 顺序的交易链路选 RocketMQ（且顺序仍只是队列级、有前提）。

??? note "批处理和流处理"

    | | 批处理 | 流处理 |
    | :--- | :--- | :--- |
    | 触发 | 定时调度跑任务（cron/调度系统） | 数据一到达就处理 |
    | 数据形态 | 有界：一天的文件/分区 | 无界：源源不断的事件流 |
    | 延迟 | T+1 小时 / 天 | 秒级 / 分钟级 |
    | 典型引擎 | Hive / Spark batch / 调度作业 | Flink、Spark Structured Streaming、Kafka Streams |

### 5.死信队列DLQ

RocketMQ默认允许重试 16 次（延迟时间递进：10秒、30秒、1分钟、2分钟... 直到2小时），若重试全部失败，这条消息就会被Broker移入DLQ（命名自动生成，如`%DLQ%{ConsumerGroup}`）。

Kafka内置没有DLQ，可通过专用topic实现死信队列。