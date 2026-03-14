# Spring生命周期

> 视频教程：https://www.bilibili.com/video/BV1Zv3jzXEBr?vd_source=d1c9ae793872f7c8d666176add13d71b&spm_id_from=333.788.videopod.sections

![SpringBean生命周期-简化](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1767106048_0.png)

总共有5个阶段

> 0. 初始化bean定义 （BeanDefinition）
> 0. 加载和解析bean定义：容器启动时从xml、配置类、注解中解析出BeanDefinition
> 0. 注册bean定义：BeanDefinitionRegister
> 0. Bean工厂后置处理器（BeanFactoryPostProcessor）：bean全部注册完成后，可以再次修改bean定义，可以修改bean配置的元数据。

1. 实例化：给Bean分配内存空间（对应JVM中的“加载”，这里只是分配了内存）
   - InstantiationAwareBeanPostProcessor 实例化前后处理器

2. 设置属性：属性依赖注入
   1. Aware通知回调
      - BeanNameAware (获取beanName)
      - BeanFactoryAware (获取beanFactory)
      - ApplicationContextAware (获取context)

3. 初始化
  - BeanPostProcessor 前置处理
  - 执行bean初始化方法
    - 调用`@PostConstruct`标记的方法
    - 调用InitializingBean的afterPropertiesSet方法
  - BeanPostProcessor 后置处理
    - AOP实现


4. 使用

5. 销毁
    - 调用`@PreDestroy`标记的方法
    - 调用InitializingBean的destroy方法



详细流程

![SpringBean生命周期](https://raw.githubusercontent.com/huangchengkang/typora-images/main/image/1767106030_0.png)









