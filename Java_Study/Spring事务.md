# 1.连接数据库

在工程文件中配置，spring.datasource.*

以前使用JDBCTemplate实现CRUD,DataSource获取数据库信息

# 2.创建数据库表对应的实体对象

实体类属性与列相对应,使用@Data修饰(自动实现setter,getter,tostring方法)

# 3.编写DAO层

每一个实体类对应一个dao层,用于实现数据库交互.编写相应的SQL逻辑,如使用id查询并返回结果

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/e2896f1b-d0b6-4ab6-bbef-f5d939d5e57d.png)