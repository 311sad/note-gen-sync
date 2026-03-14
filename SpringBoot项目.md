# 一、尝试创建

## 1.项目创建

使用IDEA中内置的项目创建器，选择maven与JDK版本后创建

### 问题

##### 1.在创建时可能出现如下报错：[https://start.spring.io](https://start.spring.io)' 的初始化失败，请检查 URL、网络和代理设置

请不要慌张，这是网络问题。

#### 解决方案：

1.使用国内的哈里云镜像源：**[https://start.aliyun.com](https://start.aliyun.com)** 将创建器上的 **服务器URL**中的[https://start.spring.io](https://start.spring.io) 改成上述镜像源即可

2.直接在官网下载

3.科学上网

 

##### 2.创建完成后，直接运行项目启动文件 **[Demo1Application.java](http://Demo1Application.java)** 出现报错 **java: 错误: 不支持发行版本 5**

   这是一个环境配置错误，因为springboot 3.x.x强制使用更高的版本导致编译版本出现错误（使用了低版本）

#### 解决方案：

 

 