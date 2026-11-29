# 学生管理系统

## 一.概述：

该项目是由Spring Boot + MySQL 实现的信息管理系统，在IDEA中编写

主要作用是帮助我了解Spring Boot的使用。来源于bilibili的一位博主。

## 二.项目实现过程

### 1.项目创建

使用IDEA中的Spring Boot创建工具，创建时勾选Spring web、Spring Data JPA和MySQL Driver

创建成功后进入启动文件直接运行会出现如下错误：

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f3a50904-f63f-45f2-bf6f-a7439f43cd7d.png)这是因为数据库还未创建，只需要将依赖文件（pom）中的数据库依(spring-boot-starter-data-jpa)注释掉就行。

接下来访问[http://localhost:8080就会出现](http://localhost:8080就会出现![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/60e98d54-56a8-4b42-a2d6-22641fa64778.png)这是因为还没创建api,找不到相应访问路径。)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/60e98d54-56a8-4b42-a2d6-22641fa64778.png)[这是因为还没创建api,找不到相应访问路径。](http://localhost:8080就会出现![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/60e98d54-56a8-4b42-a2d6-22641fa64778.png)这是因为还没创建api,找不到相应访问路径。)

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

访问[http://localhost:8080/hello就会有hello字符串](http://localhost:8080/hello就会有hello字符串) 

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

#### 创建dao包用作数据库相关操作

在dao包下新建一个StudentRepository接口,用于继承JpaRepository接口中的方法,是一些操作数据库的泛型方法,它提供了一系列常用的 CRUD方法.

使用JpaRepository的步骤为:定义实体类(用@Entity标识)、创建Repositoty接口继承jpa、最后在控制层或服务层注入并使用。

```
package com.example.studentssystem.dao;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface StudentRepository extends JpaRepository {
    
}

```

#### 新建Student类作数据库映射

新建一个Student.java作为数据库映射的对象,需要在定义时附加上Getter与Setter方法(**可以通过alt+insert快捷键调出Generate界面创建**)

Student.java

```

package com.example.studentssystem.dao;

import jakarta.persistence.*;

import static jakarta.persistence.GenerationType.IDENTITY;

@Entity        //表识主体
@Table(name = "student") //标识映射对应表
public class Student {
    @Id   //作用是表示主键
    @GeneratedValue(strategy = IDENTITY)
    private long id;
    @Column(name = "name") //映射表中对应属性，有的时候类中名与表属性名不同
    private String name;
    @Column(name = "age")
    private int age;
    @Column(name = "email")
    private String email;

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public long getId() {
        return id;
    }

    public void setId(long id) {
        this.id = id;
    }
}

```

#### 连接mysql数据库

在resource文件夹中打开[application.properties](http://application.properties)项目工程文件

输入以下内容

```
spring.application.name=StudentsSystem
spring.datasource.url=jdbc:mysql://localhost:3306/test?characterEncoding=utf-8
spring.datasource.username=root（账户）
spring.datasource.password=zjp123456（密码）

```

以下是标准模板

```
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
# 注意把下面的 你的数据库名、你的账号、你的密码 换成真实的，而且=后面千万别加多余的空格
spring.datasource.url=jdbc:mysql://localhost:3306/你的数据库名?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
spring.datasource.username=root
spring.datasource.password=你的密码
```

可以自己先初始化一下数据库

## 注意!!!配置文件里的语句不能多加哪怕一个空格,还有要记得在pom文件中引入mysql-connector-j依赖包,否则会报错:

## ***无法加载驱动程序类:com.mysql.cj.jdbc.Driver***

### 3.服务层建立

新建一个sevice包与启动项目文件同层，按照面向接口的编译习惯先创建一个接口文件StudentSevice定义服务层需要的函数，再在StudentSeviceImpl中继承实现

```
StudentSevice
package com.example.studentssystem.sevice;

import com.example.studentssystem.dao.Student;

public interface StudentService {
    public Student getStudentById(long id);
}

StudentSeviceImpl
package com.example.studentssystem.sevice;

import com.example.studentssystem.dao.Student;
import com.example.studentssystem.dao.StudentRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class StudentSeviceImpl implements StudentService{
    @Autowired
    private StudentRepository studentRepository;//声明一个DAO层对象方便调用DAO层方法
    @Override
    public Student getStudentById(long id) {
        return studentRepository.findById(id).orElseThrow(RuntimeException::new);
        //服务层调用DAO层方法,若失败则抛出超时异常
    }
}

```

`@Autowired` 是 Spring 框架中的一个注解，用于实现依赖注入（Dependency Injection）。它的主要作用是让 Spring 容器自动将匹配的 Bean 注入到需要的地方，比如将 `StudentRepository` 注入到 `StudentService` 类中。

### 4.Controller层

Controller层作为与前端的接口提供api路径

建立Controller包，再建立StudentController.java

```
StudentController.java
package com.example.studentssystem.controller;

import com.example.studentssystem.dao.Student;
import com.example.studentssystem.sevice.StudentService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class StudentController {
    @Autowired
    private StudentService studentService;

    @GetMapping("/student/{id}")
    public Student getStudentById(@PathVariable long id){
        return  studentService.getStudentById(id);
    }
}

```

现在配置好了基本的 查找信息与方法,尝试着运行并访问[http://localhost:8080/student/1](http://localhost:8080/student/1)

### 问题:

java.sql.SQLSyntaxErrorException: Unknown column 's1_0.emial' in 'field list'  数据库看不懂emial,原因是**拼写错误**

***无法加载驱动程序类:com.mysql.cj.jdbc.Driver  原因:配置文件中.拼成,了***

## 三、项目提升与改进

### 1.专门用于返回前端数据的对象

### 为什么需要这样一个对象？

  **在实际开发中，后端如果返回直接的Student对象，会有数据泄露的安全隐患，就算是加密的数据也不能直接返回前端（如密码），也会有一些不必要的传输，这样一个对象可以起到过滤的作用，只返回前端需要的数据。**

```
**怎么设计？**
```

**只需要新建一个对象类（该项目中为DTO），在服务层获取student对象时转化成DTO对象再返回给前端就行。**

若要在前端返回额外的数据，只要在DTO中增设一个变量，再编写其G和S的代码即可。

可使用@JsonPropertyOrder({"id", "name", "email", "age"})注释让其按指定顺序输出

**一般使用与服务层，转换对象**

### 2.Response类

该类用于返回请求情况信息，让其将返回的DTO类再包装，多返回请求成功与失败的信息

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/d9822714-3b17-4c61-bf34-2edd8920a22b.png)Response.java

```
package com.example.studentssystem;

public class Response <T>{
    private T data;
    private boolean success;
    private String errorMeg;
    public static <T> Response<T> newSuccess(T data){
        Response<T> response = new Response<T>();
        response.setSuccess(true);
        response.setData(data);
        return response;
    }
    public static Response<Void> newFail(String errorMeg){
        Response<Void> response = new Response<Void>();
        response.setSuccess(false);
        response.setErrorMeg(errorMeg);
        return response;
    }
    public T getData() {
        return data;
    }

    public void setData(T data) {
        this.data = data;
    }

    public boolean isSuccess() {
        return success;
    }

    public void setSuccess(boolean success) {
        this.success = success;
    }

    public String getErrorMeg() {
        return errorMeg;
    }

    public void setErrorMeg(String errorMeg) {
        this.errorMeg = errorMeg;
    }
}

```

**一般用于控制层包装，需要和异常检查配合使用**

```
@GetMapping("/student/{id}")
    public Response<StudentDTO> getStudentById(@PathVariable long id){

        return  Response.newSuccess(studentService.getStudentById(id));
    }
```

### 3.其他方法的编写

由于浏览器无法主动发送post等请求所以使用Postman软件

Controller层

```
@PostMapping("/student")
    public Response<Long> addnewStudent(@RequestBody Student student){
        //前端发送信息给后端，不需要发送过滤后的，后端只要返回成功与否或者Id即可
        return Response.newSuccess(studentService.addnewStudent(student));
    }
```

Sevice层

应该再多加一些异常判断，比如name不能为空

```
public Long addnewStudent(Student student){
        List<Student> studentList= studentRepository.findByEmail(student.getEmail());
        if(!studentList.isEmpty()){
            throw new IllegalStateException("email already exist");
        }
        return studentRepository.save(student).getId();
    }
```

在dao层的StudentRepository中要声明

```
List<Student> findByEmail(String email);
    // 根据Jpa的特性只要在这里写一个findBy方法它就会自动生成相关的SQL语句，不用自己手写
```

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/fca51362-3f5f-4e99-90da-9d158c31a879.png)访问成功。

删除：

```
@DeleteMapping("/student/{id}")
    public void deleteStudentById(@PathVariable long id){
        studentService.deleteStudentById(id);
    }
```

更新

C

```
@PathVariable是在给的资源路径上找值
@RequestParam 是 SpringMVC/SpringBoot 中用于绑定 HTTP 请求参数到控制器方法参数的注解，required = false 表示该请求参数非必填—— 客户端调用接口时可以不传这个参数，程序不会抛出「参数缺失」的异常
```

```
@PutMapping("/student/{id}")
    public Response<StudentDTO> updateStudentById(@PathVariable long id ,@RequestParam(required = false) String name,
                                                  @RequestParam(required = false) String email){
        return Response.newSuccess(studentService.updateStudentById(id,name,email));
    }

```

S

```
@Transactional的作用是表识该方法为事务，中间一步失败会触发回滚
```

```
@Override
    @Transactional
    public StudentDTO updateStudentById(long id, String name, String email) {
        Student studentInDB=studentRepository.findById(id).orElseThrow(()->new IllegalArgumentException("Student not found"));
        if(StringUtils.hasLength(name)&&!studentInDB.getName().equals(name)){
            studentInDB.setName(name);
        }
        if(StringUtils.hasLength(email)&&!studentInDB.getEmail().equals(email)){
            studentInDB.setEmail(email);
        }

        return studentRepository.save(studentInDB).convertStudent();
    }
```

### 问题：

1.在使用postman进行put请求的发送时，为什么一定要使用form-data，raw的json数据就无法达成更新的效果？


| 维度               | Form Data（表单数据）                                                                 | Raw（原始数据）                                                            |
| ---------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **数据格式**         | 键值对（key=value），按特定规则编码（如 multipart/form-data、application/x-www-form-urlencoded） | 纯文本字符串，可自定义格式（JSON/XML/Plain Text 等）                                 |
| **编码方式**         | 数据被分割成 “段”，带分隔符，支持文件上传                                                          | 无特殊编码，直接传输原始文本                                                       |
| **Content-Type** | 常见：1. application/x-www-form-urlencoded（普通表单）2. multipart/form-data（含文件）      | 随内容变化：1. application/json（JSON）2. text/xml（XML）3. text/plain（纯文本） |
| **适用场景**         | 1. 前端表单提交（如登录、注册）2. 上传文件 / 图片3. 简单键值对参数传递                                     | 1. 传递复杂结构数据（如嵌套 JSON）2. 对接 RESTful API3. 传输 XML / 自定义文本            |
| **后端接收方式**       | SpringBoot 中用`@RequestParam`/`@RequestPart`接收                                   | SpringBoot 中用`@RequestBody`接收                                        |


form-data的普通表单：username=张三&age=25&address.province=广东省&[address.city](http://address.city)=深圳市

含文件/复杂表单：

```
// Form Data（multipart/form-data）的请求体内容
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="username"

张三
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="age"

25
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="avatar.png"
Content-Type: image/png

// 这里是文件的二进制内容（看不到明文）
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

与raw的json完全不一样

前端的方式

```
// 前端Axios调用Form Data接口
// 1. 创建FormData对象（核心）
const formData = new FormData();
// 2. 添加键值对（仅支持扁平结构，嵌套需拆分为多级键）
formData.append("username", "张三");
formData.append("age", 25);
formData.append("address.province", "广东省"); // 模拟嵌套（后端需特殊处理）
// 3. 可选：添加文件
// formData.append("file", document.getElementById("fileInput").files[0]);

// 发送请求
axios({
  url: "/api/login",
  method: "POST",
  data: formData, // 直接传FormData对象
  // 无需手动设Content-Type（Axios会自动加multipart/form-data和boundary）
  headers: {
    "Content-Type": "multipart/form-data" // 可省略，自动生成
  }
}).then(res => {
  console.log(res.data);
});
```

Raw

```
// 前端Axios调用Raw(JSON)接口
axios({
  url: "/api/saveUser",
  method: "POST",
  // 直接传JSON对象（Axios会自动转为JSON字符串）
  data: {
    username: "张三",
    age: 25,
    address: {
      province: "广东省",
      city: "深圳市"
    }
  },
  // Content-Type自动设为application/json（可省略）
  headers: {
    "Content-Type": "application/json"
  }
}).then(res => {
  console.log(res.data);
});
```

## 四、项目打包

方式1：在命令行中输入 mvn clean install

这种方式需要配置Maven仓库的bin目录为环境变量，你的系统才能找到对应的Maven命令可执行文件

方式2：

打开右上角的Maven仓库，点击生命周期，双击clean后再双击install

看到Build success就表示打包成功 

可以在生成jar包的target文件夹中使用java -jar <name>运行