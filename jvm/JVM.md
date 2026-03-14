![image-20251220141515071](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766211315_0.png)

![image-20251220141715692](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766211435_0.png)

-------

视频：第四期



java发展史

- 1995问世，一次编写，到处运行
- 2014年java 8发布
- 2018年java 11发布
- 2021年java 17发布



java解决了什么问题

- 跨平台，一次编写，到处运行
- 自动内存管理

![image-20251220092727668](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766194049_0.png)

JDK

- jre
  - java运行时环境
- java工具集
  - jps、jstack、jinfo、jstat、java、javac、javap、jar



![image-20251220085611650](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766192171_0.png)



jdk新特性



类的生命周期

![image-20251220141922559](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766211562_0.png)





类结构

通过javac命令将java文件编译成class文件



java编译与执行

- 前端编译：将java源文件通过javac命令编译成class文件

  解析器执行：程序运行时解析class文件，将其解析成机器码运行

  JIT编译（即使编译）：将热点class文件在启动时就批量加载到内存，编译为机器码

  AOT编译（静态预编译）：直接从java源代码编译成机器码，但由于反射等原因，导致编译效果不好，很少使用。



类加载器

![image-20251220141229795](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766211149_0.png)

- 自定义类加载器
- 双亲委派机制（默认情况）
- 打破双亲委派机制（自定义：通过当前线程上下文获取应用类加载器）
  - SPI机制
  - OGSI 类热更新

链接



使用

类加载的数据是以二进制字节码的方式缓存在堆外内存的方法区，实际运行时需要通过解析执行或者JIT（即时编译）编译成机器码才能由操作系统执行。

执行引擎

![image-20251220170204380](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766221324_0.png)

AOT 与 Graal VM

AOT : 预编译，在构建过程中，java代码编译成class后，再将class文件编译成机器码文件，运行过程没有class类加载概念。



卸载

- 该类所有实例对象都不存在
- 该类关联的类加载器被卸载了
- 没有java.lang.Class对象引用



jvm运行时数据区

![image-20251220144036183](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766212836_0.png)

