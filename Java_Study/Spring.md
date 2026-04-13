# 一、Spring概述

Spring 是一个开源 Java 企业级一站式开发框架，主要用于简化 Java 应用（尤其是 Web 应用）的开发。学术与工程文献普遍认为，Spring 的核心价值在于通过IoC（控制反转）和 DI（依赖注入）实现松耦合设计，并结合 AOP（面向切面编程）增强模块化能力，从而提高系统的可维护性与扩展性。

它负责实例化、配置和组装 Bean（对象），并将它们管理起来，从而实现控制反转（IoC）和依赖注入（DI）。

Spring = IoC + DI + AOP + 模块化生态

​容器职责：对象的生命周期管理与依赖关系解耦。

​两种类型：基础的 BeanFactory 与功能更全的 ApplicationContext。

​配置方式：从早期的 XML 到现在的 Java 配置类（@Configuration）和自动扫描。

​依赖注入：通过构造器、Setter 方法或注解实现对象间的“自动装配”。

Spring 是一个帮助你“管理对象 + 解耦系统 + 提升开发效率”的框架

广义：spring系列产品/框架

狭义：spring framework框架

## 框架：

一系列约定，标准，工具和代码库的集合，是一个半成品代码，可以使用其中约定的工具或方式进行开发。

## 作用：

简化开发，提升开发效率

# 内容

组件：实现一定功能的对象

容器：管理组件(创建，销毁，保存，获取)

eg：servlet组件与容器(Tomcat)

IOC：控制反转，将资源的控制权(创建，管理，生命周期)交给spring容器。**IoC通过依赖注入实现，需要对象时spring自动注入。**

eg：现实中的婚介所，让他判断你需要什么

DI：依赖注入对象不自己创建依赖，而是由外部（Spring 容器）注入进来。目的：解耦、方便测试、便于管理

实现IoC需要先把对象注入到容器中

# 注册实验

# 实验1：创建spring项目，注册对象

application文件是spring项目的主入口

```
public static void main(String[] args) {

    SpringApplication.run(Application.class, args);
}
```

我们查看run（）方法

```
public static ConfigurableApplicationContext run(Class<?>[] primarySources, String[] args) {
    return (new SpringApplication(primarySources)).run(args);
}
```

其中调用了SpringApplication对象run方法，返回一个容器对象ConfigurableApplicationContext。该容器对象继承了ApplicationContext对象接口，负责实现loc。

```
public interface ConfigurableApplicationContext extends ApplicationContext, Lifecycle, Closeable
```

打印容器及组件名：

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/0f115e81-61be-4944-8871-2f2030daf623.png)使用@Bean注释在容器中注册一个组件

Spring 会执行被该注解（@Bean）标注的方法，并将方法的**返回值**以单例（默认）形式存入容器。

@Bean（“a”）其中a是指定的组件名（默认与方法名相同）

```
@Bean
//该注释不能注释局部变量
    public Person person(){
        return new Person("张三",18,"男");
    }
```

通过ioc.getBean("person").getClass()可访问到

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f0e7d976-d431-45ba-b29b-e0a301ac42fb.png)

## 问题：

1..NoSuchBeanDefinitionException

从容器中获取组件时，组件不存在，一般是组件名写错或组件未创建

2.NoUniqueBeanDefinitionException

在通过类查找bean对象时，一个类有多个对象，却按类型只获取一个时发生

# 实验2：组件对象属性的获取

四大特性：名字，类型，对象，作用域

组件名全局唯一，但类型不唯一。

获得组件的方法

```
getBean（）返回的对象类型是组件的类型，如下例ioc.getBean("person")返回的是Person
getBeansOfType()是通过类型查找Bean,返回Map<String,类>
getBeanDefinitionNames()返回字符串数组
```

```
System.out.println("通过名字获得组件：" + ioc.getBean("person"));
//System.out.println("通过类类型获得组件：" + ioc.getBean(Person.class));
Map<String, Person> beansOfType = ioc.getBeansOfType(Person.class);
System.out.println("通过类类型获得组件：" + beansOfType);
System.out.println("通过类型+名字获得组件：" + ioc.getBean("person2", Person.class));

```

组件在创建时默认为单实例.

## 非单实例与单实例的区别

单例模式：单实例对象在run（）时就会创建，后续获取的对象都是同一个

非单实例则是容器启动时不会创建,什么时候获取,什么时候创建,其创建的两个对象地址不同

# 实验3：@Configuration配置类的使用

声明一个配置类，将注册行为都放在里面，spring会自动注册。与控制层，服务层映射层的声明一样。

他会单独注册一个组件，在配置类中注册的组件**不会被自动注入**配置类

作用：对要注册的组件进行分类管理

**配置类也是容器中的一个组件**

```
@Configuration
public class PersonConfig {
    @Bean
    public Person person(){
        return new Person("张三",18,"男");
    }
    @Bean("person2")
    public Person person2(){
        return new Person("lisi",18,"女");
    }
}
```

# 实验4：MVC分层Model-View-Controller（模型-视图-控制器） 模式注解

有@Controller、@Service、@Repository、@Component

前三个只是为了标识分层，实际用法与@Component相同，都是将所注释的类添加进容器中

## 1.@Component与@Bean的差别

