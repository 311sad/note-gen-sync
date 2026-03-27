# 仓库管理系统

使用了前后端分离vue+ springboot

## SpringBoot

### 1.创建项目

选择组件Spring Web,Lombok,MySQL Driver

创建成功后，在包中创建一个controller包，用以编写Controller，先简单创建一个controller，编写一个方法@GetMapping ，然后访问localhost：8080

然后创建一个Git，点击管理远程仓库，把对应的SSH编码输入后完成关联。

### 2.添加mybatis-plus

```
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.16</version>
</dependency>
```

可以在官网中查看，添加完成后点击maven的刷新。

mybatis-plus继承并增强了maybatis的功能，它通过注释的方式实现实体映射，就不需要配置映射文件了

### 3.新建数据库

新建一个wms数据库

#### 新建usaer表

```
create table user
(
    id       int auto_increment comment '主键'
        primary key,
    no       varchar(20)            null comment '账号',
    name     varchar(100)           not null comment '名字',
    password varchar(20)            not null comment '密码',
    age      int                    null,
    sex      int                    null comment '性别',
    phone    varchar(20)            null comment '电话',
    role_id  int                    null comment '0超级管理员 1管理员 2普通用户',
    isValid  varchar(4) default 'Y' null comment 'Y有效,其他无效'
)
    charset = utf8;

```

#### 配置aplication.properties

配置端口

```
spring.application.name=wms_SpringBoot

server.port: 8090



spring.datasource.url=jdbc:mysql://localhost:3306/wms?characterEncoding=utf-8
spring.datasource.username=root（账户）
spring.datasource.password=zjp123456（密码）
```

**!!!注意: 括号记得删除,否则会出现不知名错误**

**如果你暂时不想用数据库可以使用如下代码,**在启动类上临时排除数据源自动配置

@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})

@MapperScan("org.wms.wms_springboot.mapper")

public class WmsSpringBootApplication { ... }

#### 4.编写基础测试

创建构架mapper,entity,controller,service

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/160d0f0c-5152-4a3f-a7d8-38eea8e0e3f5.png)

#### 编写实体类

```
@TableName("user")
@Data
public class User {
    private int id;
    private String no;
    private String name;
    private String password;
    private int age;
    private int sex;
    private int roleId;
    private String phone;
    @TableField("isValid")
    private String isValid;
}
```

```
@TableName("user") 表示实体类的User与数据库表名user的映射,不写也行,User在查找时会自动变为小写的.

@TableField("isValid") 此注解用来解决实体类属性与数据库表名的命名方式不同问题(实体类中的驼峰实际上在数据库中对应的是_v,实体类属性名如果带有下划线，MyBatis-Plus 默认不会自动把下划线转成驼峰，也不会自动去掉下划线。
查询后，实体对象的属性值仍然保持你定义的名称)
```

### @Data 注解的作用（Lombok 提供）

- @Getter + @Setter：生成所有字段的 get/set 方法
- @ToString：生成 toString 方法
- @EqualsAndHashCode：生成 equals 和 hashCode 方法
- @RequiredArgsConstructor：生成带 final 字段的构造方法
- 使用 @Data 后，你**不需要手动写** getter/setter，代码会非常简洁。

#### mapper层

```
package org.wms.wms_springboot.mapper;

import com.baomidou.mybatisplus.core.mapper.BaseMapper;
import org.apache.ibatis.annotations.Mapper;
import org.wms.wms_springboot.entity.User;

import java.util.List;
@Mapper
public interface UserMapper extends BaseMapper<User> {
     public List<User> selectAll();
}

```

问题

> 类型形参 'org.wms.wms_springboot.mapper.UserMapper' 不在其界限内；应扩展 'com.baomidou.mybatisplus.core.mapper.BaseMapper'

该问题为定义UserMapper时未正确继承BaseMapper或继承时泛型参数写错了

> userService in org.wms.wms_springboot.controller.HelloController required a bean of type 'org.wms.wms_springboot.mapper.UserMapper' that could not be found.

Spring 容器在注入 HelloController 中的 userService 时，发现需要一个类型为org.wms.wms_springboot.mapper.UserMapper 的 Bean，但没有找到。

根本原因：MyBatis-Plus 的 Mapper 接口（UserMapper）没有被 Spring 扫描并注册为 Bean。

解决方法:在启动类上添加MapperScan(包名)注解

```
@SpringBootApplication
@MapperScan("org.wms.wms_springboot.mapper")//解决mapper的bean未被发现问题
public class WmsSpringBootApplication {

    public static void main(String[] args) {
        SpringApplication.run(WmsSpringBootApplication.class, args);
    }

}

```

> Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.  
> Reason: Failed to determine a suitable driver class

Spring Boot（包括 Spring Boot 4）启动时会自动尝试配置 DataSource（数据库连接池）。  
因为你的项目中引入了 mybatis-plus-spring-boot4-starter（它依赖 MyBatis + 数据源自动配置），但 application.yml（或 .properties）中没有正确配置 spring.datasource.url，Spring Boot 找不到数据库连接信息

解决方法:使用properties风格的编码就行

#### service层

先定义一个接口再进行实现

```
public interface UserService extends IService<User> {
    public List<User> selectAll();

} 

UserServiceImpl

package org.wms.wms_springboot.service.Impl;

import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import jakarta.annotation.Resource;
import org.springframework.stereotype.Service;
import org.wms.wms_springboot.entity.User;
import org.wms.wms_springboot.mapper.UserMapper;
import org.wms.wms_springboot.service.UserService;

import java.util.List;

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {
    @Resource
    private UserMapper userMapper;
    @Override
    public List<User> selectAll() {
        return userMapper.selectAll();
    }
}


```

推荐在 Mapper 和 Service 层用 @Resource，Controller 层用 @Autowired 或 @Resource 均可


| 特性              | `@Autowired`    | `@Resource`        |
| --------------- | --------------- | ------------------ |
| 来源              | Spring 提供       | JDK 提供（Spring 支持）  |
| 注入方式            | 默认按 **类型** 注入   | 默认按 **名称** 注入      |
| 失败时行为           | 必须找到，否则报错       | 按名称找不到时，再按类型查找     |
| 支持 `@Qualifier` | 支持              | 不支持（可通过 name 属性指定） |
| 推荐场景            | 按类型注入（接口只有一个实现） | 按 Bean 名称注入        |


#### controller层

编写接口路径,注入服务层对象,方便调用服务层业务

```
@RestController
public class HelloController {
    @GetMapping
    public String hello() {
        return "Hello World";
    }
    @Autowired
    private UserService userService;
     @GetMapping("/list")
    public List<User> list() {
         return userService.list();
     }
}
```

编写完成后进行测试,别忘了你改了端口.

 