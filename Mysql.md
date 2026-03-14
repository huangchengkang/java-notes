mysql 发展历史

![image-20251104165907393](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104165907393.png)



mysql的架构

- 主从架构 （比较多）



**主从同步**

①当Master节点进行insert、update、delete、ddl操作时，会按顺序写入到binlog中。

​	- binlog会定时清理，一般保留7天或一个月，如果没有初始的binlog，从节点会先同步master的历史数据快照，再同步binlog文件

②salve从库连接master主库，Master有多少个slave就会创建多少个binlog dump线程。

③当Master节点的binlog发生变化时，binlog dump 线程会通知所有的salve节点，并将相应的binlog内容推送给slave节点。

④I/O线程接收到 binlog 内容后，将内容写入到本地的 relay-log。

⑤SQL线程读取I/O线程写入的relay-log，并且根据 relay-log 的内容对从数据库做对应的操作。

![img](https://ask.qcloudimg.com/http-save/yehe-5685834/duntoe3er6.png)



mysql的组成

![img](https://developer.qcloudimg.com/http-save/yehe-10379761/0197151fda1d8f9833cef3a93ef93e62.png)



一条sql的执行过程？

- mysql查询缓存不建议使用
  - sql语句必须一致
  - 数据更新后mysql会清空缓存
  - mysql8移除了缓存



查询sql的过程

![img](https://developer.qcloudimg.com/http-save/yehe-7144964/b786f5a8fc48e179e91007d1c685048b.png)

![image-20251104170502444](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104170502444.png)



- 解析树

![image-20251104170445743](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104170445743.png)









**更新sql的过程**

> 参考：https://blog.csdn.net/shang_0122/article/details/120298562

- buffer pool
  - 128m
  - 内存淘汰策略
    - LRU 最近最少访问
- undo-log
- redo-log + 异步刷脏



1.先找到要修改的数据所在数据页，并加载到bufferpool缓冲区

===》开启事务

2.记录undolog日志，用于数据回滚，保证事务原子性

- 先写入到 log buffer , 通过异步线程刷盘

3.更新bufferpool中数据页得到**脏页**

4.写入 redolog (prepare状态) 

- 先写入到log buffer , 为了保证数据一致性，默认情况是立即执行刷盘 （顺序io，追加写的方式，redolog中包含undolog日志）
- 其他刷盘时机可选 （可能会造成数据不一致）
  - 通过后台线程异步刷盘
  - 定时刷盘，例如每秒

5.写入binlog

- 先写入到 log buffer , 5.7.7版本之后默认情况是**立即刷盘**
- 其他刷盘参数 sync_binlog=1
  - sync_binlog=0 由操作系统决定刷盘时机
  - sync_binlog=n ，当commit完成n个事务后刷盘，默认是1

===》提交事务

6.更新redolog 状态为 commit

7.bufferpool中被修改的脏页通过后台线程进行**刷脏**，完成最终的持久化，需要检查对应的redolog必须为commit状态





**事务回滚**：将脏页回滚到undolog状态

**崩溃恢复**：宁愿放弃事务，也要保证数据一致性

- binlog写入成功，重新提交事务 （<span style="font-weight:bold;">binlog写入成功表示 prepare状态的redolog已经刷盘了，这个是2pc必须保证的</span>）
- binlog写入失败，回滚事务（重启时缓冲区的数据已回滚）





- 两阶段提交，保证bin log 和 redo log数据一致性
  - binlog写成功，事务必须提交
  - undo-log :保证事务原子性，可回滚
  - redo-log: 保证事务的持久性，崩溃可恢复 （随机io转换为顺序IO）

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/3613d20e98a7da4bbe202a3cec951d95.png)





mysql 数据结构

![image-20251104175807639](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104175807639.png)

redo log buffer 刷盘时机（默认为1，立即刷盘）

- 默认为每次事务提交就将log buffer刷新到redo-log磁盘文件，保证数据不丢失
- redo-log文件会定时刷到数据文件
  - redo-log存在两个文件，腾出刷脏时间

![image-20251104203433719](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104203433719.png)





**MySQL索引**



二分查找树=》平衡二分查找树=》多路平衡查找树（B树）=》B+树

- 二分查找树：可能形成链表，查询性能不稳定
- 平衡二分查找树：自动平衡树的深度，解决查询不稳定，但存在节点数据量太小，树太深，IO次数太多
- 多路平衡查找树：稳定性强、io次数也ok，但不够强

![img](https://i-blog.csdnimg.cn/direct/bb7deb5a6e3245c9b7e5c51085a00e99.png)

B + 树

![image-20251104192804327](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104192804327.png)

- 范围查询更强，全表扫描更强 （数据叶子节点是链表）
- 查询性能更稳定 （每次都是3次io）
- 节点存储的元素不存数据后，能存更多的索引元素
- 节点元素数 = 深度 ， io次数 = 深度+1 ， => 1000元素 * 16字节 = 16k ，1千万数据只需要2层



innodb不能使用hash索引，hash索引只用于内存型数据库，hash索引只能做等值查询。



二级索引数据存储：

![image-20251104194902171](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104194902171.png)

![image-20251104194933157](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104194933157.png)



innodb 主键索引

![image-20251104195031104](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104195031104.png)

![image-20251104195510340](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104195510340.png)

buffer pool中缓存是按照page为单位存储。



二级索引-字段索引

![image-20251104204108792](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104204108792.png)

覆盖索引 + 回表

- 避免回表，直接返回数据
- 索引下推：可以直接在覆盖索引中进行过滤，减少回表数据量 



**索引失效**

> **`IS NOT NULL`**和 `IS NULL`是否走索引，这个取决于是否需要大量回表，如果查询的数量很少，或者命中覆盖索引，无需回表的情况都是走索引的。

- 不能根据索引树比较大小
  - 最左匹配原则
  - 函数包裹
  - 负向判断，不等于
  - 字符串和数字比较
  
- 需要大量回表 （走索引的成本过高）
  - 离散程度高
  - 使用or (索引字段A = 'A'  or  没有索引字段B = 'B') ，字段B的过滤需要走全表扫描

  - in 很多值



**mysql 事务**

什么是数据库事务？

**事务**是一组操作，要么全部执行，要么全部不执行，是一个原子性操作单元，数据库事务保证了数据操作的一致性和可靠性。



**事务的四大特性**

- 原子性 （要不全部成功、要不全部失败）
  - undo-log 可实现回滚
- 隔离性：多个并发事务之间互不干扰，即使多个事务同时操作同一数据，每个事务看到的数据都应该是“隔离”的，避免脏读、不可重复读、幻读问题。
  - 并发场景对同一个数据修改
  - mvcc + 锁
  
- 持久性：事务提交后的状态是持久化保存的，不会因为系统崩溃而丢失
  - redo-log 实现数据崩溃恢复 + 双写缓冲
- 一致性：事务执行前后，数据状态是可预期一致的。例如，A，B都有100元，A给B转10元，B的账户为110，A账户为90，总金额不会变。在比如符合预定义的唯一键约束。
  - 原子性+隔离性+持久性 + 数据库约束校验 共同实现一致性



**事务并发场景的三大问题**

- 脏读：读取到其他事务未提交的数据（事务回滚时，数据不一致）

  - 读取到脏页的数据（数据未提交）


  ![image-20251104212717277](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104212717277.png)

- 不可重复读 (update/delete)

  ![image-20251104212828439](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104212828439.png)

- 幻读（insert）

![image-20251104212952249](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104212952249.png)



**总结**

脏读：就是读取到了另一个事务未提交的脏数据。

- 解决方式：设置隔离级别为已提交读，未提交数据不允许读取。

不可重复读：事务对同一个数据两次读取的结果不一致（修改），就是读取到另一个事务已提交修改数据。

- 解决方式：设置隔离级别为可重复读，事务开启时会基于mvcc生成同一份快照数据，在这个事务中只读取这个快照视图。

幻读：事务对同一个数据两次读取的结果不一致（新增、删除），就是读取到另一个事务已提交的新增数据。（一定是范围查询）

- 解决方式：设置隔离级别为可重复读，事务开启时会基于mvcc生成同一份快照数据，在这个事务中只读取这个快照视图，其他事务新增的数据行，不会被读取。（普通读取）
- 对于加锁的读，幻读一定是范围查询，innodb会自动对这行数据加上间隙锁，防止其他事务新增数据。

**关键区别**：

- **不可重复读**：针对 **“行”** 的内容被**修改**。
- **幻读**：针对 **“结果集”** 的**行数**因插入/删除而**变化**。



已提交读和可重复读对于innodb的区别

- 已提交读，一直读取最新版本已提交的数据。同一个事务中两次读取，会读取到最新数据。（普通读取）
- 可重复读：因为整个事务都基于同一个“快照”读，看不到其他事务提交后的新数据。（普通读取）



1. **事务隔离级别 + MVCC 解决的事务并发带来的普通读一致性问题**
2. **事务锁（记录锁、间隙锁、临建锁） 解决了事务并发问题加锁读、写数据一致性问题**

| 机制                                      | 解决问题                                                     | 工作方式                                                     | 主要应用场景                                         |
| ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------- |
| **事务隔离级别 + MVCC**                   | 解决**普通读**的数据一致性问题 （脏读、不可重复读、快照读的幻读） | RR:为每个事务提供一致性快照视图，读写不阻塞；RC: 每次查询都是读取最新的快照数据，不解决不可重复读和幻读问题。 | 普通的 `SELECT`查询                                  |
| **事务锁机制** （记录锁、间隙锁、临键锁） | 解决**加锁读、写操作**的数据一致性问题 （写-写冲突、当前读的幻读） | 对数据加物理锁，阻止并发写入，自然解决了资源竞争问题         | `SELECT ... FOR UPDATE` `UPDATE`、`DELETE`、`INSERT` |





**事务隔离级别**

事务隔离级别标准解决事务并发问题

- 隔离级别
  - 未提交读：没有解决问题
  - 已提交读 ：解决了脏读问题
  - 可重复读（默认）：解决不可重复读问题
    - innodb中，通过mvcc+事务锁机制天然解决了幻读问题
  - 串行化：解决并发带来的所有问题

![image-20251104212503892](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104212503892.png)



隔离级别的解决方案

- Innodb不存在幻读问题 （新增一行数据时，一定会获取到间隙锁/临键锁，天然解决了幻读问题）

![image-20251104224707668](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104224707668.png)

![image-20251104224718501](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104224718501.png)

- **普通的select读，都可以通过MVCC快照技术解决读一致问题。**
- **数据写或者加锁读的数据一致性，通过加锁解决。**



![image-20251104225913782](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104225913782.png)



默认情况mysql 隔离基级别为RR (可重复读)、但是大部分公司为了追求性能和一致性的平衡，采用RC （已提交读）

- RR隔离级别
  - 普通读，采用MVCC机制，只能读取小于当前事务id的快照数据
  - 加锁读，采用的临键锁，阻止了幻读发生
- RC隔离级别
  - 普通读，采用MVCC机制，读取最新的快照数据
  - 加锁读，采用记录锁（行锁），无法阻止幻读。
    - 不可重复读也不能解决，第一次加锁读，读锁释放之后，其他事务修改数据，第二次加锁读，读取的是已提交最新数据，可能读取到已修改的数据。



数据快照 MVCC (多版本的并发控制)

- **未提交的事务不能被读取**

- **只能读取到比自己小或等于的事务版本的数据**

  - txid <= 本次事务id

  

innodb行的隐藏字段

![image-20251104222951525](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104222951525.png)

- DB_ROW_ID ：6字节：行标识
- DB_TRX ID：6字节 插入或更新行的最后一个事务的事务ID，自动递增（创建版本号）
- DB_ROLL_PTR 7字节：回滚指针（删除版本号）

![image-20251104220042370](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104220042370.png)

- 更改数据时，会复制数据，删除版本指向新的事物id，形成数据链

- 删除数据时，删除版本指向新的事物id

  



mysql 数据锁

锁的粒度

- 表锁
- 行锁



锁的模式

- 共享锁：读锁，其他只能读不能修改
- 排他锁：写锁，其他事务不能对这行数据加锁，需要等其释放，默认阻塞50s。
  - 自动：增删改默认自动加行级别的排他锁
  - 手动：select xx for update;

- 意向锁：为了快速判断表是否存在其他锁，加速加表锁的效率。
  - 对一行数据加上一个共享锁，那么系统会对这行数据的表自动加一个意向共享锁。
  - 对一行数据加上一个排他锁，那么系统会对这行数据的表自动加一个意向排他锁。



锁的实现算法：

- 记录锁：精准匹配 id = 1
- 间隙锁 : 查不到数据 ，阻塞插入数据的
- 临键锁：范围匹配 （包含数据行）= 记录锁 + 间隙锁

![image-20251104223250433](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104223250433.png)

锁的作用：解决并发场景，资源竞争的问题。



**数据库死锁**

数据库死锁是指两个或两个以上的事务在执行过程中，因争夺资源而造成的一种互相等待的现象，若无外力作用，它们都将无法推进下去。此时，系统处于死锁状态。

理解死锁可以通过一个经典的例子：两个事务互相等待对方持有的锁。

例如：

事务T1：

锁定了资源A（例如一行数据），然后试图锁定资源B。

事务T2：

锁定了资源B，然后试图锁定资源A。

**以上，如果两个事务按照相同顺序访问，都先锁定A，再锁定B,就不会造成这个死锁。**



避免死锁：

> mysql会自动检查死锁，重启事务
>
> 事务超时时间，默认为50s

![image-20251104230323363](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251104230323363.png)

- 资源的顺序访问
- 事务竞争的资源尽量小
  - 小事务
  - 锁的范围小



慢查询优化 （**先定位，再分析** -> 优化、验证）

- sql优化 、索引优化、SQL执行计划

- 表结构优化

  - 大表拆分
  - 大字段拆分

- 分表、分区

- mysql服务器优化

  - 参数优化：增加bufferpool内存
  - 增加硬件资源（内存、CPU）

- 引入缓存 

- 预计算，统计比较慢

- 分库：突破单机瓶颈

  



分库分表

- 分片策略：
  - hash
  - 多因子
  - 路由表

- 组件

  - Shareding JDBC

  - mycat





其他资料：

- 硬核干货！一文掌握 binlog 、redo log、undo log ：https://cloud.tencent.com/developer/article/2197101