`@Component` 是**声明式控制**（由 Spring 自动发现并实例化），而 `@Bean` 是**编程式控制**（由开发者手动实例化）

`@Component`


|     |                           |                             |
| -------- | ------------------------------ | -------------------------------- |
| **维度**   | **@Component**                 | **@Bean**                        |
| **作用级别** | **类级别**                        | **方法级别**                         |
| **控制力**  | 由 Spring 决定如何初始化（默认无参构造）       | 由开发者决定（可以加判断逻辑、手动设置属性）           |
| **适用场景** | 业务逻辑层、数据层（Service, Repository） | 第三方库集成、同一个类需要多个不同配置的 Bean        |
| **发现机制** | 依赖 **组件扫描** (Component Scan)   | 依赖 **配置类** (Configuration 类中的方法) |


&nbsp;

## 问题：@component注释的组件名与类名不相同问题

我发现使用组件注解与配置器注解的组件名第一个字母都是小写的（原本的 类名是大写的，如UserDao的组件名为userDao），而用@Bean注释的组件名与其方法名相同

Spring 自动命名机制就像是一个**智能门卫**：它通常会贴心地把类名的首字母换成小写（如 `User` 变 `user`），方便你像使用普通变量一样调用它；但如果你给它一个像 `CPUProcessor` 这样“威严”的全大写缩写开头，它会出于尊敬（遵循规范）保持原貌，不做任何改动。

**解决办法**是手动指定命名或在命名时遵循命名规则

## 2.分层注解起作用的前提是，注释的组件在主程序所在的包下及其子包结构下

若不在，则需使用批量扫描@ComponentScan（basePackages=“<包名>”）添加，表示在该包下进行扫描（扫描该包及其子包下的所有文件），同时注册其中的组件。**一般从性能考虑，该范围越小越好。**

**过滤机制**：支持使用 `includeFilters`（包含）和 `excludeFilters`（排除）来微调扫描逻辑。例如，排除所有的 `@Controller` 类。

@ComponentScan(basePackages = {"com.example.service", "com.example.util"})

# 实验5：按需导入@import（）或@Bean导入第三方包

## 1.是用@Bean，手动实例化导入

## 2.在组件扫描范围的任意一个组件上添加@import（类名.class）

在主类上的注释添加太多会显得太臃肿,可以新创建一个配置类,将除了主类注释的其他注释移走

由于 `@Import` 导入的类没有通过 `@Component("name")` 指定名字，Spring 默认会生成一个较长的全路径名。如果你需要通过名称获取它，建议配合 `@Bean` 或者在类上补上注解。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/093b4b46-7f34-449f-83fd-37a02ac8bec9.png)


|      |                           |                     |
| --------- | ------------------------------ | ------------------------ |
| **维度**    | **@ComponentScan**             | **@Import**              |
| **工作方式**  | **被动发现**。根据路径“广撒网”。            | **主动指定**。精准定位目标。         |
| **依赖注解**  | 被扫描的类**必须**有 `@Component` 等注解。 | 被导入的类**无需**任何 Spring 注解。 |
| **使用场景**  | 扫描自己写的业务代码。                    | 引入第三方库、配置模块、动态逻辑组件。      |
| **配置复杂度** | 配置简单，一行代码管一个包。                 | 功能强大，支持编写逻辑进行动态导入。       |


# 实验6:@Scope调整组件的作用域

1. @Scope(“prototype”)  ,非单实例
2. @Scope(“singleton”)  ,单实例(**默认值**)
3. @Scope(“request”)  ,同一请求实例
4. @Scope(“session”)  ,同一会话实例

==单实例除了容器启动时创建,后续获取对象都是同一个,而非单实例,在容器启动时不会创建,后续每次获取都会创建一个,是不同对象==

# 实验7:@Lazy懒加载和factoryBean

- **核心功能**：`@Lazy` 用于**延迟** Bean 的初始化。加Spring容器的启动速度。一般容器会加载所有组件。
- **默认行为**：==Spring 容器启动时默认会“预执行”（Pre-instantiation）所有单例 Bean==，而 `@Lazy` 会将其推迟到**第一次使用**时。
- **作用位置**：可用于 `@Component` 类、`@Bean` 方法，以及 `@Autowired` 注入点。
- **解决问题**：优化启动速度、节省内存资源、解决特定的**循环依赖**问题。

在注入点使用 `@Lazy` 时，Spring 会生成一个 CGLIB 或 JDK **动态代理**。虽然这种开销很小，但在对**性能极度敏感**的场景下，需要权衡代理调用带来的细微延迟。

***容器启动完成之前不会创建懒加载对象,什么时候获取什么时候创建***

## FactoryBean

- **核心本质**：`FactoryBean` 是一个**工厂接口**，它本身也是一个 Bean，但其核心职责是**产生其他 Bean 的实例**。
- **解决问题**：用于封装**非常复杂**的实例化逻辑，尤其是那些无法简单通过 `new` 或 `@Bean` 完成的第三方库集成。
- **双重身份**：它不仅代表工厂本身，还代表工厂生产出的“产品”；在容器中通过不同的访问方式可以获取这两者。工厂造出的对象与工厂同名，一般会使用＆工厂名指向工厂对象
- **对比概念**：++它与++ `BeanFactory` ++完全不同++，后者是整个 Spring 的“心脏”（容器接口），而 `FactoryBean` 只是容器里的一个“加工厂”

