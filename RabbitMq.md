AMQP : 高级消息队列协议

- 企业级系统间消息可靠性通信
- **AMQP 通过定义一个开放、标准化、功能完备的消息协议，解决了企业系统间因 MQ 厂商私有、协议不统一、功能碎片化而导致的集成困难、成本高昂、厂商锁定等问题，实现了“一次开发，任意 MQ 部署”的互操作愿景。**
- 类比 HTTP在web领域的地位，AMQP在消息通信地位



生产与消费者模型

- fanout  1 v n (广播)
  - 用户注销
- topic 1 v n （匹配模式）
  - 触达消息发送结果路由key  sms.success.templateCode
- Direct  1v1





RabbitMQ结构

![img](https://pic1.zhimg.com/v2-756cf9e7f2128aa909f9009ecb182350_1440w.jpg)





MQ的作用 （分布式消息队列） - 结合项目场景进行回答

- 消峰：早上业务高峰期，流量很大，如果直接处理，数据库可能支撑不住
  - 埋点kafka消峰
  - 事件kafaka消峰
  - 触达任务消峰

- 异步：高并发
  - 触达任务异步处理 （高并发）
  - 触达原子任务拆分异步处理 （高性能）

- 解耦：借款成功
  - 应用解耦、模块解耦
    - 会员系统，发送会员开通成功消息，发送短信
- 消息分发：用户注销消息 （上传注销名单库，会员关闭、客户中心删除个人信息、发送注销成功通知）
  - 用户系统，发送用户注销消息，注销会员，客户中心删除个人信息




场景：

消息丢失：消息生产到消费过程

![img](https://ucc.alicdn.com/pic/developer-ecology/j5kj6squzqoy2_c84cb500335942e3a08c4be9bed9e5b7.png?x-oss-process=image%2Fresize%2Cw_1400%2Cm_lfit%2Fformat%2Cwebp)

> SpringBoot基于RabbitMQ实现消息可靠性 : https://developer.aliyun.com/article/1492778

- 生产者回调
  - mq不可用导致：业务开发认为MQ是高可用
  - bug导致：应该正向修复
- MQ宕机
  - 消息持久化机制 （交换机、队列、消息持久化）

- 消费者ack确认
  - 消费异常时，不确认消息，可支持重试 （需要配置，spring boot默认不支持）



消息重复 （MQ需要业务幂等兜底）

- 生产者：由于网络或者异常问题，为了保证消息不丢失，进行了重复重试。而实际可能传输过一次
- 消费者：业务处理完成后，未来得及ack，消费者宕机了，未确认的消息分配给其他消费者



消息[顺序消费](https://help.aliyun.com/zh/apsaramq-for-rabbitmq/developer-reference/ordered-consumption?spm=5176.21213303.J_ZGek9Blx07Hclc3Ddt9dg.1.3f272f3dPuOdZh&scm=20140722.S_help@@%E6%96%87%E6%A1%A3@@2853581._.ID_help@@%E6%96%87%E6%A1%A3@@2853581-RL_RabbitMQ%E9%A1%BA%E5%BA%8F%E6%B6%88%E8%B4%B9-LOC_2024SPAllResult-OR_ser-PAR1_2150420117620035979646523ecc7d-V_4-PAR3_o-RE_new8-P0_0-P1_0)

- 顺序存储 （天然支持，一个队列先进先出）
- 单一消费（单个消费者模式（高可用的）、独占消费者）
  - 一个消费者一次只取一个消息 （避免消费者并发消费）



生产者 按照uid分区到不同队列ABC，保证同一业务消息顺序生产的

消费者对ABC队列采用独占模式，单一消费者模式，并且一次只取一条消息...





延迟消息

- 延迟插件，消息发送到交换机后，等到延迟时间后再发送到队列
- 死信队列 + 队列/消息过期时间 (业务队列无消费者过期后会进入死信队列)
- redis + zset
  - zset 存任务id + 时间戳
  - hashmap 存 任务id + 消息内容 （也可以是数据库表）




优先级消息 （RabbitMQ中的消息优先级是相对的，即优先级高的消息会被优先处理，但并不能保证绝对的顺序）

- 定义消息的优先级：x-max-priority



死信队列

- 消息过期
- 队列满了
- 消息被拒绝 : reject/nack 且 无法requeue 

- ```java
  arguments.put("x-dead-letter-exchange", "some.exchange.name");
  arguments.put("x-dead-letter-routing-key", "demo-routing-key");
  ```



根据私信队列实现，消息轮询延迟重试机制

> 根据最大重试时间选择时间队列，当到期后进入相同的私信队列，消费私信队列，进行重试次数和重试时间判定是否执行，以及路由到新的时间队列。可以执行时，重新投递到指定的业务队列 。

- 1分钟队列
- 5分钟队列
- 10分钟队列
- 1小时队列
- 死信队列



rabbitMq为啥能做到毫秒级延迟？

- RabbitMQ存储和队列结构: https://www.cnblogs.com/kancy/p/13401554.html



MQ性能对比

- MQ性能大PK : https://developer.aliyun.com/article/1646155