![img_2](https://cdn.ddkk.com/images/2025/5/21/1657/1747817863614.png)

方法区

- 类信息、常量、静态变量

![image-20251220144537431](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766213137_0.png)

虚拟机栈

- 线程工作的地方

![image-20251220144421650](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766213061_0.png)

![image-20251220144351765](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766213031_0.png)

![image-20251220150012721](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766214012_0.png)

程序计数器

- 记录通过CPU寄存器记录，线程当前执行的位置，用户后续CPU切换恢复执行



本地方法栈

![image-20251220144941927](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766213382_0.png)



jvm内存模型

![image-20251220150044345](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766214044_0.png)

内存概念关系

```
系统内存（物理 RAM + Swap）
│
└── 操作系统虚拟内存
    │
    ├── 内核空间（Kernel Space） ← JVM 无法访问
    │
    └── 用户空间（User Space） ← JVM 进程在此运行
        │
        └── JVM 进程占用的本地内存（Native Memory）
            │
            ├── Java 堆内存（Heap） ← -Xmx 控制，GC 管理
            │
            └── 非堆内存（Non-Heap / Off-Heap）
                ├── Metaspace（类元数据）
                ├── Code Cache（JIT 代码）
                ├── 线程栈（-Xss）
                ├── 直接内存（Direct Buffer）
                └── JVM 内部结构
```

磁盘数据到堆内存的过程

- 从磁盘读取到系统缓冲区
- 从系统缓冲区copy到堆外的临时直接内存 （中转的目的：防止堆内内存gc整理发送内存地址变化，导致系统从磁盘读取数据到内存地址过程中的错误发生）
- 从堆外临时的直接内存copy到堆内内存



java对象创建内存分配过程

> 一般情况下，新创建的对象都会被分配到Eden区，一些特殊的大的对象会直接分配到Old区。

![image-20251220150222612](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766214142_0.png)



java对象内存模型

![image-20251220150821462](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766214501_0.png)

Mark Word

![img_4](https://cdn.ddkk.com/images/2025/5/21/1657/1747817863898.png)



对齐填充

对齐填充存在的意义就是为了提高CPU访问数据的效率，这是一种以空间换时间的做法；正如我们所见，虽然访问效率提高了（减少了内存访问次数），但是产生了填充的空间浪费。



java 对象生命周期

![image-20251220150640800](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766214400_0.png)

对象的引用

> 在实际开发中，优先考虑使用软引用实现缓存，使用WeakHashMap避免内存泄漏，虚引用只在特殊场景下使用。

![image-20260110114040978](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1768016443_0.png)

如何判断一个堆对象可以被回收？

- 引用计数器：每个对象维护一个引用计数器，无法解决循环引用问题。（不使用这种方式）
- 可达性分析：根据GC Roots （虚拟栈本地变量表、方法区常量池、静态变量等）依次查找该对象，如果都不能找到，说明对象不存在有效引用，可以被回收。

![img](https://i-blog.csdnimg.cn/direct/0aca7daa44c9493294aab7ed1a0fc1aa.png)



![image-20260114235723059](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1768406245_0.png)



jvm 垃圾回收

> GC是由JVM自动完成的，根据VM系统环境而定，所以时机是不确定的。
> 当然，我们可以手动进行垃圾回收，比如调用System.gcO方法通知JVM进行一次垃圾回收，但是具体什么时刻运行也无法控制。也就是说System.gc(只是通知要回收，什么时候回收由JVM决定。但是不建议手动调用该方法，因为GC消耗的资源比较大。

垃圾回收时机

- 当Eden区或者s区不够用了
- 老年代空间不够用了
- 方法区空间不够用了
- system.gc()



垃圾回收算法

- 标记-清除

![image-20251220153012795](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766215812_0.png)

- 标记-复制

  ![image-20251220153301398](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766215981_0.png)

  ![image-20251220153322383](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766216002_0.png)

- 标记-整理

  ![image-20251220153539545](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766216139_0.png)

- 分代收集算法
  - Young区：标记复制算法(对象在被分配之后，可能生命周期比较短，Young区复制效率比较高)
    - 按照 8:1:1的比例划分内存区域，垃圾回收时Young区还存活的对象比较少，复制到s0区域，然后清理整个Young区域
  - Old区：标记清除或标记整理（Old区对象存活时间比较长，复制来复制去没必要，不如做个标记再清理）



垃圾回收器

> 如果说收集算法是内存回收的方法论，那么垃圾收集器就是内存回收的具体实现。

![image-20251220154319765](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766216599_0.png)

Serial & Serial Old 垃圾回收器 (串行)

- 暂停应用程序，通过单GC线程进行垃圾回收，Serial 使用标记-复制算法，Serial Old使用标记-整理算法

![image-20251220154540502](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766216740_0.png)



ParNew & Parallel & Parallel Old 垃圾回收器 （并行）

- ParNew 是 Serial 多线程版本，作用于新生代，使用标记-复制算法
- Parallel 与ParNew相似，侧重点是更关注 **吞度量** = 程序运行时间/(程序运行时间 + gc时间)
- Parallel Old 是Parallel的老年代版本，使用标记-整理算法

![image-20251220155551971](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766217352_0.png)



CMS 垃圾回收器 （并发）

> CMS(Concurrent Mark Sweep)收集器是一种以获取 <span style="color:#FF007F;">最短回收停顿时间</span> 为目标的收集器，使用**标记-清除**算法。
>
> 是老年代的回收器，新生代一般使用标记复制算法（由ParNew或Serial收集器负责）

![image-20251220160256106](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766217776_0.png)

CMS 最大的痛点：**内存碎片导致的 触发串行 Full GC 是不可预测且高延迟的**。(内存碎片多，触发full gc概率越大)

- 年轻代Gc：只回收年轻代
- 老年代GC： 只回收老年代，CMS，G1垃圾回收器，老年代回收后还不能分配内存就会触发full gc
- full GC : 所有用户线程暂停，只做垃圾回收清除和整理
  - Full GC **不是由 G1、CMS 自身处理**，而是**退化为 Serial Old GC**（单线程、标记-整理算法) ,忽略内存的Region划分，会重新整理Region没有被利用的空间



G1垃圾回收器 （并发）

> 使用G1收集器时，Java堆的内存布局与就与其他收集器有很大差别，它将整个Java堆划分为多个大小相等的独立区域（Region），虽然还保留有新生代和老年代的概念，但新生代和老年代不再是物理隔离的了，它们都是一部分Region（不需要连续）的集合。
> 每个Region大小都是一样的，可以是1M到32M之间的数值，但是必须保证是2的n次幂

- 分代收集（仍然保留了分代的概念，逻辑分代，物理分区）
- 空间整合（整体上属于“**标记-复制**”算法，空间碎片更少）
- 可预测的停顿（相比CMS，能明确指定垃圾回收停顿超时时间，消耗在垃圾收集上的时间不得超过N毫秒) ，一般200ms



工作流程

- 初始标记（InitialMarking）：标记以下GC ROots能够关联的对象，并且修改TAMS的值，需要暂停用户线程
- 并发标记（Concurrent Marking）: 从GC Roots进行可达性分析，找出存活的对象，与用户线程并发执行
- 最终标记（Fina］Marking）: 修正在并发标记阶段因为用户程序的并发执行导致变动的数据，需暂停用户线程
- 筛选回收（Live Data Counting and Evacuation）: 对各个Region的回收价值和成本进行排序，根据用户所期望的GC停顿时间制定回收计划

![image-20251220161127086](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766218287_0.png)

内存布局

![image-20251220160705239](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766218025_0.png)

相关参数

- -XX:+UseG1GC 开启G1垃圾收集器
- -XX:G1HeapReginSize 设置每个Region的大小，是2的幂次，1MB-32MB之间
- -XX:MaxGCPauseMillis最大停顿时间
- -XX:ParallelGCThread并行GC工作的线程数
- XX:ConcGcThreads并发标记的线程数



G1相比CMS来说

- G1和CMS都是以最小停顿时间为目标的，但G1的停顿时间更可控，可以指定，G1是根据停顿时间来规划内存清理
  - G1不会回收所有的Region而是根据停顿时间计算，优先回收垃圾占比较大的Region

- G1的内存布局发生变化，以相同大小的Region为单位，逻辑上保留了分代概念
- G1内存碎片的问题相对CMS更小，以标记复制/整理算法
  - G1优先回收内存垃圾占比较多的Regison，将Region上的存活对象复制到其他Region上，再将老Region清空释放




堆内存大于4G时，推荐使用G1，G1是为了大堆而设计的。

传统CMS回收器使用的是分代回收算法，老年代-标记清除，年轻代-标记-复制

- 标记清除存在内存碎片问题，导致大对象无法分配连续内存空间，而G1使用的是标记-整理算法，不存在内存碎片
- CMS老年代fullgc时需要遍历整个内存空间，空间越大，耗时越长，无法控制gc停顿时长
  - 而G1的内存采用region布局，是根据最大停顿时长动态计算每次需要回收的内存



ZGC垃圾回收器 （并发）

https://shao12138.blog.csdn.net/article/details/145106593

https://cloud.tencent.com/developer/article/2118862

https://blog.csdn.net/jxch____/article/details/142050358

> JDK11新引I入的ZGC收集器，不管是物理上还是逻辑上，ZGC中已经不存在新老年代的概念了会分为一个个page，当进行Gc操作时会对page进行压缩，采用的是标记-整理算法，因此没有碎片问题只能在64位的linux上使用，目前用得还比较少。

- 暂停时间不会超过 10 ms ，jdk16以后暂停时间能控制在1ms以内。

- 最大支持 16TB 的大堆，最小支持 8MB 的小堆。
- 跟 G1 相比，对应用程序吞吐量的影响小于 15 %。

![img](https://ask.qcloudimg.com/http-save/yehe-6973249/15823a66df6c5ce0b587059c08ff729d.png)



目标
1、稳定的毫秒级延迟时间 （jdk16小于1ms）
2、支持超大堆，最大16TB
3、停顿时间不会随着堆的大小变化 (不需要扫描对象头，GC元信息存到指针上)

![img](https://i-blog.csdnimg.cn/direct/b11a9265aaef4a23b947cbdcbcf613cd.png)



工作流程

![img](https://i-blog.csdnimg.cn/direct/1e1fb97737fc47118b9a8a89b9fdc0e8.png)



内存布局

> **分代ZGC（JDK21+）**：分离年轻代（高频回收）与老年代，减少扫描范围，吞吐量提升40%。

跟 G1 类似，ZGC 的堆内存也是基于 Region 来分布，不过 ZGC 是不区分新生代老年代的。不同的是，ZGC 的 Region 支持动态地创建和销毁，并且 Region 的大小不是固定的，包括三种类型的 Region ：

- Small Region：2MB，主要用于放置小于 256 KB 的小对象。
- Medium Region：32MB，主要用于放置大于等于 256 KB 小于 4 MB 的对象。
- Large Region：N * 2MB。这个类型的 Region 是可以动态变化的，不过必须是 2MB 的整数倍，最小支持 4 MB。每个 Large Region 只放置一个大对象，并且是不会被重分配的。



![img](https://i-blog.csdnimg.cn/direct/2e4eba4130a64e6fa165ce902ac7b16b.png)





ZGC与G1

- ZGC解决了G1随着堆内存变大，停顿时间长会增大，内存回收效率低的问题，ZGC在jdk16能控制在 1ms以内

  - #### 染色指针 （GC标记从对象头存放到变量指针上）

  - #### 读屏障 （解决转移过程中对象新地址问题，使转移阶段可以并发处理，避免STW）

    - 当应用线程从堆中读取对象时，会自动更新被转移的对象地址，因此支持并发处理

      ![img](https://i-blog.csdnimg.cn/direct/27611d1d5f2644b5bbac370dc52e5a58.png)

- G1内存是以固定大小的region组成的，相比ZGC的region是分成三个大小等级，更加灵活可控，没有内存碎片问题

- ZGC支持超大的堆 TB级别，而G1最多支持几十Gb,否则停顿时间会增加很多





JDK8 (2014年时代) 默认都是 Parallel GC （并行GC，以吞度量优先）

- 当时主流应用追求**高吞吐而非低延迟**；
- 硬件堆内存不大，Parallel GC 表现优异；

随着互联网快速发展，微服务兴起，响应延迟变得重要，更加推荐使用CMS和G1。



jvm调优

常用工具：jps、jstack、jinfo、jstat、jmap、jcmd

高级工具：jvisualvm、jconsole、arthas、远程调试

关键指标：应用停顿时间、吞吐量

![image-20251220171041655](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1766221841_0.png)



jvm调优的目的是：减少fullgc，避免程序STW，增加应用程序处理延迟和影响处理性能。

- 尽量让存活的对象都在年轻代中，避免过早进入老年代
- 大对象直接进入老年代 （-XX:PretenureSizeThreshold=1M）



FullGC多久一次算正常？

> 其实FuIl GC的频率取决于多个因素，比如项目的QPS、服 务器的集群配置、系统的JVM参数设置、垃圾收集器的选择等因素。正常情况下，是绝对不允许频繁的 Full GC的。

根据项目的经验值：

- 平时业务稳定的情况下，FulIl GC次数每周应该不超过1～ 3次；

- 秒杀大促场景下，Full GC 次数一般 1～ 3 小时一次;
- Full GC 的耗时一般在 200～500 毫秒，最多不多于 1秒钟。
  



主要从CPU、内存、GC三个方面进行优化

- 内存溢出分析

  - 内存泄露

  - 大并发场景 + 内存空间不足

- GC日志分析与GC调优
- CPU负载过高分析
- 线程栈溢出分析



jvm常用参数

- -Xms: 最小堆内存
- -Xmx: 最大堆内存储
- -Xss: 线程栈最大内存
- -XX:MetaspaceSize： 设置非堆元空间初始大小
- -XX:MaxMetaspaceSize： 设置非堆元空间最大大小
- -XX:MaxDirectMemorySize：最大直接内存
- -XX:+PrintGCDetails
- -XX:+UseG1GC
- -XX:MaxGCPauseMillis=100 设置GC最大暂停时间
- -XX:+HeapDumpOnOutOfMemoryError 堆溢出时，自动dump内存快照文件
- -XX:HeapDumpPath=/logs/heapdump.hprof 指定dump内存快照文件路径



MAT工具使用说明

https://developer.kingdee.com/knowledge/612243561479469056?lang=zh-CN&productLineId=29&isKnowledge=2



----



高级应用场景

动态字节码



注解原理

动态代码覆盖率

- java agent + **JaCoCo** 



编译增强技术

- APT : 注解处理工具

  > https://blog.csdn.net/wangpengfei_p/article/details/122046363

  - 通过反射暴力可获取AST进行修改 （jdk16以上不再支持）

- Javac Plugin 增强 AST (抽象语法树)



应用场景

> **当逻辑可在编译期完全确定，且能带来性能/安全收益时，优先用 APT。**
>  **当需要运行时灵活性（如动态 SQL、配置热更新），则用运行时技术（代理/反射）**

- 代码生成
  - 代码生成器
  - Lombok
  - 基于接口生成实现类
  - 代码依赖注入
    - spring di是依赖于反射，可以在编译期动态植入代码实现
- 插入增强代码



运行时增强技术

- java agent
  - apm 链路追踪skywalling、监控
  - 代码热更新、热部署
    - https://www.bilibili.com/video/BV1Rkm5Y4Ehd?vd_source=d1c9ae793872f7c8d666176add13d71b&spm_id_from=333.788.player.player_end_recommend_autoplay&trackid=web_related_0.router-related-2206419-dbw5n.1769011493645.315
  - 覆盖率统计jacoco
    - 动态/增量代码覆盖率
  - 日志、埋点
  - 破解（IDE）