### 实现方法:

要实现一个 `FactoryBean`，你需要实现以下三个核心方法：

- `T getObject()`：返回由工厂创建的 Bean 实例（生产咖啡的过程）。
- `Class<?> getObjectType()`：返回创建的 Bean 的类型。
- `boolean isSingleton()`：确定生产出来的 Bean 是不是单例。

#### 为什么不直接用 @Bean？

虽然 `@Bean` 也能处理初始化，但 `FactoryBean` 在以下场景具有不可替代性：

- **高度抽象的集成**：例如 MyBatis。MyBatis 的 `SqlSessionFactoryBean` 就是一个著名的 `FactoryBean`。它需要扫描 XML、连接数据库、解析配置，最后产出一个 `SqlSessionFactory`。如果用 `@Bean` 写，代码会极其臃肿且难以维护。
- **动态代理生成**：如果你需要根据某些规则，在运行时动态生成一个代理对象（如 AOP 或远程调用 RPC 的客户端桩），`FactoryBean` 是最佳的封装载体。

# 实验9：@Conditional 条件注册

使用方法：@Conditional(继承condition类.class)

spring在加载到这个注解时会先执行你重写的Condition类对象中的match方法，在自定义规则时，ConditionContext 可以让你摸清容器的“家底”，包括：getBeanFactory()（获取容器）、getEnvironment()（获取配置）、getResourceLoader()（获取资源路径）。只有match返回true时，对象才会被注册。(@Bean不能省，在@Configration上也一样)

## @Conditional的派生类

&nbsp;

派生注解	典型使用方法示例	使用效果（触发条件）

@ConditionalOnProperty	@ConditionalOnProperty(name = "module.enabled", havingValue = "true")	当配置文件中 module.enabled 的值为 true 时加载。

@ConditionalOnClass	@ConditionalOnClass(name = "com.alibaba.druid.pool.DruidDataSource")	当项目依赖中存在指定的类（.class文件）时加载。

@ConditionalOnMissingBean	@ConditionalOnMissingBean(UserService.class)	兜底策略：只有当容器中没有该类型的 Bean 时才创建，方便用户自定义覆盖。

@ConditionalOnBean	@ConditionalOnBean(DataSource.class)	只有当容器中已经存在指定的 Bean 时，才加载当前 Bean。

@ConditionalOnMissingClass	@ConditionalOnMissingClass("org.apache.log4j.Logger")	当类路径下不存在指定的类时才生效，常用于版本兼容排除。

@ConditionalOnResource	@ConditionalOnResource(resources = "classpath:config/extra.xml")	检查类路径下是否存在指定的资源文件（如 XML、txt）。

@ConditionalOnWebApplication	@ConditionalOnWebApplication(type = Type.SERVLET)	判断当前应用是否为 Web 应用（Servlet 环境或 Reactive 环境）。

@ConditionalOnExpression	@ConditionalOnExpression("${nodes.count} > 1 && ${nodes.count} < 10")	使用 SpEL 表达式进行复杂的逻辑运算判断。

@ConditionalOnJava	@ConditionalOnJava(JavaVersion.SEVENTEEN)	根据当前运行的 Java 版本（如 Java 17）决定是否加载。

---

# 注入实验

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/24f05c72-9650-41f4-be49-3534ed158fcb.png)

# 实验1：@Autowired自动装配实现**依赖注入（Dependency Injection, DI）** 的核心工具,@Qualifier,@Primary

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/3182540c-848e-4424-ac12-9278a79b39a4.png)该输出是在@Data注释后自动重写了toString方法的输出

在有@Data注释的UserController类中注入两个对象，一个没用@Autowired，一个有（person）

## 重点:

@Autowired的注入规则：类型优先，名称(变量名)备选；如有冲突，可以使用**required=false**使该依赖非必须,或者在注册组件时使用**@Primary**注释该组件为该类型的主组件(默认使用的组件),这样就不要求名字匹配了,在有多个组件与默认组件的情况下,还可以使用Qualifier 精确指定指定(**@Qualifier(“name“)**)(没有默认组件也行)。

与注入对象也有关系，对象是Person若容器中**只有一个组件**,就按类型匹配;若有多个,先按类型再名字,若对象是List

&nbsp;

类则全User组件都注入，若是Map<String,Person> 就是名称与组件

## @Autowired与@Resource区别


|        |                                           |                                               |
| ----------- | ---------------------------------------------- | -------------------------------------------------- |
| **特性**      | **@Autowired (Spring)**                        | **@Resource (Java/Jakarta EE)**                    |
| **来源**      | `org.springframework.beans.factory.annotation` | `javax.annotation.resource` 或 `jakarta.annotation` |
| **默认匹配顺序**  | **先类型 (byType)**，再名称 (byName)                  | **先名称 (byName)**，再类型 (byType)                      |
| **指定名称的方式** | 配合 `@Qualifier("name")`                        | 使用 `name` 属性：`@Resource(name="...")`               |
| **注入位置**    | 属性、构造器、Setter 方法、普通方法                          | 属性、Setter 方法（不支持构造器注入）                             |
| **空值处理**    | `required` 属性，默认必须存在 (true)                    | 不支持 `required` 配置，找不到则直接报错                         |
| **适用范围**    | 仅限 Spring 项目                                   | 只要支持 JSR-250 规范的容器（如 GlassFish, Tomcat 等）          |


