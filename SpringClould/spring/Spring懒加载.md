## 目标

1、理解[懒加载](https://zhida.zhihu.com/search?content_id=262344949&content_type=Article&match_order=1&q=懒加载&zhida_source=entity)的过程，容器启动与懒加载、懒加载的失效、[延迟注入](https://zhida.zhihu.com/search?content_id=262344949&content_type=Article&match_order=1&q=延迟注入&zhida_source=entity)等

2、spring实现懒加载的原理

## 一、懒加载

### 1、容器与懒加载

当[Spring容器](https://zhida.zhihu.com/search?content_id=262344949&content_type=Article&match_order=1&q=Spring容器&zhida_source=entity)启动时，它会创建所有的[单例Bean](https://zhida.zhihu.com/search?content_id=262344949&content_type=Article&match_order=1&q=单例Bean&zhida_source=entity)的定义BeanDefinition，懒加载的bean标记属性lazyInit = true，但是对于设置了懒加载的Bean，Spring不会立即创建其实例。

**注：只有在第一次被请求或使用**时（例如通过applicationContext.getBean()方法注入到其他 Bean 中），才会真正地实例化和初始化该 Bean。

### 2、配置

使用注解方式配置

```java
@Component
@Lazy // 这个Bean将是懒加载的
public class LazyService {
    // ...
}
```

作用于配置类中的@Bean方法：

```java
@Configuration
public class AppConfig {
    
    @Bean
    @Lazy
    public ExpensiveToCreateBean expensiveBean() {
        return new ExpensiveToCreateBean();
    }
}
```

## 二、懒加载使用

### 1、容器启动与懒加载

容器启动不会实例化懒加载标识的bean，只有首次使用或注入其他Bean时才会真正实例化和初始化。

1）测试

```java
@Lazy
@Component
public class LazyBean {

    public LazyBean() {
        System.out.println("LazyBean被实例化了");
    }

    @PostConstruct
    public void init(){
        System.out.println("LazyBean被初始！");
    }

    public void doSomething() {
        System.out.println("LazyBean的方法被调用了");
    }
}
```

启动容器，在调用getBean方法后，才会进行lazybean的实例化和初始化。

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {

        ConfigurableApplicationContext context= SpringApplication.run(Application.class, args);

        System.out.println("容器已启动完成！");

        //验证一：getBean会调用lazyBean实例化（构造函数）和初始化方法
        context.getBean(LazyBean.class);
    }
}
```

### 2、**懒加载失效**

如果一个 Bean A 依赖了一个懒加载的 Bean B，会发生什么？

在初始化急加载的 Bean A 时，Spring 容器需要注入 Bean B。由于 B 是懒加载的，此时容器会立即创建 Bean B，而不会延迟。因为依赖关系决定了 B 必须在 A 创建时就可用。这意味着 @Lazy 注解在这种情况下“**失效**”了。

解决方法：可以在注入点处使用Lazy注解（**利用延迟注入**）

**结论：**懒加载的 Bean 最好只被其他懒加载的 Bean 所依赖，或者被某些在运行时才初始化的对象（如 Controller 处理的请求）所使用，才能发挥其最大效用。

### 3、在注入点使用Lazy注解（实现延迟注入）

可以强制为一个本来不是懒加载的 Bean 创建一个代理，从而实现延迟注入。

```java
@Component
public class ServiceConsumer {
    
    // 即使TargetService本身是急加载的，这里注入的也是一个代理。
    // 只有在第一次调用targetService的方法时，才会去真正访问真正的TargetService实例。
    @Autowired
    @Lazy
    private TargetService targetService;
}
```

注：它会引入代理（通常是 CGLIB）

## 三、源码理解

### 1、容器启动为什么不实例化lazy bean

在spring的源码中对lazy bean进行了过滤处理

```text
AbstractApplicationContext refresh()
↓
AbstractApplicationContext finishBeanFactoryInitialization()
↓
DefaultListableBeanFactory preInstantiateSingletons()
```

DefaultListableBeanFactory类preInstantiateSingletons方法中对于懒加载的bean是不会调用getBean方法的，这里对懒加载的bean进行了过滤。

```java
// DefaultListableBeanFactory.java
@Override
public void preInstantiateSingletons() throws BeansException {
    // 1. 获取容器中所有已注册的Bean定义名称（beanDefinitionNames）的副本
    List<String> beanNames = new ArrayList<>(this.beanDefinitionNames);

    // 2. 遍历所有BeanName
    for (String beanName : beanNames) {
        // 3. 获取合并后的RootBeanDefinition（合并了父定义和子定义）
        RootBeanDefinition bd = getMergedLocalBeanDefinition(beanName);

        // 4. 【核心判断逻辑】
        // 条件1：Bean是抽象的？ -> 跳过 (抽象Bean是模板，不实例化)
        // 条件2：是单例吗？ -> 不是则跳过 (只初始化单例)
        // 条件3：是懒加载吗？ -> 是则跳过！
        if (!bd.isAbstract() && bd.isSingleton() && !bd.isLazyInit()) {
            // 5. 如果是FactoryBean（&前缀的Bean）
            if (isFactoryBean(beanName)) {
                // 对于FactoryBean，获取它本身的对象（以&为前缀）
                Object bean = getBean(FACTORY_BEAN_PREFIX + beanName);
                // ... [处理SmartFactoryBean的逻辑]
            } else {
                // 6. 【对于普通的、非懒加载的单例Bean，执行初始化！】
                // 调用getBean(beanName) -> 触发Bean的创建、依赖注入、初始化生命周期
                getBean(beanName);
            }
        }
    }

    // ... [所有非懒加载单例Bean初始化完成后，执行一些后回调]
}
```

### 2、延迟注入使用代理代替

1）代码

TargetService会被延迟注入，spring利用代理的方式实现

```java
@Component
public class ServiceConsumer {
    
    // 即使TargetService本身是急加载的，这里注入的也是一个代理。
    // 只有在第一次调用targetService的方法时，才会去真正访问真正的TargetService实例。
    @Autowired
    @Lazy
    private TargetService targetService;
}
```

2）源码链路

```text
# populateBean 属性注入
AutowiredAnnotationBeanPostProcessor类postProcessProperties()
↓
InjectionMetadata类的inject方法
↓
AutowiredAnnotationBeanPostProcessor resolveDependency()
↓
ContextAnnotationAutowireCandidateResolver getLazyResolutionProxyIfNecessary()
```

源码：目标类使用[TargetSource](https://zhida.zhihu.com/search?content_id=262344949&content_type=Article&match_order=1&q=TargetSource&zhida_source=entity)，代理使用ProxyFactory创建。

```java
// ContextAnnotationAutowireCandidateResolver.java
@Override
@Nullable
public Object getLazyResolutionProxyIfNecessary(DependencyDescriptor descriptor, @Nullable String beanName) {
    // 1. 判断这个依赖是否需要懒加载解析
    // 它检查依赖字段/参数上是否有@Lazy注解，并且注解的value为true（默认就是true）
    return (isLazy(descriptor) ? buildLazyResolutionProxy(descriptor, beanName) : null);
}

// 构建懒加载代理
protected Object buildLazyResolutionProxy(final DependencyDescriptor descriptor, final @Nullable String beanName) {
    // 获取BeanFactory，它将在代理被调用时使用
    BeanFactory beanFactory = getBeanFactory();
    Assert.state(beanFactory instanceof ConfigurableBeanFactory, "BeanFactory must be a ConfigurableBeanFactory");
    final ConfigurableBeanFactory cbf = (ConfigurableBeanFactory) beanFactory;

    // 2. 创建代理对象 【核心】
    // TargetSource：代理的目标来源，这里是一个延迟获取真实Bean的封装
    TargetSource ts = new TargetSource() {
        @Override
        public Class<?> getTargetClass() {
            return descriptor.getDependencyType();
        }
        @Override
        public boolean isStatic() {
            return false;
        }
        // 最重要的方法！当代理的方法被第一次调用时，会触发此方法来获取真正的目标对象
        @Override
        public Object getTarget() {
            // 通过BeanFactory.getBean() 真正地去初始化并获取目标Bean！
            // 此处是懒加载触发的最终地点！
            Object target = beanFactory.getBean(beanName);
            if (cbf instanceof DefaultListableBeanFactory) {
                ((DefaultListableBeanFactory) cbf).registerDependentBean(beanName, ...);
            }
            return target;
        }
        @Override
        public void releaseTarget(Object target) {
        }
    };

    // 3. 使用ProxyFactory生成代理实例
    ProxyFactory pf = new ProxyFactory();
    pf.setTargetSource(ts);
    Class<?> dependencyType = descriptor.getDependencyType();
    // 添加所有需要代理的接口
    if (dependencyType.isInterface()) {
        pf.addInterface(dependencyType);
    } else {
        // 如果目标类不是接口，则使用CGLIB生成子类代理
        pf.setProxyTargetClass(true);
    }
    // 生成并返回代理对象
    return pf.getProxy(cbf.getBeanClassLoader());
}
```

### 3、调用代理时创建

延迟注入方式创建的代理，目标类使用的是TargetSource（LazyInitTargetSource），在getTarget方法中会生成实例对象。

源码调用链路

```text
CglibAopProxy intercept()
↓
LazyInitTargetSource getTarget()
↓
BeanFactory getBean()
```

调用拦截：JdkDynamicAopProxy.invoke() / CglibAopProxy.intercept()

```java
// 伪代码表示代理对象的拦截逻辑
public Object intercept(Object proxy, Method method, Object[] args, MethodProxy methodProxy) throws Throwable {
    // 1. 从TargetSource中获取真实目标Bean
    Object target = this.lazyTargetSource.getTarget();
    // 2. 将方法调用委托给真实目标
    return method.invoke(target, args);
}
```

LazyInitTargetSource类的getTarget方法，依然是使用容器的getBean来获取对象

```java
@Override
public synchronized Object getTarget() throws BeansException {
  if (this.target == null) {
    this.target = getBeanFactory().getBean(getTargetBeanName());
    postProcessTargetObject(this.target);
  }
  return this.target;
}
```