## 📌 数仓分层

1. 数据湖: 集中存储任意类型的原始数据，结构化和非结构化（如日志、JSON、IoT 数据）都能直接放进去，不要求预先定义好表结构。
2. ODS(Operational Data Store) 贴源层/原始数据层: 把要用到的数据近乎原样地同步进来，保持与源系统基本一致的结构，主要起缓冲、解耦和历史留存的作用。
3. DIM(Dimension) 公共维度层: DWD 和 DWS 的事实数据，把散落在各个业务系统里的描述信息，统一整合、清洗干净，形成标准化的“字典”。
4. DWD(Data Warehouse Detail) 明细层: 过滤、去重、ID转名称等。
5. DWS(Data Warehouse Summary) 预聚合层: 汇总结果转宽表(字段很多，但避免复杂关联查询)，空间换时间。
6. DM(DataMart) 数据集市层: 数据源优先从 DWS 层取数进行汇总，视情况才从 DWD 层取。产出面向分析主题的、结构良好的定制化汇总数据，但通常并非最终bi报表。
7. ADS(应用层) bi报表展示层，以视图或结果表的形式避免复杂运算。

分层本质是“逻辑职责划分”，不是必须物理落成 7 层。

容易混的三组边界

- ODS vs 数据湖：数据湖是存储架构，ODS 是逻辑贴源层；ODS 数据常放在湖里，但湖里还可以有非 ODS 的原始数据。
- DWS vs DM：DWS 偏公共、跨主题预聚合；DM 偏部门/场景定制汇总。业务单一时二者常合并。
- DM vs ADS：DM 是“组织好的分析数据”，ADS 是“最终呈现/接口”。报表简单时 DM 直接当 ADS 用很常见。

即使合并物理层，也建议保留的职责边界：

- 原始留存: 原始数据可追溯，ODS/湖的贴源留存不能省。
- 明细清洗: 明细清洗有统一出口，DWD 的过滤、去重、ID 转名称要集中。
- 维度统一: DIM 可以不放独立层，但公共维表要有唯一出口。
- 汇总复用：DWS/DM 至少有一层承担“避免 ADS 重复复杂关联”的职责。
- 应用呈现: 应用层轻量，ADS 尽量只做展示、接口和权限，不塞复杂清洗逻辑。

实际落地常见形态是：ODS → DWD（含 DIM）→ DWS/DM → ADS，或者更简的 ODS → DWD → ADS/DM。

### Q&A

Q: 表A有日期-YYYYMMDD、金额字段，写SQL：汇总 1 月份总额，计算 2 月环比如: （2 月 - 1 月）/ 1 月。

思路: CTE(group by) + WITH构建临时表，求多月结果集，搭配`CASE WHEN`进行环比计算。

异常场景的考量: 

数据侧

- 数据源如何去重
- 上游的数据同步(尤其ODS到DWD)是否有延迟，延迟是否影响数据准确性，或者导致分子、分母数值为0，分母为0时给默认值还是异常提示（null即可）
- 上下游表模型字段类型与长度是否统一

业务侧

- 业务逻辑的边界值
- 结果四舍五入

逻辑侧

- 涉及年份时跨年计算
- 聚合函数 + 循环时，关注取值正确性

同比用year over year，环比用month over month 或 quarter over quarter 

??? note "练习" 

    === "first"

        ```sql
        with tmp as(
        select sum(amount) amount, to_char(createtime, 'YYYYMM') cycle 
            from tablename
            group by to_char(createtime, 'YYYYMM') --按月份分组
        )
        --取分子分母，感觉语法不对；
        --画环比折线图，而不是计算指定月份环比的场景呢？A: etl加传参？
        select
        NVL((select amount from tmp where cycle = '202601'),0) numberator,
        NVL((select amount from tmp where cycle = '202602'),1) denominator,
        select numberator/denominator rate
        from tmp;
        ```

    === "correct"

        ```sql
        -- 环比折线图，通过lag() OVER(OREDER BY ...)窗口函数实现: 按指定顺序，取当前行“前面第 N 行”的值。
        WITH MONTHLY AS(
            SELECT SUM(AMOUNT) AMT, to_char(createtime, 'YYYYMM') cycle 
                    from tablename
                    group by to_char(createtime, 'YYYYMM') --按月份分组
        ),
        WITH_LAG AS(
            SELECT CYCLE, AMT, LAG(AMT) OVER(ORDER BY CYCLE) AS PREV_AMT
                FROM MONTHLY
        )
        -- NULLIF(a, b): 当 a = b 时返回 NULL，否则返回 a。
        -- 比率一般是3位小数, 如98.9%
        -- 当分母为空，返回null
        SELECT CYCLE, AMT, PREV_AMT, ROUND((AMT-PREV_AMT)::numeric / NULLIF(PREV_AMT, 0)::numeric, 3) AS MON_RATE
        -- ::numeric, PG下做整数除法必须 ::numeric 强转；否则计算结果为0
            FROM WITH_LAG ORDER BT CYCLE;

        ```

    === "pandas版"

        ```python
        # 排序+窗口函数
        monthly = monthly.sort_values('cycle').reset_index(drop=True)
        # shift等价于pg的lag()
        monthly['prev_amt'] = monthly['amt'].shift(1)
        monthly['mom_rate'] = (monthly['amt'] - monthly['prev_amt']) / monthly['prev_amt']
    
        # 或者使用更省事的封装
        monthly['diff'] = monthly['amt'].diff()  # 表示 amt - amt.shift(1)
        monthly['mom_rate'] = monthly['amt'].pct_change()  # 直接获取环比结果
        ```

    | 维度 | 倾向 SQL | 倾向 pandas |
    |---|---|---|
    | 数据量 | 百万级以上 / 内存放不下 | 几万~几十万行，内存轻松容纳 |
    | 计算位置 | 数据本来就在库里，别搬 | 数据在文件/API/多源 |
    | 操作类型 | 过滤、聚合、join、窗口、排序 | 复杂清洗、正则、透视、多表 merge、特征工程 |
    | 下游用途 | BI 工具直连、报表、接口返回 | 建模、可视化、导出 Excel |
    | 复用性 | 视图/物化视图/存储过程被多方复用 | 一次性分析脚本 |
    | 调试迭代 | 逻辑稳定、跑批 | 逻辑频繁改、需要快速试错 |
    | 团队 | 分析师/BI 直接用 | 数据科学家/工程师 |