# 实验2：构造器或setter注入

在要注入组件的组件下编写构造函数，sprig会在构造组件时自动从容器中寻找需要使用到的组件。

核心要点总结

​强制依赖：确保 Bean 在创建时所有必需的依赖项都已准备就绪。

​不可变性：配合 final 关键字使用，防止对象在初始化后被篡改。

​无感注解：如果类只有一个构造函数，@Autowired 注解可以省略。

​测试友好：不需要启动 Spring 容器即可通过普通 new 操作进行单元测试。

缺点是对**循环依赖敏感**，发生时需重构构造函数或使用@Lazy懒加载注释


|     |                            |                       |
| -------- | ------------------------------- | -------------------------- |
| **维度**   | **构造器注入 (Constructor)**         | **Setter 注入 (Setter)**     |
| **反射目标** | `java.lang.reflect.Constructor` | `java.lang.reflect.Method` |
| **注入时机** | Bean 实例化瞬间完成                    | Bean 实例化之后，初始化之前           |
| **对象状态** | 创建出来就是完整的，不可变                   | 先创建不完整对象，后补充属性             |
| **循环依赖** | **无法自动解决**（容易死锁）                | **可以解决**（通过三级缓存机制）         |
| 使用方法     | 重构构造函数                          | 在setXXX函数上用@Autowired修饰    |


同：都使用了反射机制

构造器注入要求发生后必须返回一个**完整的实例化对象**，而setter不用

## 反射机制

### 1.它是什么

**反射机制（Reflection）** 被形象地称为程序的“自省”能力。它允许程序在**运行状态（不是编译状态）**中，对于任意一个类，都能够知道这个类的所有属性和方法；对于任意一个对象，都能够调用它的任意方法和属性。这种动态获取信息以及动态调用对象方法的功能称为 Java 语言的反射机制

### 2.它的运行过程

获取Class对象

`Class<?> clazz = Class.forName("com.example.User"); // 通过全类名获取`

强制解析类信息获取构造器、方法和属性

```
Constructor<?> constructor = clazz.getConstructor(String.class); // 获取构造器
Method method = clazz.getDeclaredMethod("sayHello"); // 获取私有方法
Field field = clazz.getDeclaredField("name"); // 获取属性
```

获取到信息后，你可以绕过常规的 `new` 关键字来创建对象并执行方法。

```
Object obj = constructor.newInstance("张三"); // 动态创建实例
method.setAccessible(true); // 暴力反射：允许访问私有成员
method.invoke(obj); // 动态执行方法
```

### 3.作用

反射机制是 Java 语言从“静态”向“动态”跨越的关键桥梁。它赋予了程序在运行时“*临时起意*”的能力：不需要在写代码时就把一切写死，而是可以在程序跑起来之后，根据配置、注解或用户输入，动态地加载类、创建对象和调用方法。虽然它带来了一定的性能损耗，但其提供的**强大解耦能力**，正是现代 Java 繁荣生态（如 Spring 框架）的基石

# 实验3：xxxAware接口（Aware回调）的使用

==通过实现接口的方式（实现其中的set方法），**注入**容器中的组件，然后访问容器**底层**信息，常用于开发插件和底层框架。有些可以用@Autowired直接注入组件替代==

**Aware 接口**是一系列以 "Aware" 结尾的回调接口。它的核心作用是让 Bean 能够“意识到”并**感知**到 Spring 容器的存在，从而**获取容器内部的特定资源**。

### 核心要点总结

- **功能定位**：打破 IOC 的透明性，让 Bean 主动获取容器控制权或环境信息。
- **回调机制**：Spring 容器在 Bean 初始化的特定阶段，会自动调用 Aware 接口的方法。
- **常见接口**：`BeanNameAware`（获知自己的名字）、`BeanFactoryAware`（获取工厂）、`ApplicationContextAware`（获取上下文）。
- **设计权衡**：增强了功能，但增加了代码对 Spring 框架的**耦合度**
- 执行时机  
Aware 接口的回调发生在 Bean 生命周期的**初始化阶段**。 具体顺序是：**实例化 -> 属性注入 -> Aware 回调 -> BeanPostProcessor 前置处理 -> 初始化方法（@PostConstruct）**。 这保证了当你在初始化方法中使用这些感知的资源时，它们已经被赋值了。

```
@Data
@Service
public class Hh implements  BeanNameAware, BeanFactoryAware {
    @Autowired
private Environment environment;//可以替代Aware方式
private String beanName;
    private BeanFactory beanFactory ;
//@Override
//    public void setEnvironment(org.springframework.core.env.Environment environment) {
//        this.environment=environment;
//    }
    public void print(){
        System.out.println(environment.getProperty("JAVA_HOME"));
        System.out.println(environment.getProperty("os.name"));
        System.out.println(environment.getProperty("user.name"));
        System.out.println(environment.getProperty("user.home"));
        System.out.println(environment.getProperty("user.dir"));
        System.out.println(environment.getProperty("java.version"));
        System.out.println(environment.getProperty("java.vendor"));
        System.out.println(beanName);
        System.out.println(beanFactory);

    }

    @Override
    public void setBeanName(String name) {
        this.beanName=name;
    }

    @Override
    public void setBeanFactory(BeanFactory beanFactory) throws BeansException {
        this.beanFactory=beanFactory;
    }
}
```


