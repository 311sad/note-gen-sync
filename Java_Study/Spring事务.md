1.连接数据库

在工程文件中配置，spring.datasource.*

以前使用JDBCTemplate实现CRUD,DataSource获取数据库信息

2.创建数据库表对应的实体对象

实体类属性与列相对应,使用@Data修饰(自动实现setter,getter,tostring方法)

DAO层

每一个实体类对应一个dao层,用于实现数据库交互.编写相应的SQL逻辑,如使用id查询并返回结果

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/e2896f1b-d0b6-4ab6-bbef-f5d939d5e57d.png)

# 声明式事务

​这是最常用的方式，通过 AOP 在目标方法周围织入事务逻辑，对业务代码无侵入。

​使用步骤：

​配置事务管理器：在配置类中定义 PlatformTransactionManager（如 DataSourceTransactionManager）。

​开启事务支持：在启动类或配置类上添加 @EnableTransactionManagement。

​标注注解：在需要事务支持的 Service 类或方法上添加 @Transactional。

# 编程式事务（手动控制）

​当你需要更细粒度的控制（例如一个方法中只有部分代码需要事务），或者不想依赖 AOP 时使用。

​使用 TransactionTemplate：

​这是 Spring 推荐的编程式做法，它简化了异常处理和资源释放。

```
@Autowired
private TransactionTemplate transactionTemplate;

public void executeTask() {
    transactionTemplate.execute(status -> {
        try {
            // 数据库操作 A
            // 数据库操作 B
            return true;
        } catch (Exception e) {
            status.setRollbackOnly(); // 手动标记回滚
            return false;
        }
    });
}

```

# Spring@Transactional注释

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/61ce8a9c-5edd-4ed4-9bff-7e8ed7c866b8.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/7c205675-cafa-4976-842d-fde3a263165f.png)

## 1.原理

事务管理器有两个方法,提交与回滚

Spring为有该注释的类或方法创建**AOP代理对象,当外部调用该方法时,会调用代理对象的invoke()方法,即拦截器链**方法(前文的++代理对象与切面类++),事务拦截器是一个AOP切面类,在事务刚开始时关闭自动提交,然后通过**反射**执行**目标方法,**在事务成功执行时调用事务管理器的提交方法,会在失败时调用回滚方法

`@Transactional` 的背后是一套完整的代理机制：

1. **Bean 后处理**：Spring 在初始化 Bean 时，发现类或方法上有 `@Transactional`，会为其创建一个 **AOP 代理对象**（通常是 CGLIB 或 JDK 代理）。
2. **拦截调用**：当外部调用该方法时，实际上是调用代理对象的 `invoke` 方法。
3. **事务切面**：
  - **前置**：事务拦截器（`TransactionInterceptor`）通过事务管理器(事务管理器从数据库连接池中获取一个连接，并在事务执行结束时归还)开启事务，并关闭 `autoCommit`。
  - **执行**：通过反射执行目标方法中的业务逻辑。
  - **后置**：若执行成功，提交事务；若抛出异常且匹配回滚规则，执行回滚。
4. **连接绑定**：利用 `ThreadLocal` 确保整个调用链路中的数据库操作使用的是同一个 Connection。

## 2.参数


|                                           |          |       |                                                     |
| ---------------------------------------------- | ------------- | ---------- | -------------------------------------------------------- |
| **属性**                                         | **类型**        | **默认值**    | **说明**                                                   |
| **propagation**                                | `Propagation` | `REQUIRED` | **传播行为**：定义当前事务与已有事务的关系（如：加入还是新建）。                       |
| **isolation**                                  | `Isolation`   | `DEFAULT`  | **隔离级别**：控制并发事务间的可见性（解决脏读、不可重复读等）。                       |
| **timeout**                                    | `int`         | -1 (永不超时)  | **超时时间**：事务执行的最大秒数，超时则自动回滚。                              |
| **readOnly**                                   | `boolean`     | `false`    | **只读标志**：若为 `true`，数据库会进行优化，且该事务内不能执行写操作。                |
| **rollbackFor** **与之对应的是no****rollbackFor** | `Class[]`     | `{}`       | **回滚规则**：指定哪些异常触发回滚（默认仅限 `RuntimeException`）。一般运行时异常都会回滚 |


事务失效的坑

​这是开发中最常遇到的问题。主要原因包括：

​内部调用：在同一个类中，非事务方法调用事务方法，代理对象会失效，导致事务不生效。

​非 public 方法：Spring 默认只对 public 方法进行代理。因为事务的本质是aop代理，默认使用CGLIB，代理对象无法继承父类非public方法

​异常被吞：如果在方法内部用 try-catch 捕获了异常且没有再次抛出，Spring 感知不到异常，依然会提交事务。

​数据库不支持：如 MySQL 使用了 MyISAM 引擎（不支持事务），Spring 也无能为力。