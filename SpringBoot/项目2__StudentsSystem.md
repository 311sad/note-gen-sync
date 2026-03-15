# 学生管理系统

## 一.概述：

该项目是由Spring Boot + MySQL 实现的信息管理系统，在IDEA中编写

主要作用是帮助我了解Spring Boot的使用。来源于bilibili的一位博主。

## 二.项目实现过程

### 1.项目创建

使用IDEA中的Spring Boot创建工具，创建时勾选Spring web、Spring Data JPA和MySQL Driver

创建成功后进入启动文件直接运行会出现如下错误：

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f3a50904-f63f-45f2-bf6f-a7439f43cd7d.png)这是因为数据库还未创建，只需要将依赖文件（pom）中的数据库依(spring-boot-starter-data-jpa)注释掉就行。

接下来访问http://localhost:8080就会出现![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/60e98d54-56a8-4b42-a2d6-22641fa64778.png)这是因为还没创建api,找不到相应访问路径。

[接下来编写一个测试案例TestController.java](http://接下来编写一个测试案例TestController.java)

 

```
package com.example.studentssystem;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController//声明为rest风格的api控制器
public class TestController {
    @GetMapping("/hello")
    public String hello(){
        return "hello";
    }
}
```

访问http://localhost:8080/hello就会有hello字符串 

#### 注意:普通数据类型不会转化为json数组对象(如:List列表就会),这是RestController中的Rest的作用

### 2.数据库建立

打开mysql命令行创建数据库与学生表

建库语句

```
CREATE DATABASE test
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;
建表语句
CREATE TABLE student (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL,
  age INT
);
```

记得把之前注释掉的jpa依赖注释回来。

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 