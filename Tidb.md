

TIDB

> https://www.bilibili.com/video/BV1Ld4y1u7DZ?spm_id_from=333.788.videopod.episodes&vd_source=d1c9ae793872f7c8d666176add13d71b&p=49



**1.why tidb解决了什么问题**

- 分库分表复杂
- 分布式水平扩展、存算分离
- 运维难题（多集群、大表治理、大表加字段慢）
- OLTP + OLAP 一站式产品



**2.tidb 是什么，提供什么能力**

> 分布式存储、OLTP（在线事务处理）、OLAP (在线分析)、水平扩展、存算分离

- 架构



![image-20251215220513502](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765807516_0.png)

​                                                     无状态                                       有状态                                                 无状态

TSO : 全局唯一的事务时间戳 （当前时间 + 自增随机数）



**TIDB特性**

- 闪回表 FlashBack ：可以还原没有被gc的误删表和数据
- 主键自增AUTO_INCREMENT  （AUTO_ID_CACHE设置批量获取范围）
  - 存在Tikv （Region）热点问题：因为id是自增的，连续的，会被分配到同一个或者说第一个Region中，那么其他Tikv （Region）没有在使用，创建表时会默认预分裂8个Region。
- AUTO_RAMDOM
  - 生成id : 最高n位为随机位 + 随机自增数 ，最高位将64位整数划分为2^n个区间，n默认为5
  - 创建表会默认创建2^3个Region，将id 64位整数划分为8个区间（预分裂），与上述生成的随机数匹配区间


- 在线DDL : DML操作不会阻塞DDL执行


  - ddl操作是修改pd节点中表的元数据信息

  - 加索引慢，是因为需要数据重建，在tikv存储索引数据，在pd创建索引的region路由表

- 缓存表：数据直接放在TIDB Server缓存区 （不经常修改、数据量小，读频繁）

- 分区表：将表数据分片 （分区表实际上是在业务层面给底层的Region打上一个大的标签分类，可以提高数据删除、查询的能力）

  > Tidb本身就是分布式分片存储的，为什么还需要分区表呢？
  >
  > - **Region 是存储引擎层的“物理自动分片”，用于实现高可用、弹性扩展和负载均衡；
  >    分区表是 SQL 层的“逻辑显式分片”，用于支持业务语义的数据管理、查询优化和运维操作。**
  >   - 高效删除、数据归档方式
  >   - 加速查询效率，只查询分区相关的Region



**Tidb存储**

![image-20251215225931143](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765810771_0.png)

**Tidb数据行如何映射KV**

- K ： `t{表全局id}_r{行主键id}_{事务开始TSO - StartTs}`
- V : `存储整行数据+NULL标志位+{事务提交时间戳 CommitTs}`



普通索引的数据也是通过KV存储的，其数据结构

> 表的数据可以理解是主键一级索引的存储结构。

- K ： `t{表全局id}_i{索引id}_索引列的值_{行主键id}` ，例如 `t100_i2_男_1`、 `t100_i2_男_15`
- V : `存储整行数据+NULL标志位+{事务提交时间戳 CommitTs}`





**Region** ：最小的数据分片和调度单元 （默认约 96MB）

元数据：

- 数据key的范围 [startKey, endKey)
- 副本列表
- Leader位置

设计的作用：

- 突破单机容量，进行数据分片，分布式存储
- Region多副本机制，增加高可用，避免单点故障
- 避免单个数据分片写入热点问题，增加数据并发写入性能
- 减少数据副本同步的频次，相当于分批次同步 （按照Region为单位同步数据）



Region和SST文件关系

> SST ： 只读、排序、不可变的磁盘文件

**一个 Region 的数据分布在多个 SST 文件中，一个 SST 文件通常只包含一个 Region 的数据。Region 是逻辑分区，SST 是物理存储。**



**PD是如何判断数据在那些Region上**

> PD上维护每张表Region的路由表，数据结构类似B+树，通过二分查找搜索，时间复杂度Log（N），有点像kafka稀疏索引的概念

