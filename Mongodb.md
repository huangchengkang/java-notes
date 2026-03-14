![image-20251217020512686](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765908312_0.png)

![（一）MongoDB 部署模型.png](https://ucc.alicdn.com/pic/developer-ecology/8d6410a662f14d40b165c505ff5722b0.png?x-oss-process=image%2Fresize%2Cw_1400%2Cm_lfit%2Fformat%2Cwebp)

架构

- 复制集（1主多从）

- 分片集群（2 Mongos + n个分片集群 + 每个分片有m个副本）

  ![image-20251217010406333](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765904646_0.png)





优势

- 高并发、高性能、高可用OLTP数据库
- 分布式存储、水平扩展能力强
- 基于JSON的数据结构，与应用程序的对象模型接近，带来开发效率提升，使用简单
- 灵活的动态的数据模型更快响应业务变更



选型考量

- 数据量：超过1亿或者10级别，使用频繁的数据，传统数据库无法水平扩容，及时使用分库分表，维护成本和性能没发和mongodb比
- 数据结构不确定，或者明确多变化。mongodb动态的数据结构可以支持快速迭代，不需要修改表结构
- 高并发读写场景

![临时图.png](https://ucc.alicdn.com/pic/developer-ecology/8c34c730f6b3412abdfcb627398b31f6.png?x-oss-process=image%2Fresize%2Cw_1400%2Cm_lfit%2Fformat%2Cwebp)



**应用场景：电商**

电商场景的特点是：商品信息特别多不好管理，因为不同的商品有非常不同的属性，大 家去过淘宝京东就知道了，信息是包罗万象。数据库模式设计困难，当并发访问量大的时候， 压力也是非常大。

- 商品信息包罗万象。 
- 商品的属性不同品类差异很大。
- 数据库模式设计困难。 
- 并发访问量大，特别是促销。

MongoDB 在电商场景下有非常独特的优势，JSON 动态模型，可以允许同一张商品 表里面有不同的字段类型。比如同一张表可以有自行车、衣服、电脑，电脑可能是有 50 个 字段，自行车可能有 30 个字段，衣服可能有 20 个字段都没问题。



**数据可靠性**

writeConcern 决定了写操作落到多少个节点才算成功，为了满足数据写入的安全性。

- 0：发起写操作，不关心是否成功 （默认）
- 1~N：集群最大数据节点数，写操作要复制到指定节点才算成功
- majority：写操作需要被复制到大多数节点才算成功，发起写操作的程序将阻塞到写操作到达指定节点 （数据安全性要求高）
- all：全部节点 



readPreference 决定使用哪一个节点来满足读请求，可选值有：

- primary：只选择主节点
- primaryPreferred：优先选择主节点，如果不可用则选择从节点
- secondary：只选择从节点 （读写分类）
- secondaryPreferred：优先选择从节点，如果从节点不用则选择主节点
- nearest：选择最近的节点



什么是readConcern？数据库的隔离级别？
在readPreference选择了指定的节点，readConcern决定了这个节点上的数据那些是可读的，类似于关系型数据库的隔离级别，可选值：

- available：读取所有可用的数据（mongo默认的级别）

- local：读取所有可用且属于当前分片的数据
- majority：读取在大多数节点上提交完成的数据

- linearizable：可线性化读取文档
- snapshot：读取最近快照中的数据

![临时图.png](https://ucc.alicdn.com/pic/developer-ecology/bad4f4b2326942859db4562e1a9e7930.png?x-oss-process=image%2Fresize%2Cw_1400%2Cm_lfit%2Fformat%2Cwebp)





**什么时候需要分片集群呢？**

- 当前集群性能无法满足业务，必须进行扩容

  - 数据量过大，复制集无法支撑 （磁盘瓶颈）

  - 内存不足，索引占用内存达到瓶颈 （内存瓶颈）

  - 如果没有过多的聚合计算，CPU不是瓶颈



**分片规模**

- 一个分片大概保存2TB数据
- 分片节点的活跃索引+热点数据占用内存 （基于懒加载模式，一般情况热点索引数据都是常驻内存的）



**分片集群解决的问题？**

- 分布式存储，存储水平扩容
- 提高读写性能



![img](https://img2018.cnblogs.com/blog/242916/201910/242916-20191013235121473-508176774.png)



分片集群特点

- 应用无感知
- 数据自动平衡，保证数据离散度
- 动态扩容
- 分片策略
  - 基于范围：根据分片键区间范围划分，需要考虑自增id区间热点问题
  - 基于Hash: 对分片键进行hash取模，但这种只能做等值查询，范围查询不友好
  - 基于地区/数据分类标识 进行数据离散





mongodb存储结构

