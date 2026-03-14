![image-20251216195357307](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1765886037_0.png)

> https://www.bilibili.com/video/BV1vd4FeSErh/?spm_id_from=333.337.search-card.all.click&vd_source=d1c9ae793872f7c8d666176add13d71b



why clickhouse解决了什么问题？

- 传统数据库的扩展性瓶颈

  > 传统关系型数据库(如MySQL)在数据量增长后面临严峻挑战

- OLAP 需求



clickhouse 是什么？

> 历史背景：Yandex.Metrica作为"俄版谷歌分析"，需要处理海量的用户点击流数据，并为客户提供实时分析报表。这一需求驱动了ClickHouse的架构演进。

`c++`、`列式存储`、`OLAP`、`俄罗斯`、`2016年开源`

架构：

![1.png](https://ucc.alicdn.com/pic/developer-ecology/8645f7cd147f42dfa66ec12a5c4d9c70.png?x-oss-process=image%2Fresize%2Cw_1400%2Cm_lfit%2Fformat%2Cwebp)



分布式表，如何确定分片路由的？

本地表如何实现副本复制的？

是否有切换副本切换机制？



特性：

- 列式存储
  - 数据压缩好
  - 单个字段的聚合计算强
- 数据分区&线程并行&向量化并行&分布式计算
  - 数据分区：支持按照业务维度进行数据物理分区
  - 线程并行：单个查询能够利用多核CPU并行处理
- 表引擎
  - MegreTable (常用，LSM-Tree模式)
- 支持自动TTL



存储

本地表的数据被划分为多个Data PART，每个Data PART对应一个磁盘目录。Data PART在落盘后，就是immutable的，不再变化。ClickHouse后台会调度MergerThread将多个小的Data PART不断合并起来，形成更大的Data PART，从而获得更高的压缩率、更快的查询速度。当每次向本地表中进行一次insert请求时，就会产生一个新的Data PART，也即新增一个目录。

在Data PART内部存储着各个列的数据，由于采用了列存格式，所以不同列使用完全独立的物理文件。每个列至少有2个文件构成，分别是.bin 和 .mrk文件。其中.bin是数据文件，保存着实际的data；而.mrk是元数据文件，保存着数据的metadata。此外，ClickHouse还支持primary index、skip index等索引机制，所以也可能存在着对应的pk.idx，skip_idx.idx文件。

![4.png](https://ucc.alicdn.com/pic/developer-ecology/2e2a71a9fd974865b616fc7e8f6f036a.png?x-oss-process=image%2Fresize%2Cw_1400%2Cm_lfit%2Fformat%2Cwebp)



列存

![img](https://developer.qcloudimg.com/http-save/yehe-100000/5eeecd95ffe196ba06f4c07343ce5b1c.png)

数据查询

- 先根据条件/id找到数据的行号
- 根据行号和找到列的字段位置





数据写入流程

客户端写入一条数据时，clickhouse内部会先把数据放入到缓存区，等缓存区满了或者达到一定时间，clickhouse就会将MemTable变成 immutable Table ，然后批量写入到Part数据文件，然后再通过后台线程进行Part文件的合并。



数据查询流程

- 跳过索引：利用布隆过滤器，判定Part文件的sex字段是否包含‘男’，如果不包含就不用处理该文件了。
- 分区索引：按照分区键，直接过滤Part目录。
- 主键索引：是一种稀疏索引结构，记录了每个Part文件的主键的数据范围区间，用于快速定位要查询的数据在哪些Part文件中。

```mermaid
graph TD
    客户端 -- SELECT max(age) FROM user WHERE sex='男' --> B[SQL解析与优化]
    
    B --> C{是否能用主键索引?}
    C -->|是| D[通过主键索引确定要读的数据块]
    C -->|否| E[全表扫描规划]
    
    D --> F[为每个Part启动多线程]
    E --> F
    
    F --> G1[线程1: 读取Part1的<br/>sex和age列]
    F --> G2[线程2: 读取Part2的<br/>sex和age列]
    F --> G3[...]
    F --> Gn[线程N: 读取PartN的<br/>sex和age列]
    
    G1 --> H1[向量化比较: sex='男'<br/>生成位图掩码]
    G2 --> H2[向量化比较: sex='男'<br/>生成位图掩码]
    Gn --> Hn[向量化比较: sex='男'<br/>生成位图掩码]
    
    H1 --> I1[根据掩码从age列<br/>提取符合条件的值]
    H2 --> I2[根据掩码从age列<br/>提取符合条件的值]
    Hn --> In[根据掩码从age列<br/>提取符合条件的值]
    
    I1 --> J1[计算Part1的局部最大值]
    I2 --> J2[计算Part2的局部最大值]
    In --> Jn[计算PartN的局部最大值]
    
    J1 --> K[合并中间结果]
    J2 --> K
    Jn --> K
    
    K --> L[计算全局最大值]
    L --> M[返回结果给客户端]
    
    N[主键索引加速] --> C
    O[分区键过滤] --> C
    P[跳过索引加速] --> C
```





**优缺点**

> [Doris和Clickhouse，我劝你选择Doris！](https://www.bilibili.com/video/BV1PspRzNEKq/?spm_id_from=333.337.search-card.all.click&vd_source=d1c9ae793872f7c8d666176add13d71b)

优点

- 列式存储，数据压缩比例高，存储成本低
- 支持高吞吐的插入性能（批量插入）
  - 单条插入会极大影响查询性能，不建议单条插入
  - 通过放弃事务、数据更新带来极致的写入效率
- 支持高效的查询性能（非高并发场景）
  - 利用多核CPU并行和向量化计算能力，比较吃CPU，因此对高并发查询场景不友好

缺点

- 高并发查询性能差
- 单条插入性能低
  - 会导致生产很多Data part文件，后台文件合并繁忙（合并线程资源有限），多个part导致数据查询需要访问多个part文件，查询效率差
    - 默认情况，clickhouse会攒批1秒钟
    - 使用Buffer表引擎，显示攒更大的批次
- 数据修改、删除能力比较弱 
  - 通过后台线程异步更新
- 列式数据库，不善于查询多列数据
- 单表操作好但不善于join查询
- 运维成本相对较高
- 国外产品，对中国的支持相对国产会差一点，适配国内企业级别解决方案会更弱



**向量化计算**：数据并行计算（不是多核CPU任务并行的概念）

> 利用SIMD CPU指令 ，一次性把多个数值从内存加载到CPU，CPU并行计算多个值，例如加减乘除

- 单CPU并行计算 
- 避免了CPU和内存之前来回传输数据 ，批量数据传输

```pyt
# 想象一下，你有16个朋友，每人手里拿着一个苹果，你需要找出最重的苹果。

【传统方式】
# 伪代码：一次看一个苹果
apples = [150, 152, 148, 151, 153, 149, 150, 152, 148, 151, 153, 149, 150, 152, 148, 151]  # 16个苹果的重量（克）

max_weight = 0
for i in range(16):           # 循环16次
    if apples[i] > max_weight: # 每次比较1个苹果
        max_weight = apples[i]
# 需要16次比较操作

【向量化计算】
# 伪代码：一次看多个苹果
apples = [150, 152, 148, 151, 153, 149, 150, 152, 148, 151, 153, 149, 150, 152, 148, 151]

# 假设你有一种"魔法工具"，可以一次称量4个苹果
# 第一次：称[150, 152, 148, 151] → 得到152
# 第二次：称[153, 149, 150, 152] → 得到153
# 第三次：称[148, 151, 153, 149] → 得到153
# 第四次：称[150, 152, 148, 151] → 得到152
# 最后比较4个最大值：max(152, 153, 153, 152) = 153

# 只用了4次"魔法称重" + 1次比较 = 5次操作
```





事件中心选择clickhouse+oss混合存储的原因？

- 海量数据存储，列式存储压缩性能高，数据存储成本低
- OLAP分析需求
- 极致的批量写入性能，可到达百万吞吐
- oss存储事件明细，再次降低存储成本，oss可以作为clickhouse的外部表存储，方便查询



clickhouse存储如何保证数据不丢失

- 数据先写入到kafka 做为缓冲区
- 创建kafka 引擎表，通过物化视图自动将数据写入到clickhouse 副本物理表
- 可以通过kafka数据重放，防止数据丢失
