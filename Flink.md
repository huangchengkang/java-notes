"D:\数禾文档整理\wiki\技术分享\大数据实时计算任务开发分享-v27-20250818_113442.pdf"



# Flink

https://blog.csdn.net/gjhuai/article/details/135544716

![img](https://i-blog.csdnimg.cn/blog_migrate/6f514e4750767abae6ad9b251a4123b9.png)

-----

Flink是一个由java编写的分布式流式处理的框架，用于实时数据流的处理和分析。支持流处理、批处理、有状态计算。

>  流处理就像商场里的电梯，人们不用等待，直接就可以上。（无界数据）
> 批处理就像小区里的直梯，需要等待一段时间，一次能乘坐多个人 （有界数据）
>
> 有状态计算：flink内置了状态管理机制，能保存流计算过程中的中间结果和数据状态。
>
> - 例如计算用户的点击次数，flink能够保存每点击一次的临时结果和数据流的处理状态和位置。



flink应用场景

- 实时数据管道 etl
- 实时指标：实时特征、实时业务报表指标、实时告警指标

![image-20251218130817203](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766034497_0.png)



**执行引擎框架**

![img](https://i-blog.csdnimg.cn/blog_migrate/df5056e5c208e70b962e40ad2d2474a9.png)





**系统架构**

- Job Client : 主要职责是提交任务,一般是应用程序
- JobManager : 主要职责是调度工作并协调任务做检查点
- TaskManager：主要职责是从 JobManager 处接收任务, 并部署和启动任务, 接收上游的数据并处理

![img](https://i-blog.csdnimg.cn/img_convert/c6a35ca087c2a22ffde9443e958450a1.png)

**运行架构**

程序结构

![img](https://i-blog.csdnimg.cn/blog_migrate/7d3ecbcb8d1be158f2825c0b2dfe7b37.png)



并行流计算

![img](https://i-blog.csdnimg.cn/blog_migrate/f8ebb4183dbd2f78a91e989c1822f28e.png)

​                                                    数据源分流 -》过滤转换 -》开窗分组计算 -》输出



**分**：数据在源头（Kafka分区）和计算节点（Key分区策略）被**水平切分**成多个流。

**算**：多个计算节点**同时、独立**地处理自己分配到的那一片数据，进行局部聚合。

**合**：在窗口结束时，所有节点同时完成局部计算，并**根据需要合并局部结果**，得到全局答案。



分布式计算原理：

分流：根据flink任务并行度n，瓜分kafka分区，形成n个并行数据流

分片计算：

- key分区计算
  - 该key的并行任务数量 = 并行度
  - 根据分组的key按照hash取模的方式路由到任务处理器
  - 窗口关闭时直接向任务处理器by key计算结果输出到下游，无需等待其他分片key计算完成
- 全局计算
  - 每个分片任务对分片数据进行分片汇总
  - 窗口关闭时，等所有分片结束后，再汇总计算





时间与开窗

时间：

- Event Time：是事件创建的时间。它通常由事件中的时间戳描述，例如采集的日志数据中，每一条日志都会记录自己的生成时间，Flink 通过时间戳分配器访问事件时间戳。
- Ingestion Time：是数据进入 Flink 的时间。
- Processing Time：是每一个执行基于时间操作的算子的本地系统时间，与机器相关，默认的时间属性就是 Processing Time。



![img](https://i-blog.csdnimg.cn/blog_migrate/0123f9b1f29a9e027e67c1b4665bd2bd.png)

窗口：滚动和滑动状态

![img](https://i-blog.csdnimg.cn/blog_migrate/03dc025f6266615648ff62e3dfaadff7.png)

![img](https://i-blog.csdnimg.cn/blog_migrate/a401c77e20f60a18b83eef1bb36dbd06.png)



Flink CEP : 复杂事件处理

1.计算10秒内，连续输入5次相同弹幕的用户

2.计算10秒内，出现输入出现3次的敏感词的弹幕的用户

3.计算1分钟内，发生事件A且发生事件B



Flink CDC

CDC 是 Change Data Capture（变更数据获取）的简称。核心思想是，监测并捕获数据库的变动（包括数据或数据表的插入、更新以及删除等），将这些变更按发生的顺序完整记录下来，写入到消息中间件中以供其他服务进行订阅及消费。

CDC 技术应用场景非常广泛：

- 数据同步，用于备份，容灾；
- 数据分发，一个数据源分发给多个下游；
- 数据采集 (E)，面向数据仓库 / 数据湖的 ETL 数据集成。



**实时数仓架构**

![img](https://i-blog.csdnimg.cn/blog_migrate/6e09348eb3c5275f33d399b4c04091b1.png)