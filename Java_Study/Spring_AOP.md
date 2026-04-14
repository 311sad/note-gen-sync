# AOP（面向切面编程）

- **核心定义：** Spring AOP（Aspect-Oriented Programming，面向切面编程）是一种编程范式，用于将那些与核心业务无关，但又横跨多个模块的公共功能（如日志、事务、安全校验）抽离出来。
- **解决痛点：** 解决了传统面向对象编程（OOP）中大量重复代码散布在各个业务逻辑中导致的**“代码冗余”和“高耦合”**问题。
- **实现机制：** 底层主要依赖于“动态代理”技术（JDK动态代理与CGLIB）。
- **拓展问题：** 实际开发中容易遇到类内部方法调用导致AOP失效的“坑”，以及与原生AspectJ框架的区别。
- 实现aop的是其代理，不能绕过**代理**直接使用

## 什么是aop

我们可以用**“高级餐厅的运作”**来形象地理解Spring AOP。

假设你的核心业务就是餐厅里的“厨师做菜”。在没有AOP的时候，厨师（核心业务代码）不仅要负责炒菜，还要负责在客人进门时鞠躬欢迎（权限校验/日志记录），做完菜后还要自己收拾盘子、打扫卫生（资源释放/事务提交）。如果出错了，还得自己跑去跟客人道歉（异常处理）。这会让厨师累死，而且做菜的效率极低。

引入了Spring AOP之后，就相当于餐厅聘请了专业的“迎宾员”、“保洁员”和“大堂经理”（这些就是**切面 Aspect**）。客人点单前后，迎宾员和保洁员会在特定的环节（**切点 Pointcut**）自动介入执行他们的工作（**通知 Advice**）。这样一来，厨师只需要专心把菜炒好，其他的琐碎但通用、必须的流程，全由这些外围人员自动“拦截”并代劳了。

## 硬编码（Hardcoding）

就是把可变的参数、数据、路径、密钥等直接**写死**在源代码里，而不是从外部文件、数据库、环境变量或用户输入中动态读取。

## 问题

1. 经典“坑”点：类内部方法调用导致 AOP 失效

这是Spring AOP最容易引发bug的地方。假设类 UserService 中有两个方法 A 和 B。方法 B 上加了AOP拦截（比如 @Transactional 事务注解）。如果外部直接调用 B，AOP是生效的（因为经过了代理对象）；但如果外部调用的是方法 A，然后方法 A 在其内部直接调用了 this.B()，此时 B 的AOP将完全失效。

原因： 内部调用时使用的是目标对象自身的实例（this），直接绕过了Spring生成的代理对象。

解决方法： 可以通过 AopContext.currentProxy() 获取当前的代理对象来调用方法B，或者重构代码将方法B移到另一个类中。

2. Spring AOP 与 AspectJ 的区别

Spring AOP 是一种“运行时代理”，它相对轻量级，只支持对Spring容器管理的Bean进行方法级别的拦截，且不需要特殊的编译器。

AspectJ 是一个非常强大且完整的AOP框架，它属于“**编译**时织入”或“**类加载**时织入”。它可以拦截不仅限于方法调用，甚至可以拦截字段的修改和对象的创建，性能通常比Spring AOP稍好，但配置和学习成本较高。日常开发中，绝大部分场景用Spring AOP就足够了。

3. 底层代理方式的选择

Spring AOP 默认会根据目标类是否有实现接口来智能选择：如果有接口，默认使用 JDK 动态代理；如果没有接口，则强制使用 CGLIB 生成子类来进行代理。

# 静态代理与动态代理

解决代码硬编码问题，降低耦合性

耦合性过高：牵一发而动全身，修改难度大

耦合性过低：各自为政，每个都要改

## 静态代理

编译时确定代理对象，本质是**套壳**，使用传入的参数对象，调用该参数的函数。

优点：实现简单

缺点：无法复用，要为不同的类对象编写代理类

## 动态代理（jdk动态代理和CGLIB）

运行时确定代理对象，本质是使用了**反射**，拦截目标方法的调用，由动态代理来执行目标方法，并返回结果。

## 1.jdk动态代理（官方标准库）

- **核心原理**：基于接口代理，通过 `java.lang.reflect.Proxy` 类和 `InvocationHandler` 接口实现。
- **实现步骤**：定义接口与实现类、创建调用处理器、使用 `newProxyInstance` 生成代理对象。
- **应用场景**：**无侵入式（不改变原业务代码）**地为方法添加日志、事务管理或权限控制。
- **局限性**：目标类必须实现至少一个**接口**。无法实现接口中的private方法

