# Mybatis(idea使用时可以安装mybatisX插件)

## 一、概述

是持久层框架，用于简化jdbc开发，解决了jdbc硬编码(常数字符串，在项目配置文件中编写)，与操作繁琐问题。代替了大部分jdbc代码及参数设置和结果集封装。

## 二、使用

### 1.在maven配置文件中导入需要用到的功能依赖，如mybatis，junit，mysql驱动等。

### 2.核心配置文件mybatis-config.xml

配置数据库连接信息与加载sql映射文件（填写至resource中）

### 3.编写sql映射文件

一般起名为<表名>mapper.xml

namespace：命名空间，指的是对应mapper的全限定名(在项目中的位置路径)，起到绑定

   以下是statement内容

mapper接口和区分同名id（sql函数方法）的作用。

id：标识接口中的方法名

resultType:输出结果对象类型，对应编写的实体类要使用全限定名

增删查改：select update insert delete标签

### 4.编写实体类

新建一个pojo包，编写实体类，包含表的各属性与getter，setter方法

### 5.主程序流程

加载核心项目配置

```
// 1. 加载配置文件（从 classpath 读取）
InputStream inputStream = Resources.getResourceAsStream("mybatis-config.xml");

// 2. 创建 SqlSessionFactory
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);

```

获取sqlsession对象

```
SqlSession session = factory.openSession(ture);
//有ture是自动提交，没有是手动
```

执行sql语句

分为传统方式与mapper代理方式

传统方式

session.增删查改方法(全限定名.id［，参数］)

mapper代理(编译后的sql映射文件与mapper的.class文件要在同一目录下，编译前可以分在resources与对应包下，sql映射文件**不能放在resources新建包下，但是可以把.换成/，编译完后自动在一个文件夹**)

获取mapper对象

UserMapper mapper = session.getMapper(UserMapper.class);

填入的是对应实体mapper

通过mapper调用sql函数

```
// 查询
User user = mapper.selectById(1);
List<User> list = mapper.listAll();

// 新增
mapper.insertUser(user);

// 修改
mapper.updateUser(user);

// 删除
mapper.deleteById(1);

session.commit(); // 非自动提交需要

```

释放资源

session.close()

## 三、核心配置文件

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">

<configuration>

    <!-- 1. 环境配置：数据源、事务管理 -->
    <environments default="development">//数据库连接环境信息可配置多个，只要在这里修改id即可切换
        <environment id="development">
            <!-- 事务管理器：JDBC / MANAGED -->
            <transactionManager type="JDBC"/>
            <!-- 数据源：UNPOOLED / POOLED / JNDI -->
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/数据库名?useSSL=false&amp;serverTimezone=Asia/Shanghai"/>
                <property name="username" value="root"/>
                <property name="password" value="密码"/>
            </dataSource>
        </environment>
    </environments>

    <!-- 2. 别名配置：简化类名 -->
以后使用时不需要用全限定名，只要用对应的实体名即可，配置包不区分大小写，若发生同名冲突需要手动更改别名
    <typeAliases>
        <package name="com.xxx.pojo"/>配置整个包
    <typeAlias type="com.xxx.pojo.User" alias="user"/> 配置单个       </typeAliases>

    <!-- 3. 映射器：指定 Mapper XML 或 Mapper 接口 -->
    <mappers>
        <!-- 方式1：包扫描（推荐） -->
        <package name="com.xxx.mapper"/>

        <!-- 方式2：单个xml文件 -->
        <!-- <mapper resource="com/xxx/mapper/UserMapper.xml"/> -->
    </mappers>

</configuration>

```

MyBatis 对标签顺序严格要求：

 

1. properties

​

2. settings

​

3. typeAliases

​

4. typeHandlers

​

5. objectFactory

​

6. plugins

​

7. environments

​

8. databaseIdProvider

​

9. mappers

 

顺序错会直接报错。

 

## 四、增删查改(CRUD)

分为两种  xml映射文件方式与注释方式

1.xml映射文件方式

与前文相同，编写实体类，接口方法，配置映射，补全statement，编写sql语句，执行方法

#### 问题

操作过程中发现若数据库表属性名与实体中的属性名不同，是不会自动映射并封装的

解决方法1.在编写statement中数据库sql语句时，使用别名(className as classname)，但麻烦2.sql片段，不灵活3.resultmap

```
<!-- 定义 ResultMap -->
<resultMap id="自定义唯一标识" type="映射的实体类">
    <!-- 主键字段 -->
    <id column="数据库列名" property="实体类属性名"/>
    <!-- 普通字段 -->
    <result column="数据库列名" property="实体类属性名"/>
</resultMap>

<!-- 查询时使用 resultMap 引用 -->
<select id="方法名" resultMap="上面定义的id">
    SELECT * FROM 表名
</select>

```

**两种参数占位符的区别(面试题)**

> 1.  #{}  是预编译参数占位符(用？占位)，安全，防SQL注入，用于传值。
>
> ​
>
> 2.  ${}  是字符串拼接，不安全，用于动态表名、列名、排序关键字。
>
> ​
>
> 3. 能用 #{} 绝对不用 ${}。

**SQL 注入就是：用户把 SQL 代码当成参数输进去，骗过服务器执行了不该执行的 SQL。**

   **特殊符号处理(如<)：用转义字符或CDATA区**

2.注释方式

在接口方法上加注释(select，update，delete，insert)，后面括号中写sql语句

select("“)

注释简单快速但不适合复杂与动态sql

xml映射文件规范好维护