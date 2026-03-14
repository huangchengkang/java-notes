# 分布式ID生成方案

> https://developer.aliyun.com/article/1424206

![img](https://ucc.alicdn.com/pic/developer-ecology/samorcz7ayn4e_584d4d0657664d52947a52b3955dabe7.png?x-oss-process=image%2Fresize%2Cw_1400%2Cm_lfit%2Fformat%2Cwebp)



**雪花算法**

时间间隔 + 数据节点位置 + 随机数

![img](https://ucc.alicdn.com/pic/developer-ecology/samorcz7ayn4e_1569f8ef9367403abf24ad9b52b092c5.png?x-oss-process=image%2Fresize%2Cw_1400%2Cm_lfit%2Fformat%2Cwebp)

工作机器id问题

- 数据库节点表，心跳维持
- zk的临时有序节点



时间偏移问题

- 检测到时间回退时，等待一定时间重试，重试后失败，抛异常给用户
- 使用逻辑时钟: **逻辑时间 = max(当前物理时间, 上一次逻辑时间 + 1)**





**数据库号短生成**

```sql
-- 1. 获取当前版本和max_id
SELECT max_id, version, step 
FROM segment_id 
WHERE biz_tag = 'order' FOR UPDATE;  -- 悲观锁，防止并发读取旧数据

-- 2. 更新max_id并增加版本号
UPDATE segment_id 
SET max_id = max_id + step, 
    version = version + 1,
    update_time = NOW()
WHERE biz_tag = 'order' 
  AND version = #{oldVersion};  -- 乐观锁条件

-- 3. 检查影响行数
-- 如果 affected_rows = 1，更新成功
-- 如果 affected_rows = 0，说明版本冲突，重试
```



数据库单点问题

- 异步预加载
- 多主集群部署
  - 节点1：1、3、5、7、9  x 批量
  - 节点2：0、2、4、6、8  x 批量