|                        |                     |                                            |
| --------------------------- | ------------------------ | ----------------------------------------------- |
| **接口名称**                    | **感知到的对象 / 资源**          | **核心方法**                                        |
| **BeanNameAware**           | 当前 Bean 在容器中的 **ID/名称**  | `setBeanName(String name)`                      |
| **BeanFactoryAware**        | 当前的 **Bean 工厂**（低级容器）    | `setBeanFactory(BeanFactory factory)`           |
| **ApplicationContextAware** | **Spring 上下文**（高级容器，最常用） | `setApplicationContext(ApplicationContext ctx)` |
| **EnvironmentAware**        | 系统 **环境变量与属性** 配置        | `setEnvironment(Environment env)`               |
| **ResourceLoaderAware**     | 资源加载器（用于读取文件、URL等）       | `setResourceLoader(ResourceLoader loader)`      |


# 实验4：@Value的使用

用来给变量赋值，可以赋值字面值，动态变量，表达式

`@Value` 注解是实现 **外部化配置注入** 的核心手段。它就像是程序里的“传声筒”，负责把配置文件（如 `application.properties`）、环境变量或系统属性中的具体数值，精准地传递到代码的变量中。

### 核心要点总结

- **功能定位**：将外部配置（静态数值、表达式结果）注入到 Bean 的属性中。
- **三大用法**：注入普通字符串、读取配置占位符 `${...}`、执行 SpEL 表达式 `#{...}`。
- **默认值支持**：支持冒号语法设置缺省值，防止配置缺失导致启动失败。
- **使用限制**：只能注入到 Spring 管理的 Bean 中，不支持静态变量（static）的直接注入。这是因为反射注入是在**对象实例**上进行的，而静态变量属于类，*解决方法*：可以通过非静态的 Setter 方法注入

### 底层工作原理：从“配置”到“变量”

`@Value` 的实现逻辑比 `@Autowired` 稍微复杂一点，它涉及到一个叫 `AutowiredAnnotationBeanPostProcessor` 的处理器。

1. **扫描与提取**：Spring 在初始化 Bean 时，发现属性上有 `@Value` 注解。
2. **解析占位符**：如果是 `${...}` 格式，Spring 会调用 `PropertyPlaceholderHelper` 去配置中心（如 `application.yml`）寻找对应的值。
3. **解析表达式**：如果是 `#{...}` 格式，Spring 会启动 **SpEL 解析引擎** 动态计算结果。
4. **类型转换**：Spring 发现你的变量是 `int` 类型，但配置是字符串 `"80"`，它会利用内置的 `ConversionService` 自动完成类型转换。

与之相似的是**@ConfigurationProperties**，它注入一组有层级的配置项

### 为什么不直接用Aware回调或自动注入


|       |                               |                          |                        |
| ---------- | ---------------------------------- | ----------------------------- | --------------------------- |
| **维度**     | **@Value**                         | **@Autowired / @Resource**    | **Aware 接口**                |
| **数据源**    | 外部配置文件、环境变量、计算表达式                  | Spring 容器中的其他 Bean 实例         | Spring 容器本身及其环境对象           |
| **处理引擎**   | `PropertyPlaceholderHelper` / SpEL | `DependencyDescriptor` / 反射匹配 | `BeanPostProcessor` 专门的回调方法 |
| **耦合度**    | 低（仅耦合配置 key）                       | 中（耦合其他组件接口）                   | 高（耦合 Spring 框架接口）           |
| **注解使用场景** | 配置数据                               | 业务组件                          | 容器底层资源，且注解无法满足或处于底层框架开发时    |


@Value取的值是散乱的，没有明确组件，**@Autowired注入需要已有组件** ，**Aware 接口获取底层参数的时机最早。**

## SqEL

**SpEL**（Spring Expression Language）是 Spring 框架核心特有的 **表达式语言**。它类似于一种“程序中的脚本”，允许你在程序运行过程中，通过一段简短的字符串完成复杂的逻辑运算、属性访问或方法调用。

功能：

逻辑表达式，三元运算

#### 访问 Bean 的属性

它可以直接“伸手”去拿另一个 Bean 里的数据。

- `#{orderService.totalAmount}` → 获取名为 `orderService` 的 Bean 的 `totalAmount` 属性。

#### 调用方法

甚至可以调用静态方法或实例方法。

- `#{T(java.lang.Math).random()}` → 调用 Java 的静态数学函数。
- `#{userService.getName().toUpperCase()}` → 获取名字并转大写。

#### 集合操作（非常强大）

SpEL 支持对 List 或 Map 进行“投影”和“过滤”。

- `#{users.?[age > 20]}` → 过滤出所有年龄大于 20 的用户


