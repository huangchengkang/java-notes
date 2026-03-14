# spring-boot-starter-actuator

引入依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```



暴露

```yml
management:
  server:
    port: 8081  # 将 actuator 端点绑定到独立端口
    address: 127.0.0.1  # 仅本地可访问
  endpoints:
    web:
      base-path: /actuator  # 默认actuator，springboot 2.x之后可以修改
      exposure:
        #include: health,info,metrics,env,loggers # 暴露指定端点
        include: "*"  # 暴露所有端点
        
```



常用端点


| 端点                   | 描述                                  |
| ---------------------- | ------------------------------------- |
| `/actuator/health`     | 应用健康状态（可扩展自定义健康检查）  |
| `/actuator/info`       | 应用信息（如 Git 版本、构建信息等）   |
| `/actuator/metrics`    | 应用指标（如内存、线程、HTTP 请求等） |
| `/actuator/env`        | 环境变量和配置属性                    |
| `/actuator/loggers`    | 查看和修改日志级别                    |
| `/actuator/beans`      | 显示所有 Spring Bean                  |
| `/actuator/mappings`   | 显示所有 URL 路由映射                 |
| `/actuator/threaddump` | 线程快照                              |
| `/actuator/heapdump`   | 生成堆转储（仅限 JVM 应用，需支持）   |





自定义端点

```java

@Component
@Endpoint(id = "custom")  // 自定义端点的Id，配置 management.endpoints.web.exposure.include 来暴露所需端点；
public class CustomEndpoint {

    @ReadOperation // @ReadOperation 为只读操作，默认是Get请求、@WriteOperation 是写操作，默认是POST请求
    public String customInfo() {
        return "Hello from custom endpoint!";
    }

    @ReadOperation
    public String getUser(@Selector String id) { // 通过@Selector指定path参数
        return "User ID: " + id;
    }
    
    @ReadOperation
    public String search(String keyword, int page) { // @ReadOperation 下，方法参数默认为Query参数
        return "Search for '" + keyword + "' on page " + page;
    }
    
    @WriteOperation
    public void updateUser(@Selector String id, Map<String, Object> body) { // body为json格式请求体
        String name = (String) body.get("name");
        int age = (Integer) body.get("age");
        // 处理逻辑
    }
    
    @WriteOperation
    public void updateUser(@Selector String id, UserUpdateRequest request) { // 请求体自动转换
        System.out.println("Update user " + id + " to " + request.getName());
    }
}
```





**集成** **Prometheus**

引入依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```



启用并暴露prometheus端点

```yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics  # 至少包含 prometheus
  endpoint:
    prometheus:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}  # 添加全局标签，便于 Grafana 筛选
```



prometheus服务端定时抓取指标

在 `prometheus.yml` 中添加 job：

```yml
scrape_configs:
  - job_name: 'spring-boot-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['your-app-host:8080']  # 替换为你的应用地址
```



**自定义指标上报到prometheus**

- 通过 MeterRegistry 注册指标采集器

```java
@Service
public class OrderService {

    private final Counter orderCounter;

    public OrderService(MeterRegistry meterRegistry) {
        this.orderCounter = Counter.builder("orders.total")
            .description("Total number of orders placed")
            .register(meterRegistry);
    }

    public void placeOrder() {
        // 业务逻辑
        orderCounter.increment(); // 计数 +1
    }
}
```

Micrometer 提供 5 种核心指标类型，适用于不同场景：

| 类型                    | 用途               | 对应 Prometheus 类型    | 示例                       |
| ----------------------- | ------------------ | ----------------------- | -------------------------- |
| **Counter**             | 单调递增计数器     | `counter`               | 错误次数、订单总数         |
| **Gauge**               | 可变数值（瞬时值） | `gauge`                 | 当前在线用户数、队列长度   |
| **Timer**               | 耗时 & 频次        | `summary` / `histogram` | HTTP 请求耗时、DB 查询时间 |
| **DistributionSummary** | 非时间类分布统计   | `summary` / `histogram` | 文件大小、响应体大小       |
| **LongTaskTimer**       | 长任务进行中计时   | `gauge` + `counter`     | 正在执行的批处理任务       |