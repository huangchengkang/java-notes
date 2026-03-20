**RocketMQ** 

> RocketMQ 是阿里巴巴开源的**一款纯 Java、分布式、队列模型的消息中间件**。它最初是为了解决阿里巴巴内部复杂的业务通信、高并发削峰填谷及数据流转问题而诞生的，后于 2016 年捐赠给 Apache 基金会，并于 2017 年成为 Apache 顶级项目。

RocketMQ产生背景

- 电商双十一大促场景，传统MQ无法支持海量的事件通信（需要支持更高的并发和吞吐，）
- 金融级别的数据一致性场景保证，需要强一致性保证数据不丢失（事务消息、同步消息&同步复制）
- 需要更强的消息积压能力，海量消息积压，对于传统的MQ来说非常影响集群性能 （分布式消息存储，便于扩展）



RocketMQ架构

![在这里插入图片描述](https://img-blog.csdnimg.cn/abf391b4391642859f91c165bb4924e0.png)



工作流程

- 生产者启动时，会连接NameServer，再本地内存维护一份Topic 路由表，能知道Topic，broker，消息队列的关系，然后每间隔30s同步一次信息

![在这里插入图片描述](https://img-blog.csdnimg.cn/56d70c168ebc450cbc1b18b14cd76121.png)







RocketMQ消息模型

- Queue类似于kafka的分区，为了支持并发读写，Queue个数与kafka分区数量设置策略类似

![在这里插入图片描述](https://img-blog.csdnimg.cn/78e87aefd2be442f84e4337ff517e3a5.png)

消费模式

![在这里插入图片描述](https://img-blog.csdnimg.cn/ec8bc7b3fd614a12827e8d97da12a71c.png)



RocketMQ 数据结构

- commitlog : 消息数据文件
- consumequeue : 消费索引文件

![在这里插入图片描述](https://img-blog.csdnimg.cn/7cf4992cf5bd4c5589c110050908c8b4.png)



commitlog 文件

- 整个集群都写同一个commitlog文件，写入文件时是单线程串行写入的（每个文件默认1G）

```
store/commitlog/00000000000000000000 第一个文件
store/commitlog/00000000000002000000 第二个文件
store/commitlog/00000000000004000000 第三个文件
```



![CommitLog视角中的ConsumeQueue文件](https://img2020.cnblogs.com/blog/2109301/202112/2109301-20211210145202099-258455396.png)

**消息写入步骤**

- 根据负载均衡轮询策略，选择消息队列/broker
- 生产者提交消息到主broker节点
- 主broker写入本地系统页缓存
  - 默认情况返回ack给生产者，主broker异步复制消息给从节点
  - 可设置为所有从节点ack之后再返回生产者ack：`flushDiskType=SYNC_FLUSH`
  - 可设置为同步刷盘: `brokerRole=SYNC_MASTER`
- 异步构建consumequeue索引文件



发送消息三种模式

- 同步发送：同步等待ack结果
- 异步发送：异步发送，接收ack回调
- 单向发送：只管发，不管结果

刷盘模式

- 异步刷盘（默认）：消息写入到系统页缓存，等待系统异步调度刷入到磁盘，存在数据丢失风险 （默认）
- 同步刷盘：消息写入到页缓存，然后同步立即刷入到磁盘，存在性能瓶颈，io次数过多
  - 通过同时阻塞多个写入线程，积攒一个小批次（0.5ms或者10条消息），再执行fsync
  - 顺序IO性能近似内存，整体性能还好

主从复制策略

- 同步复制：所有从节点保存成功之后再ack到生产者
- 异步复制：主节点保存成功之后就ack生产者，之后再有主节点异步复制到从节点 （默认）



**消息读取步骤**

- 首先根据topic、队列、offset定位到consumequeue索引文件
- 因为consumequeue索引文件体积小，一般是常驻内存的，根据offset和查询条件快速定位到读取消息的commitlog文件的物理地址
- 从pizeCache中查询是否存在，不存在就从磁盘加载，然后批量读取具体消息，通过零copy技术传输给网卡 （因此rocketmq比较吃内存）
  - 根据物理地址顺序io
  - 预读取，消息队列场景命中空间局部性原理概率很大
  - 批量读取
  - 零copy



consumequeue文件

- store/consumequeue/topic名称/消息队列名称/索引文件 （每个文件存30w消息索引，每个索引20B，每个文件占用6M内存）

```
store/consumequeue/topicXX/0/00000000000000000000 第一个文件
store/consumequeue/topicXX/1/00000000000006000000 第二个文件
store/consumequeue/topicXX/2/00000000000012000000 第三个文件
store/consumequeue/topicXX/3/00000000000018000000 第四个文件
```



topic视角



![topic视角中的ConsumeQueue文件](https://img2020.cnblogs.com/blog/2109301/202112/2109301-20211210145226390-978381872.png)

单条索引数据结构

![ConsumeQueue数据结构](https://img2020.cnblogs.com/blog/2109301/202112/2109301-20211210145133422-209855794.png)



**延迟消息**

- 原理

  - **延迟级别**：RocketMQ 预设 18 个延迟级别（1s、5s、10s、30s、1m、2m、3m、4m、5m、6m、7m、8m、9m、10m、20m、30m、1h、2h）。级别 3 对应 30 秒。

    **存储机制**：

    - 延迟消息本质是一个**定时调度**。发送时，Broker 将消息的 `topic`临时改为 `SCHEDULE_TOPIC_XXXX`，并根据延迟级别存入对应的**延迟队列**（共 18 个）。
    - 每个延迟队列对应一个定时任务，每秒扫描到期消息。

    **投递机制**：消息到期后，`ScheduleMessageService`将其原始 `topic`恢复，并重新存入真实的 `CommitLog`，随后可被正常消费。

  ```java
  public class DelayedProducer {
      public static void main(String[] args) throws Exception {
          DefaultMQProducer producer = new DefaultMQProducer("please_rename_unique_group_name");
          producer.start();
  
          Message msg = new Message("DelayTopic", "TagA", "30分钟后取消订单".getBytes());
          // 设置延迟级别为 3，对应 30 秒后投递
          msg.setDelayTimeLevel(3);
          SendResult sendResult = producer.send(msg);
          System.out.println("发送时间: " + new Date() + ", 消息ID: " + sendResult.getMsgId());
          producer.shutdown();
      }
  }
  ```

  

**事务消息**

- **使用场景**：解决**本地事务与消息发送的原子性**问题，如：
  - **分布式事务**：支付成功后，同步更新订单状态（本地事务）并发送积分增加消息（异步操作）。
  - **最终一致性**：保证核心事务与下游操作最终一致。

- **底层实现原理**（两阶段提交）：

  1. **第一阶段：发送半消息**： Producer 发送消息，Broker 将其标记为**“半消息”**（对 Consumer 不可见），并存储到 `RMQ_SYS_TRANS_HALF_TOPIC`主题。
  2. **第二阶段：执行本地事务**： Producer 执行本地事务（如更新数据库），并根据结果向 Broker 返回 `COMMIT`、`ROLLBACK`或 `UNKNOW`。
  3. **事务回查**： 若 Broker 未收到二次确认（网络超时等），会定期（默认每分钟）向 Producer 发起**回查**，查询本地事务状态。
  4. **最终提交/回滚**： `COMMIT`：Broker 将半消息从 `RMQ_SYS_TRANS_HALF_TOPIC`转存到原始 Topic，Consumer 可见。 `ROLLBACK`：Broker 删除半消息。 `UNKNOW`：Broker 会继续回查，最多 15 次，默认 1 分钟一次。超时后按回滚处理。

  ```java
  // 1. 创建事务生产者
  TransactionMQProducer producer = new TransactionMQProducer("please_rename_unique_group_name");
  producer.setNamesrvAddr("127.0.0.1:9876");
  // 2.设置事务监听器
  producer.setTransactionListener(new TransactionListener() {
      @Override
      public LocalTransactionState executeLocalTransaction(Message msg, Object arg) {
          // 4.执行本地事务
          try {
              // 4.1 更新订单状态为“已支付”
              orderService.updateStatus(msg.getKeys(), "PAID");
              return LocalTransactionState.COMMIT_MESSAGE; // 4.2 提交消息,更新半消息状态
          } catch (Exception e) {
              return LocalTransactionState.ROLLBACK_MESSAGE; // 4.3 回滚消息
          }
      }
      @Override
      public LocalTransactionState checkLocalTransaction(MessageExt msg) {
          // 5. 若 Broker 未收到二次确认（网络超时等），会定期（默认每分钟）向 Producer 发起回查，查询本地事务状态
          String orderId = msg.getKeys();
          String status = orderService.queryStatus(orderId);
          if ("PAID".equals(status)) {
              return LocalTransactionState.COMMIT_MESSAGE;
          } else if ("CREATED".equals(status)) {
              return LocalTransactionState.UNKNOW; // 继续等待
          } else {
              return LocalTransactionState.ROLLBACK_MESSAGE;
          }
      }
  });
  producer.start();
  
  // 3. 发送事务消息，Broker 将其标记为“半消息”（对 Consumer 不可见），并存储到 `RMQ_SYS_TRANS_HALF_TOPIC`主题。
  Message msg = new Message("TransactionTopic", "TagA", "订单支付".getBytes());
  msg.setKeys("ORDER_001"); // 设置业务键，用于回查
  TransactionSendResult result = producer.sendMessageInTransaction(msg, null);
  System.out.println("发送结果: " + result.getLocalTransactionState());
  ```

  

**顺序消息**

- 生产：自定义Queue选择策略，相同业务id(订单号)的消息进入同一个队列
- 存储：消息在commitlog上进行顺序存储
- 消费：注册顺序监听器
  - **顺序消费**：RocketMQ 为每个 `MessageQueue`分配一个**锁**，确保同一时刻只有一个消费者线程处理该队列的消息。通过 `synchronized`锁住队列对象实现串行消费。 
  - **失败重试**：如果消费失败，不会跳过该消息，而是**不断重试当前消息**（默认间隔 1 秒），直到成功才消费下一条，严格保证顺序。



RocketMQ为啥比rabbitmq的吞吐更高呢？

> RocketMQ 将随机写转化为顺序写，这是其吞吐量能达到 10万级 TPS 甚至更高的物理基础。
>
> RocketMQ牺牲延迟性，追求更高的写入性能。（单文件全局写入锁，批量写入）

- 存储机制：RocketMq是全局单文件顺序IO批量写，RabbitMq是每个队列独立文件随机IO写
- IO效率：RocketMq 是单文件写，无需磁头寻址，IO效率更高。rabbitmq多文件并发写，需要切换磁头寻址，IO效率低。