|     |                              |                                        |
| -------- | --------------------------------- | ------------------------------------------- |
| **特性**   | **${...} (Property Placeholder)** | **#{...} (SpEL)**                           |
| **本质**   | **查表**。从配置文件里根据 **Key 找 Value**。  | **运算**。执行一段逻辑并返回结果。                         |
| **能力**   | 仅限于字符串替换，不支持逻辑计算。                 | 全能。支持调用方法、访问对象、逻辑判断。                        |
| **执行时机** | 较早。在 Bean 初始化前的配置解析阶段。            | 较晚。在 Bean 实例化过程中的动态计算。                      |
| **组合使用** | 不能包含 SpEL。                        | **可以包含占位符**，例如 `#{ '${app.price}' * 0.8 }`。 |


**可能发生的问题**：

- **SpEL 注入攻击（安全风险）**： 由于 SpEL 可以执行 Java 代码（比如 `Runtime.getRuntime().exec()`），如果你的表达式是直接接收用户输入拼接而成的，黑客就可以通过 SpEL 远程执行命令。**切记：永远不要在 SpEL 中直接拼接不受信任的用户输入。**
- **性能开销**： 相比于纯 Java 代码，SpEL 的解析是有性能损耗的。虽然 Spring 对解析后的表达式有缓存机制，但在高性能循环逻辑中，应尽量避免过度使用。

# 实验5：@PropertySource和ResourceUtils包

管理配置文件，引入配置文件，使@Value能访问到，可以有效防止配置文件过于臃肿的问题

`@PropertySource` 注解的作用是 **指定资源文件（通常是** `.properties` **文件）的位置**，并将其内部的配置信息加载到 Spring 的 `Environment` 环境中。

通常与 `@Configuration` 组合，通过 `${...}` 或 `@Value` 提取数据。

classpath:  是资源加载协议的一种,若还未编译表示从当前项目的resource目录下开始,或target/classes中,若打包为jar包,则从jar包根目录开始

classpath*:  扫描类路径下**所有**的目录和 JAR 包，把所有符合名字的文件全部收集起来。常用于模块化开发。例如每个子模块都有一个 `bean-config.xml`，主容器需要用 `classpath*:bean-config.xml` 把它们全部加载进来。


|         |                       |                                    |
| ------------ | -------------------------- | --------------------------------------- |
| **前缀**       | **示例**                     | **查找位置**                                |
| `classpath:` | `classpath:api.prop`       | 从类路径（当前项目及 JAR 包）寻找。                    |
| `file:`      | `file:/opt/config/db.prop` | 从文件系统的绝对路径寻找（受操作系统限制）。                  |
| `http:`      | `http://config-server/cfg` | 从网络 URL 地址下载并加载。                        |
| **(无前缀)**    | `WEB-INF/web.xml`          | 取决于当前的 `ResourceLoader`（通常指 Web 应用根目录）。 |


```
@Configuration
@PropertySource(value = "classpath:website.properties", encoding = "UTF-8")
public class AppConfig {

    @Value("${site.name:11}")
    private String siteName;

    @Value("${site.url}")
    private String siteUrl;

    // 输出加载结果
    @PostConstruct
    public void init() {
        System.out.println("加载站点：" + siteName + "，地址：" + siteUrl);
    }
}
```

## 问题

**不支持 YAML 文件**：这是一个经典的“坑”。`@PropertySource` 默认的工厂类只能解析 `.properties` 和 `.xml` 文件。如果你强行指定一个 `.yml` 文件，Spring 不会报错，但它无法正确解析其中的层级结构。

- *解决方法*：需要自定义一个实现 `PropertySourceFactory` 接口的类，利用 `YamlPropertySourceLoader` 来支持 YAML。
- **配置覆盖顺序**：Spring 加载配置遵循“先来后到”但“后者优先”的策略。

## ResourceUtils

`ResourceUtils` 是一个极其轻量且实用的**资源定位辅助类**。Spring 官方更推荐使用 `ResourceLoader` 接口或 `Resource` 抽象。


|                               |                        |
| ---------------------------------- | --------------------------- |
| **方法名**                            | **作用描述**                    |
| `getFile(String location)`         | 将路径解析为 `File` 对象。最常用的方法。    |
| `getURL(String location)`          | 将路径解析为 `URL` 对象，支持网络资源。     |
| `isClasspathResource(String path)` | 判断一个字符串是否以 `classpath:` 开头。 |
| `isUrl(String resourceLocation)`   | 判断是否是一个合法的 URL 路径。          |


### 深度解析：JAR 包环境下的“大坑”

这是使用 `ResourceUtils` 时**最重要**的一个知识点。

当你使用 `ResourceUtils.getFile("classpath:...")` 时，它的底层原理是尝试去文件系统里寻找一个真实的物理路径。

- **开发阶段**：代码运行在 IDE 中，资源在 `target/classes` 文件夹下，它是物理存在的，所以**运行正常**。
- **部署阶段**：项目打成了 `.jar` 包。此时资源被压缩在 JAR 文件内部，它不再是一个独立的物理文件，而是一个**字节流**。

**结果**：在 JAR 包环境下调用 `getFile()` 会抛出 `FileNotFoundException`。

# 实验6:@profile 多环境

用于动态判断不同组件下应该使用的类,底层是@ConditionalOnClass.