- 通过Region路由表

  - 每10秒Tikv会定时向PD同步Region信息
  - Tikv上的leader Region每秒会同步一次
  - Region 发生变化（分裂、Leader 变更、副本迁移）时，TiKV 会**立即**向PD更新路由表

  ![image-20251216005404116](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765817644_0.png)

- 通过二级索引查询的话，先根据二级索引的Region路由表，找到Region和数据id，再通过数据id找到主键索引的Region路由表查找





Tidb数据不丢失可靠性

> 同步WAL + 异步批量刷盘

数据先写入WAL(预写日志-有序增量的变更日志)，在写入到MemTable , MemTable满了之后交给异步线程，刷入到磁盘文件，磁盘文件会定时进行小文件合并到大文件，每个SST文件还维护了key的范围索引和布隆过滤器，方便数据查找，判断数据是否在该文件上。

```mermaid
sequenceDiagram
    participant Client
    participant TiDB
    participant TiKV
    participant Disk
    
    Client->>TiDB: UPDATE user SET name=‘abc’ WHERE id=10
    TiDB->>TiKV: Prewrite Request
    TiKV->>Disk: 同步写 Raft WAL (fsync)
    TiKV->>Disk: 同步写 RocksDB WAL (fsync)
    TiKV->>TiKV: 更新 MemTable (内存)
    TiKV-->>TiDB: Prewrite 成功
    TiDB->>TiKV: Commit Request
    TiKV->>Disk: 同步写 Raft WAL (fsync)
    TiKV->>Disk: 同步写 RocksDB WAL (fsync)
    TiKV-->>Client: 事务成功
```



TiFlash列式存储

> 异步复制Tikv的数据到TiFlash，列式存储，读一致性





![image-20251216110903776](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765854545_0.png)

- 磁盘文件合并

![image-20251216110940363](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765854580_0.png)

- 数据查询

![image-20251216111103724](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765854663_0.png)



**rocksdb**

LSM-Tree 日志结构合并树 （**牺牲部分读性能换取极致写吞吐**）批量数据顺序io写，读的时候需要循环过滤，以及后台数据合并

- 目的：将b+树的随机io转化为顺序io，提升写入性能
- 数据文件合并
  - 小文件太多，难以治理
  - 小文件合并，提升查询性能

![image-20251224172808671](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766568488_0.png)





3.执行流程

- TIDB 执行流程

![image-20251215223619846](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765809380_0.png)



- Tikv数据查询流程



4.索引机制

- 索引储存：在TiKv节点中按照Region单元，存储主键索引 （V为数据行）、二级索引（k的末尾有数据行id）

- 索引查询：在PD节点中维护表的主键索引、二级索引的Region路由表，B+树结构，通过二分查找得到索引数据Region位置



5.常见问题



OLTP和OLAP （HTAP）

![image-20251216133607906](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765863368_0.png)

tidb 的HTAP特性

https://baijiahao.baidu.com/s?id=1838422452377167558&wfr=spider&for=pc

> HTAP 是一种“事务 + 分析混合负载”的数据库架构。
>
> 它打破了传统 OLTP（事务）和 OLAP（分析）之间的界限，目标是在 **同一个数据库中同时支持高并发写入和复杂查询分析**，避免部署两套系统、数据同步延迟和一致性风险。

- 行列混合存储
  - TiFlash异步基于主键实时同步Tikv数据，并将其进行列存
  - OLTP、OLAP实现业务隔离
- 自动智能选择存储引擎（Tikv、TiFlash）
- TiDB 支持MPP (支持分布式大规模并行处理，分而治之)
- 读一致性保证？





分布式事务（Percolator 模型）

- 利用一个全局递增的时间戳（Timestamp Oracle, TSO）来定义事务的先后顺序，通过“两阶段提交 + 乐观锁/悲观锁”的混合模型，在数据分片（Region）上记录额外的锁和版本信息，最终实现可扩展的分布式事务。
