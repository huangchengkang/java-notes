分布式数据一致性协调工具

zookerper数据结构

- tree结构

  - 节点特性
    - 临时节点 （leader选举）
    - 持久化节点 （配置中心）
    - 临时有序节点 （注册中心，分布式锁，leader选举）
    - 持久化有序节点
  - 节点的watch机制：客户端可在节点上注册 **Watcher**，当节点发生变更（数据变化、子节点增删、节点删除）时，ZooKeeper 会通知客户端。

zookerper应用场景
- leader选举 （临时节点，谁注册成功，谁是leader , 其他节点监听leader节点）
- 服务注册与发现（临时有序节点，/server-name）
- 配置中心 （持久化节点，数据强一致性实时同步，监听节点的增、删、改）
- 分布式锁（临时有序节点，最小节点获取锁，下一个节点监听前一个节点删除事件，依次获取锁）





**ZAB协议 ：崩溃恢复 （选举 + 数据恢复）+ 原子广播**

崩溃恢复

- 选举
  - 初始化选举：zxid为0，取serverId最大的leader
  - 启动&崩溃选举
    - 快速选举：所有从节点一起比较zxid，最大的为leader，如果相同，则myid最大的为leader
      - 交换投票：所有flower节点都投自己为leader，并进行节点数据同步
      - 变更投票：每个节点拿到所有投票后，选出leader (zxid越大的是leader,zxid相同的按照myid最大为leader)，变更自己的投票
      - 统计投票：判断收到相同投票的数据是否超过半数，超过的就是就是leader

- 数据恢复：已达成多数 ACK 的 Proposal 必须被提交
  - 新leader，找出**所有已被过半节点 ACK 的 Proposal**（即使未 COMMIT），**强制将这些 Proposal 提交（COMMIT）**，并同步给所有 Follower。
  - 新leader与所有从节点数据对比和同步，保证从节点与主节点数据一致性。
  - 恢复zk的对外服务能力



原子广播：全局顺序写 + 2pc + 过半写





Zookeeper的数据一致性与Leader选举机制详解

> https://baijiahao.baidu.com/s?id=1841551871514030552&wfr=spider&for=pc

- leader选举

  > myid (serverId )：每个节点固定分配的id
  >
  > zxid （事务id）:  long类型，高32位表示年代，第32位表示消息序号

  - 初始化选举
    - zxid为0，取serverId最大的leader
  - 重启&故障重新选举
    - 交换投票：所有flower节点都投自己为leader，并进行节点数据同步
    - 变更投票：每个节点拿到所有投票后，选出leader (zxid越大的是leader,zxid相同的按照myid最大为leader)，变更自己的投票
    - 统计投票：判断收到相同投票的数据是否超过半数，超过的就是就是leader

- 一致性协议：ZAB (参考：Paxos)

  - 消息广播 （Zookeeper采用了全局顺序写+**两阶段提交和过半写机制**来确保数据变更的可靠性和一致性）

    ![img](https://pics4.baidu.com/feed/f603918fa0ec08fa38e8ab8b8500637d54fbda35.jpeg@f_auto?token=97db32a5f6c1dbd6a806e3a81ba4c55d)

    - 写请求是进入FIFO队列，按照请求顺序分配zxid，依次提交写请求提案 （严格按照zxid顺序执行）

  - 崩溃恢复  ：已达成多数 ACK 的 Proposal 必须被提交

    > 关键点：只要一个 Proposal 被 **过半节点写入 txnlog（即 ACK）**，它就被视为“已达成共识”，**必须最终被提交**。这是 ZAB 的 **“原子广播”语义**：要么全提交，要么全不提交。

    - 提交提案前崩溃

      - 未提交申请的请求，follower变成master直接丢弃

    - 提交commit后崩溃 
  
      - 需要commit的请求，新的master会担任owner，将数据写入commit
    
      



![image-20260104131717553](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1767503837_0.png)



zk  watch机制原理

ZooKeeper 的 Watch 机制是一种异步回调机制，用于在 ZooKeeper 节点发生变化时通知客户端。



Watch 特性

- 一次性：Watch 触发后即被移除

- 轻量级：只通知事件类型，不传递数据

- 异步通知：通过回调方式通知客户端

- 有序性：保证事件通知的顺序

![image-20260111211305958](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1768137186_0.png)