使用方法是在需要在不同环境生效的组件上注释,@Profile(“环境标识“),环境标识可以是数组,标识多个环境标识对应该组件.默认激活default(要自己定义否则会报错).修改时在工程文件.properties中添加spring.profiles.active=环境标识,或命令行参数java -jar app.jar --spring.profiles.active=prod激活来更换环境.

`@Profile` 注解是实现 **环境隔离（Environment Isolation）** 的核心工具。它允许你将某些 Bean (类或方法)标注为“特定环境专属”，只有当该环境被激活时，这些 Bean 才会加载到 Spring 容器中。通过对 Bean 分组，实现在**不同环境**（如开发、测试、生产）下切换不同的逻辑或配置。支持逻辑表达式（如 `!prod`、`dev & test`）进行更细粒度的控制。

# 原生使用Spring的方法

使用new的方式启动容器，Bean等文件通过配置文件定义导入

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/7069a497-7cd6-4b6e-9203-0b094e0d1c4a.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/938b78d5-0fc3-4aad-be3c-0d51044e62dc.png)

# 生命周期

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f078bf8f-9c1a-4ae8-afa8-084e1d6da5b3.png)

## 1，生命周期的定义

一个对象从被创建到销毁所经历的过程。像Servelet，vue的生命周期

# 实验1：@Bean的生命周期(单例多例不同)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/940dbe43-4737-4e06-b077-8554edd98952.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f4a0e71a-0161-4baa-a838-bc87fd01202d.png)

> Spring Bean 的生命周期主要包含四个核心阶段：实例化（Instantiation）、属性赋值(依赖Bean注入)（Populate Properties）、初始化（Initialization）和销毁（Destruction）。这四个主轴之外，Spring 穿插了多种扩展点（如各种 Aware 感知接口、BeanPostProcessor 后置处理器），允许开发者在 Bean 的创建过程中进行高度自定义的操作。

整个Bean的生命周期分为**实例化周期**（运行组件构造函数,完成实例化）[→**后置处理器** AutowiredAnnotationBeanPostProcessor(在 Bean 实例化的初期介入扫描并缓存依赖元数据(识别有@Autowired的属性),等待反射注入)]→**属性赋值**(**反射机制**，需要注入组件的创建,流程相同,套娃)→**Aware 接口回调**(如果 Bean 实现了 `BeanNameAware`、`ApplicationContextAware` 等接口，Spring 会调用对应的方法，把 Bean 的名字、甚至 Spring 容器本身传递给 Bean。)→postProcessBeforeInitialization**拦截**(AOP,需实现BeanPostProcessor接口)→**初始化周期**(@postConstruct,afterPropertiesSet(),以及Bean的init函数)→postProcessAfterInitialization**拦截**→**运行(使用Bean)**→**销毁周期**(@PreDestroy,DisposableBean的destroy,Bean的destroy)→容器结束.

==多例Bean没有销毁阶段==

个人认为InitializingBean是初始化Bean的工具,所以在Bean初始化方法前创建,二者为一个标准的初始化,而@postConstruct用以修饰初始化之前的操作,销毁周期亦然.

在Spring框架中，Bean的创建顺序通常由依赖关系决定：**没有依赖关系的Bean会优先创建**，而有依赖关系的Bean会在其依赖的Bean创建完成后才创建,同级按字母顺序创建。==注意这里指的是Bean的初始化，是上述阶段中的属性赋值阶段==。

查看@Bean的源码，可以看见name()，initMethod()，destroyMethod()，autowireCandidate()，bootstrap()，defaultCandidate()等方法，这些方法表示可以在使用Bean注释时通过**更改其参数**实现对应效果，如name=“”，就是指定生成组件名。

可以明确看出Bean的生命周期中有initMethod()，destroyMethod()

在实验中我们创建一个程序分别测试

```
@Data
public class Alive implements InitializingBean, DisposableBean {
    private String name;
    private String password;
    private Dog dog;
    private Person person;

    @Autowired
    public void setDog(Dog dog) {
        System.out.println("Dog对象被注入了");
        this.dog = dog;
    }
    @Autowired
    public void setPerson(Person person) {
        System.out.println("Person对象被注入了");
        this.person = person;
    }

    public Alive() {
        System.out.println("Alive构造方法");
    }
    private void init() {
        System.out.println("Alive Bean初始化方法");
    }
    @PostConstruct
    public void initAlive() {
        System.out.println("Alive PostConstruct初始化方法");
    }
    @PreDestroy
    public void predestroyAlive() {
        System.out.println("Alive PreDestroy销毁方法");
    }
    private void destroyAlive() {
        System.out.println("Alive Bean销毁方法");
    }
    public void destroy() {
        System.out.println("Alive DisposableBean销毁方法");
    }

    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("Alive InitializingBean初始化方法");
    }
}

```

```
@Configuration
public class AliveConfig {
    @Bean(initMethod = "init",destroyMethod = "destroyAlive")
    public Alive alive(){
        return new Alive();
    }
}
```

```
@Component
public class Processor implements BeanPostProcessor {

     @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        System.out.println("BeanPostProcessor postProcessBeforeInitialization方法被调用，beanName：" + beanName);
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        System.out.println("BeanPostProcessor postProcessAfterInitialization方法被调用，beanName：" + beanName);
        return bean;
    }
}
```

 ![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f9fd488a-7736-4f66-889e-12594e9be1d0.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/cac80686-e5b6-436c-9cd1-dbb5325658cf.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/2b644235-a5f4-4b73-bd71-a834ac481148.png)

