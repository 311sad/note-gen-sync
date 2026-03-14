# 一、尝试创建

## 1.项目创建

使用IDEA中内置的项目创建器，选择maven与JDK版本后创建，过程中要选择一些已封装的组件帮助我们开发，这里我按照教程选择了springWeb与Templete Engine的Thymeleaf前端框架

### 问题

##### 1.在创建时可能出现如下报错：[https://start.spring.io](https://start.spring.io)' 的初始化失败，请检查 URL、网络和代理设置

请不要慌张，这是网络问题。

#### 解决方案：

1.使用国内的哈里云镜像源：**[https://start.aliyun.com](https://start.aliyun.com)** 将创建器上的 **服务器URL**中的[https://start.spring.io](https://start.spring.io) 改成上述镜像源即可

2.直接在官网下载

3.科学上网

##### 2.创建完成后，直接运行项目启动文件 **[Demo1Application.java](http://Demo1Application.java)**（Demo1是项目名）出现报错 **java: 错误: 不支持发行版本 5**

   这是一个环境配置错误，因为springboot 3.x.x强制使用更高的版本导致编译版本出现错误（使用了低版本）

#### 解决方案：

首先打开设置→构建、执行、部署→编译器→Java编译器,找到项目字节码版本将其改为17，然后点击右下角的确定。接下来要检查项目结构，点开项目结构中的项目，检查SDK是否为JDK17（或更高），若为NO SDK则需你手动添加，再把语言水平选择为17，模块的语言级别同样。最后在IDEA最右侧点开Maven图标点击刷新。一般来说第一步就能解决了。

## 2.创建文件

项目结构如下

![image.png](https://raw.githubusercontent.com/311sad/1/main/94986408-4939-4e4b-a76f-cefa602df9e0.png?token=BBQZXCBLPHTWF2ZBKSAP4SLJWUODU)

在templates文件夹中创建一个html文件再在启动文件夹创建一个test文件

```
package com.example.demo;//每个在该文件夹下的文件前都要

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class test {
    @RequestMapping("/toin")
    public String toIndex(){
        return "index";}
}
```

编写完成后启动，在浏览器中访问http:/[/localhost:8080/toin](http://localhost:8080/toin) 即可看到你编写的静态页面