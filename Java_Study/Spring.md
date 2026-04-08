# 一、Spring概述

Spring 是一个开源 Java 企业级一站式开发框架，主要用于简化 Java 应用（尤其是 Web 应用）的开发。学术与工程文献普遍认为，Spring 的核心价值在于通过IoC（控制反转）和 DI（依赖注入）实现松耦合设计，并结合 AOP（面向切面编程）增强模块化能力，从而提高系统的可维护性与扩展性。

Spring = IoC + DI + AOP + 模块化生态

&nbsp;

Spring 是一个帮助你“管理对象 + 解耦系统 + 提升开发效率”的框架

广义：spring系列产品/框架

狭义：spring framework框架

## 框架：

一系列约定，标准，工具和代码库的集合，是一个半成品代码，可以使用其中约定的工具或方式进行开发。

## 作用：

简化开发，提升开发效率

# 内容

组件：实现一定功能的对象

容器：管理组件(创建，销毁，保存，获取)

eg：servlet组件与容器(Tomcat)

IOC：控制反转，将资源的控制权(创建，管理，生命周期)交给spring容器。**IoC通过依赖注入实现，需要对象时spring自动注入。**

eg：现实中的婚介所，让他判断你需要什么

DI：依赖注入对象不自己创建依赖，而是由外部（Spring 容器）注入进来。目的：解耦、方便测试、便于管理

实现IoC需要先把对象注入到容器中

# 实验1：创建spring项目，注册对象

application文件是spring项目的主入口

其中调用了ApplicationContext对象run方法，返回一个容器对象ConfigurableApplicationContext。该容器对象继承了applicationContext对象接口，负责实现loc。

打印容器：

图1

&nbsp;