## 📌 数据仓库

data warehouse，将企业内不同业务系统（如erp、crm）的数据，通过etl（抽取、转换、加载）过程清洗后，按预定义的模型加载。

目的：解决数据孤岛问题，为报表（report）和商业智能（bi）提供标准化的数据源。

侧重于“存”和“看”，供分析和宏观决策。

目标用户：决策者、数据分析师。

输出内容包括：静态报表、可视化大屏、bi仪表盘。

时效性通常为t+1。

??? note "note"

    crm - customer relationship management
    
    erp - enterprise relationship management
    
    scm - supply chain Management
    
    oa - office automation
    
    bi - business intelligence

## 📌 数据中台

data middle platform，强调资产化、服务化。在数仓基础上，通过统一的数据标准、服务接口，将数据封装为api等形式，快速响应前台需求。

目的：解决重复造轮子问题-解决数据复用、业务响应速度的矛盾，实现数据对业务的直接赋能（如实时推荐、精准营销）。

侧重于“用”，数据复用，要求数据能快速转化为业务所需的内容，强调敏捷和实时性。

目标用户：业务人员、前台应用、运营系统。

输出内容包括：数据api、标签服务、实时推荐算法。

时效性通常为t+0，甚至毫秒级实时响应。

## 📌 实时数仓

### 🚁 优先建设实时数仓的场景

如果企业面临的问题纯粹是“速度”问题，而非“管理”问题：

1. 业务场景单一但时效要求极高：如量化交易、网络安全监控、工厂设备预警。
2. 数据量大且需要即时查询：运营人员需要秒级查询当天的多维分析数据，传统数据库查不动。
3. 不需要跨部门复用：数据仅供特定部门使用，不需要封装成API给其他系统调用。

### 🚁 优先建设数据中台的场景

如果企业面临的问题是“效率”和“混乱”问题：

1. 多业务线重复造轮子：A部门和B部门都在开发“用户画像”，浪费资源。
2. 数据口径打架：CEO看到的报表和财务看到的报表数据对不上。
3. 业务系统交互频繁：前台应用(App/Web)需要频繁调用后台数据，且需求变更极快。

### 🚁 融合建设

在建设数据中台时，直接引入实时计算引擎flink，构建实时数据中台。

解决数据标准统一的问题（中台属性），又具备毫秒级业务响应能力（实时数仓属性）。

## 📌 宽表

在数据分析中使用的一种特殊反范式表，通过足够的数据冗余，让用户可以以单表方式了解业务。

比如，订单系统多表left join查询，联合在一起形成一张超多列的宽表。

从业务角度来看，宽表是一个高度内聚的业务实体全景视图，把复杂的技术关联屏蔽在底层，向业务交付高可读、即开即用的“数据产品”。

### 🚁 优势

* 规避分布式系统的join新年瓶颈
* 适配列式存储引擎，相比传统的行式存储，在数据分析时前者效率更高。
* 降低业务侧数据门槛
* 统一指标口径

### 🚁 应用

* 客户数据平台（CDP）：用户画像大宽表
* 业财一体化与精细化运营：全链路交易宽表
* 实时风控与异常检测：流式事件宽表

### 🚁 劣势

* 数据冗余引发的更新异常与运维灾难
* 灵活性陷阱与敏捷悖论
* 超大宽表的数据治理黑洞