处理大数据（比如读百万行日志）时，如何节省内存？

通过传统方式，一次性读到内存，可能直接OOM

```python
# 错误示范：一次性加载所有行到列表
with open('huge.log', 'r') as f:  # 文件对象本身也是迭代器，但readlines则转为可迭代对象
    lines = f.readlines()  # 如果文件有1GB，内存就炸了
    for line in lines:
        process(line)
```

??? tip "生成器 ⊂ 迭代器 ⊂ 可迭代对象"

    ```text
    ┌──────────────────────────────────────────────────────────┐
    │ 可迭代对象：实现 __iter__()                               │
    │                                                          │
    │  ┌────────────────────────────────────────────────────┐  │
    │  │ 迭代器：实现 __iter__() + __next__()                │  │
    │  │                                                    │  │
    │  │  ┌──────────────────────────────────────────────┐  │  │
    │  │  │ 生成器：自动实现迭代器协议                     │  │  │
    │  │  │  - 生成器函数（含 yield）调用后的对象          │  │  │
    │  │  │  - 生成器表达式产生的对象                      │  │  │
    │  │  └──────────────────────────────────────────────┘  │  │
    │  │                                                    │  │
    │  │  普通迭代器：list_iterator、map、zip、reverse 等     │  │
    │  └────────────────────────────────────────────────────┘  │
    │                                                          │
    │  普通可迭代但非迭代器：list、dict、str 等                 │
    └──────────────────────────────────────────────────────────┘

    ```

## 惰性求值

生成器通过惰性求值(lazy evaluation): 每次只产生一个值，不保留历史。用 yield 实现的函数返回一个迭代器，每次 next() 时才执行到下一个 yield。

生成器几乎不占内存，适合处理无限流或超大文件。

=== "示例"

    ```python
    def read_large_log(file_path):
        """生成器：每次 yield 一行，内存只存当前行"""
        with open(file_path, 'r', encoding='utf-8') as f:
            for line in f:          # 文件对象本身也是迭代器，逐行读取
                yield line.strip()  # 返回一行，然后暂停，等待下次调用

    # 使用生成器处理百万行日志
    for log_line in read_large_log('huge.log'):
        if 'ERROR' in log_line:
            print(log_line)  # 每次只处理一行，内存占用极小
    ```

=== "直接使用"

    ```python
    with open('huge.log', 'r') as f:  # 文件对象本身也是迭代器
        for line in f:
            if 'ERROR' in log_line:
                print(log_line)
    ```

适用场景

- 读取百万行接口日志
- 分页拉取API数据
- 解析大XML/JSON
- 造大量测试数据

```python
def data_generator(): 
  while True: 
    yield create_row()
```

## 误区

- `yield func`/`yield expr`, 返回None。因此`res2.append(yield i * i)`只会追加None。
- 生成器(`<class 'generator'>`)的遍历方式: `next()`或循环。

```python
testdata = [0,1,2,3,4]
# 1.用列表推导式实现：筛选偶数并平方，得到可直接重复遍历的结果。
res1 = [ i**2 for i in testdata if i%2 == 0  ]
# 2.用生成器表达式实现同样逻辑
# 2.1.错误示范
res2 = []
def gen():
    for i in testdata:
        if i % 2 == 0:
            res2.append(yield i * i)

g = gen()  # 创建生成器对象，函数体还没执行
print(res2)  # 输出[]

for _ in g:  # 开始消费至结束
    pass
print(res2)  # 输出[None, None, None]

# 2.2.生成器表达式
res2 = (i*i for i in testdata if i % 2 == 0)
# 遍历方式如下，一个生成器只会消费一次
print(next(res2))  # 0
for x in res2:
    print(x)       # 4 16
print(next(res2)) # 已经耗尽，再调用抛异常: StopIteration

```