```
import java.lang.reflect.Proxy;
@Component
@Data
public class DynamicProxy {
    public static  Object getProxy(Object target){
            return Proxy.newProxyInstance(target.getClass().getClassLoader(),
                    target.getClass().getInterfaces(),
                    ((proxy, method, args) -> {
                        Log.logStart(method.getName(),args);
                        System.out.println(method.getName() + "方法被执行了");
                        Object result = method.invoke(target, args);
                        Log.logEnd(method.getName(),result);
                        System.out.println("结果"+result);
                        return result;
                    }));
    }
}
```

### （1）Proxy.newProxyInstance()

- **功能**：在运行时动态生成代理类的字节码，并实例化出一个代理对象。是将抽++象的代理逻辑转化为具体对象++的关键一步，当我们通过 `Proxy.newProxyInstance` 将处理器绑定到代理类时，实际上是在虚拟机层面建立了一种**映射关系**。
- **三大参数**：类加载器（ClassLoader）确保代理类和目标类在同一个**命名空间**内、接口数组（Interfaces）获取相同的方法签名、调用处理器（InvocationHandler）。
- **返回值**：返回一个实现了指定接口的代理实例，通常需要向下转型（Downcast）使用。
- **字节码的秘密**： 调用此方法时，JVM 实际上是在内存中生成了名为 `$Proxy0`、`$Proxy1` 等类的 `.class` 数据。你可以通过设置系统属性 `saveGeneratedFiles` 来将这些动态生成的字节码保存到磁盘上进行研究。
- **接口顺序与限制**： `interfaces` 参数是一个数组，代理对象可以同时实现多个接口。但要注意，数组中的接口不能重复，且必须是可访问的。此外，JDK 代理最多支持实现 65535 个接口（这是由于 JVM 类文件结构的限制）。

JVM不会重复加载代理类，**一个类型的代理对象只有一个**

`Proxy.newProxyInstance` 内部存在缓存机制。为了避免重复生成相同的代理类字节码，JVM 会根据 `ClassLoader` 和 `Interfaces` 的组合作为键值，在内部缓存中查找已生成的代理类。这意味着对于同一组接口，重复调用此方法并不会导致内存无限制增长，从而保证了生产环境的稳定性。

### （2）InvocationHandler接口

**Object invoke(Object proxy, Method method, Object[] args)**

- **本质**：一个函数式接口，定义了代理对象在被调用时如何处理请求。
- **核心方法**：唯一的 `invoke` 方法，所有对代理对象的操作都会被重定向到这里。
- **作用**：作为目标对象（被代理者）与调用者之间的桥梁，用于插入横切逻辑（AOP）。它让程序具备了“感知能力”。通过这三个参数，处理器可以动态地**判断当前的上下文**，并决定是否执行目标方法，或者修改参数、拦截调用。

#### 参数：

- **proxy**：代表生成的**那个代理对象本身**。通常用于在 `invoke` 内部进行连续调用或作为返回值返回。
- **method**：代表当前正在被调用的**方法对象**（反射获取），注意不是方法集，是**具体的方法**。通过它，你可以知道用户到底是在调用“唱歌”还是“跳舞”。
- **args**：代表调用方法时传入的实际参数数组。
- 返回值：Object result = method.invoke(Object obj, Object... args)，result是调用的方法返回值。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/08f40a6a-e3a8-461f-8eeb-ab048af9f5c4.png) 参数：

- **obj**：调用该方法的对象实例。如果是调用静态方法（static），此参数可以传 `null`。
- **args**：调用方法时需要的参数。如果没有参数，可以不传或传 `null`。

使用过程：

- **定义接口与实现类**：这是JDK代理的硬性要求。代理对象和目标对象都必须实现相同的接口。
- **编写调用处理器 (InvocationHandler)**：这是代理逻辑的核心。你需要实现 `invoke` 方法，在该方法内决定何时调用目标对象的原始方法，并在调用前后插入自定义逻辑。
- **生成代理实例**：通过 `Proxy.newProxyInstance(ClassLoader loader, Class<?>[] interfaces, InvocationHandler h)` 方法动态创建。
- 最后通过代理实例执行原生对象方法

代理类在底层会**重写接口的所有方法**，并在方法内部通过调用 `super.h.invoke()` 来执行处理器的逻辑，这里的 `h` 即是我们传入的处理器实例。这种设计精妙地利用了组合而非继承，确保了代码的整洁与可维护性

#### 可能遇到的问题与相关知识点

在使用过程中，开发者往往会遇到一些深层次的技术细节：

**转型异常 (ClassCastException)**： 这是新手常犯的错误。由于生成的代理对象只是实现了接口，==它并没有继承目标实现类==。因此，你**只能**将代理对象强转为接口类型，而不能强转为目标实现类类型。

