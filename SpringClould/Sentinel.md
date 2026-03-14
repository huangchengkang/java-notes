https://javazhiyin.blog.csdn.net/article/details/121571241



Sentinel 生态

![image-20260103193017923](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1767439818_0.png)





Sentinel 限流

- 资源
  - 方法、接口、代码片段/逻辑
- 规则
  - 请求来源
  - 热点参数
  - QPS / 线程数
  - 单机限流/分布式限流
- 降级处理策略
  - 快速失败
  - 部分失败，渐进式
  - 其他...





Sentinel 熔断机制

异常情况

- 异常数量  （10秒内，100QPS的情况下，存在60个异常请求，熔断1分钟）
- 异常比例 （10秒内，100QPS的情况下，存在60%异常比例，熔断1分钟）
- 响应时间慢 （10秒内，100QPS的情况下，响应时间超过30秒的比例超过90%，熔断3分钟）



熔断恢复：当过了熔断时间后，会**试探性**发送请求到下游，如果服务恢复则关闭熔断。





对于上游，做好限流和自我保护，防止被上游打挂以及避免由于自身问题导致上游崩溃，可以做快速失败或降级。

对于下游，做好熔断和限流，防止下游问题导致自身阻塞崩溃，避免自身过大流量压垮下游。

ps: 熔断是指自身调用下游，防止下游故障导致自身崩溃的自我保护措施，可以进行快速失败和降级。







动态限流/熔断规则

![image-20260103205421361](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1767444861_0.png)

使用Nacos作为规则数据源

https://github.com/modongning/sentinel-dashboard-nacos