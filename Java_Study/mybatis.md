# Mybatis

## 一、概述

是持久层框架，用于简化jdbc开发，解决了jdbc硬编码(常数字符串，在项目配置文件中编写)，与操作繁琐问题。代替了大部分jdbc代码及参数设置和结果集封装。

## 二、使用

### 1.在maven配置文件中导入需要用到的功能依赖，如mybatis，junit，mysql驱动等。

### 2.核心配置文件mybatis-config.xml

配置数据库连接信息与加载sql映射文件（填写至resource中）

### 3.编写sql映射文件

一般起名为<表名>mapper.xml

namespace：命名空间，指的是对应mapper的全限定名(在项目中的位置路径)，起到绑定mapper接口和区分同名id（sql函数方法）的作用。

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

mapper代理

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

 

 