- 错误：`UserServiceImpl proxy = (UserServiceImpl) Proxy.newProxyInstance(...)`
- 正确：`UserService proxy = (UserService) Proxy.newProxyInstance(...)`
- **为什么一定要有接口？** 这是因为生成的代理类在底层已经继承了 `java.lang.reflect.Proxy` 类。由于Java==不支持多继承==，代理类无法再继承目标类，只能通过实现相同接口的方式来保证与目标类**具有相同的方法签名**。如果目标类没有接口，则需要使用 **CGLIB**（通过继承目标类实现代理）。
- **自调用问题 (Self-Invocation)**： 这是一个常见的坑。如果在目标类的方法A中直接调用方法B，那么方法B上的AOP增强（如事务）将会失效。这是因为在类内部调用时，走的是 `this` 引用而不是代理对象引用，绕过了“经纪人”。
- **性能考量**： 早期JDK代理性能较低，但从JDK 8开始，其效率已经得到了极大优化。相比CGLIB，JDK代理在生成类时的速度更快，且无需引入额外的第三方库。
- **稳定性**：由于它是**官方标准库的一部分**，在跨版本升级时通常比CGLIB等第三方库具有更好的兼容性与安全性。

## 2. CGLIB

### 1.概述

​核心身份： CGLIB（Code Generation Library）是一个强大的、高性能的字节码生成库，它是 Spring AOP 实现动态代理的两大基石之一。

​实现原理： 采用“继承”方案。它通过底层字节码技术（ASM）在内存中动态创建一个目标类的子类，并重写父类的方法来实现增强。

​适用场景： 当一个类没有实现任何接口时，Spring AOP 会自动动用 CGLIB 来完成代理工作。

​局限性： 无法代理 final 类、final 方法以及 private 方法，因为这些在 Java 语法中无法被子类继承或重写。实际应用中可能会出现问题。需要导入第三方jar包，jdk动态代理不需要。创建时性能开销比jdk方式大，执行时相反。

### 2.使用

CGLIB 的核心使用流程（底层视角）

​虽然我们在 Spring 中感受不到 CGLIB 的存在，但其底层的核心步骤如下：

(1)​创建增强器（Enhancer）： 这是 CGLIB 的核心类，负责创建代理对象。

(2)​设置父类（Superclass）： 指定要给哪个类创建代理（即目标类）。

(3)​设置回调（Callback）： 定义拦截逻辑。通常实现 MethodInterceptor 接口，在 intercept 方法中编写增强代码。

(4)​创建代理： 调用 enhancer.create() 生成代理对象。

```
// 简易逻辑示意
Enhancer enhancer = new Enhancer();
enhancer.setSuperclass(UserService.class); // 设置父类
enhancer.setCallback(new MethodInterceptor() {
    @Override
    public Object intercept(Object obj, Method method, Object[] args, MethodProxy proxy) throws Throwable {
        System.out.println("CGLIB: 事务开始...");
        Object result = proxy.invokeSuper(obj, args); // 调用父类（目标类）的方法
        System.out.println("CGLIB: 事务提交...");
        return result;
    }
});
UserService proxy = (UserService) enhancer.create();

```

### 实际开发中常见的“坑”

​

1. 默认代理策略的变化

在 Spring Boot 2.x 之后，官方修改了默认配置：spring.aop.proxy-target-class 默认为 true。这意味着哪怕你的 Service 实现了接口，Spring Boot 也会优先使用 CGLIB 代理。这是为了避免开发者在 Controller 中错误地使用实现类注入（而非接口注入）导致的应用启动失败。

​

2. 无参构造函数的要求

由于 CGLIB 是通过继承来生成子类的，在创建子类实例时，默认会调用父类的无参构造函数。如果你的目标类只定义了有参构造函数而没有显式声明无参构造，CGLIB 可能会在运行时报错。

​

3. 内存溢出风险（Metaspace）

因为 CGLIB 会在运行时不断生成新的类（字节码），如果代码逻辑存在缺陷，导致频繁创建大量的代理对象而没有回收，可能会导致 JVM 的元空间（Metaspace）溢出。当然，在正常的 Spring 管理下，单例 Bean 只会生成一次代理，不会有此风险。

# Spring AOP

核心定义： Spring AOP（Aspect-Oriented Programming，面向切面编程）是一种编程范式，用于将那些与核心业务无关，但又横跨多个模块的公共功能（如日志、事务、安全校验）抽离出来。

​解决痛点： 解决了传统面向对象编程（OOP）中大量重复代码散布在各个业务逻辑中导致的“代码冗余”和“高耦合”问题。

​实现机制： 底层主要依赖于“动态代理”技术（JDK动态代理与CGLIB）。现在以CGLIB为主，减少用户忘记写接口引发的错误。

&nbsp;

&nbsp;