由上图可见，当一个组件要被创建时会先创建需要被注入的组件，若需要被注入的组件有多个则按先后顺序创建与注入，最后按先创建后销毁的规则销毁。

Spring容器先创建配置器组件→MVC层组件→配置器中的Bean组件,**同一阶段的组件一般按照字符顺序创建.**

## 问题:

### 1.为什么Person组件会先于Alive被创建

这里其实遗漏了项目中的其他组件,因为userController组件先于Alive组件被创建,而前者有使用到Person,所以会先创建Person组件.否则一般情况为:

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/2d860533-6fed-47e5-8c8c-6cb015fdfc67.png)**循环依赖问题：** 假设员工 A 的工作依赖员工 B，而员工 B 的工作又依赖员工 A。Spring 遇到这种情况时，巧妙地利用了“三级缓存”机制提前暴露了刚刚经过第 1 步“**实例化**”（还没进行属性赋值）的“**半成品**”对象。这样 B 就能先拿到 A 的引用完成组装，从而完美解决了单例模式下的 setter 注入循环依赖。

- **AOP 代理的提前创建：** 一般情况下，AOP 的代理对象是在生命周期的第 6 步（后置处理）创建的。但是，如果发生了上述的“循环依赖”，为了保证注入给其他 Bean 的不是原始对象而是代理对象，**AOP 代理的生成会被提前到“实例化”之后、“属性赋值”之前。**
- **生命周期的作用域差异：** 以上描述的完整生命周期主要针对**单例**（Singleton）Bean。对于多例（Prototype）Bean，Spring 容器只负责将其“生”出来（经历**实例化到初始化完毕**），之后就把这个 Bean 抛给调用者了，容器不再管理它的生命，因此也不会触发生命周期的“销毁”阶段。

如图,Dog改为多例Bean

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/b11c5cf3-0756-4c70-80c5-99eb23862cc1.png)

# Spring容器的生命周期

Spring容器（ApplicationContext）的生命周期是宏观层面的统筹过程，主要包含五个核心阶段：**环境准备与配置加载**、**容器初始化与核心组件注册**、**Bean的实例化与装配**（即之前提到的Bean生命周期）、**容器就绪与运行**、以及最后的**容器销毁**。这个完整的生命周期核心逻辑都高度集中在源码的 `refresh()` 方法中。

# 实验2：@Autowired的实现，自定义注释

> 、`@Autowired` 的底层运作是一场基于反射机制的自动化装配秀，它由后置处理器 `AutowiredAnnotationBeanPostProcessor` 在 Bean 实例化的初期介入扫描并缓存依赖元数据，随后在属性赋值阶段，依托 IoC 容器强大的解析能力（默认按类型，辅以按名称）精准匹配目标 Bean，最后利用反射强行将依赖项注入到当前对象中；它不仅彻底消除了手动硬编码依赖的耦合痛点，还能与 `@Qualifier`、`@Primary` 等注解灵活配合以应对复杂多变的多实例场景，是 Spring 框架达成高度松耦合架构不可或缺的基石。

Autowired源码:

```
@Target({ElementType.CONSTRUCTOR, ElementType.METHOD, ElementType.PARAMETER, ElementType.FIELD, ElementType.ANNOTATION_TYPE})
//表示注解可以标注的位置分别为构造器,方法,,属性,注解
@Retention(RetentionPolicy.RUNTIME)
//生命周期
@Documented
public @interface Autowired {
    boolean required() default true;
}
```

## 自定义注解

自定义注解主要包含三个核心环节：**第一步是“声明注解”**（使用 `@interface` 及元注解），**第二步是“使用注解”**（贴在类、方法或字段上），**第三步也是最重要的一步是“解析注解”**（利用反射机制或 Spring AOP 编写拦截逻辑）。

```
@Target({ ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface UUID {
    int min() default 0;
    int max() default 100;
}
```

BeanPostProcessor

```

@Component
public class UUIDPostProcessor implements BeanPostProcessor {
    private final Random random = new Random();

    // 在 Bean 的初始化阶段（Init-method 之前）执行
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
        // 拿到当前正在入职的员工（Bean）的所有属性柜子
        Field[] fields = bean.getClass().getDeclaredFields();

        for (Field field : fields) {
            // 检查柜子上有没有贴 @UUID 兑换券
            if (field.isAnnotationPresent(UUID.class)) {
                // 把兑换券摘下来，看看上面写的范围
                UUID annotation = field.getAnnotation(UUID.class);
                int min = annotation.min();
                int max = annotation.max();

                // 生成指定范围的随机数
                int randomValue = random.nextInt((max - min) + 1) + min;

                // 强行撬开私有属性的锁（暴力反射）
                field.setAccessible(true);
                try {
                    // 把红包（随机数）塞进柜子（属性）里
                    field.set(bean, String.valueOf(randomValue));
                } catch (IllegalAccessException e) {
                    e.printStackTrace();
                }
            }
        }
        // 把处理好的员工交还给 Spring，让他继续后面的流程
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
        // 后置阶段我们什么都不做，原样返回
        return bean;
    }
}
```

&nbsp;