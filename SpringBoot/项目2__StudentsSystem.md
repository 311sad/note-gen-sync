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