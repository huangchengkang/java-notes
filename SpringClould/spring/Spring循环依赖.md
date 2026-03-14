### 什么是循环依赖？

定义：多个对象之间存在循环的引用关系，在初始化过程当中，就会出现”先有蛋还是先有鸡”的问题，导致对象创建失败。



依赖的形式：

- A-> B-> A
- A-> B-> C -> A
- A-> A



依赖的方式：

构造依赖：构造对象 A 时依赖 B

属性依赖：对象 A 存在属性 B



### 解决方式



#### 构造依赖

通过@Lazy延迟加载解决

- 通过@Lazy标记的对象初始化时为一个代理对象
- 当时第一次使用时会通过代理对象初始化源对象



#### 属性依赖

可以通过两种方式解决：

- 通过spring的三级缓存级制解决

  > springBoot 2.6+ 版本默认是不支持循环依赖的，需要手动设置 `spring.main.allow-circular-references=true`

- 通过@Lazy延迟加载解决

##### 三级缓存

> https://blog.csdn.net/weixin_42882845/article/details/105910853

一级缓存：存储初始化好的bean

二级缓存：存储实例化好的早期bean和代理对象

三级缓存：存储对象工厂，用于创建早期对象或者早期的代理对象



三级缓存分别存储：

1. **一级缓存（单例池）**：存储完整的、经历过完整生命周期的单例 Bean。
2. **二级缓存**：存储早期的、尚未完成属性赋值和初始化的“原始 Bean”或**早期的代理对象**。
3. **三级缓存**：存储一个**对象工厂（ObjectFactory）**，这个工厂用于在需要时创建早期的 Bean 对象（可能是原始对象，也可能是代理对象）。



**为啥需要三级缓存？**

1、一级缓存就可以解决循环依赖问题，只是会并发情况下或获取不完整bean的情况

2、二级缓存可以解决以上问题，但当bean需要代理对象时，每次都会获取新的代理对象，违反了bean的单例性。

3、三级缓存就保证了以上所有问题。



##### 解决流程

![spring循环依赖](D:\Work\idea\workspace\spring-boot-leaning\doc\spring循环依赖.png)





参考资料

https://www.bilibili.com/video/BV1EwhvzoERR?spm_id_from=333.788.videopod.episodes&vd_source=d1c9ae793872f7c8d666176add13d71b&p=76

https://cloud.tencent.com/developer/article/1984274



### 依赖知识

#### Spring Bean生命周期

> 视频教程：https://www.bilibili.com/video/BV1Zv3jzXEBr?vd_source=d1c9ae793872f7c8d666176add13d71b&spm_id_from=333.788.videopod.sections

#### @Lazy实现原理

> 参考：https://zhuanlan.zhihu.com/p/1944330864478623729

#### spring AOP实现原理





