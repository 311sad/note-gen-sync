# springboot简介

Spring Boot是一个构建在Spring框架顶部的项目。它提供了一种简便，快捷的方式来设置，配置和运行基于Web的简单应用程序。它用于创建独立的基于Spring的应用程序，因为它需要最少的Spring配置，因此可以运行。

## Spring Boot的优点

它创建**独立 Spring应用程序**，这些应用程序可以使用Java -jar 启动。
借助不同的嵌入式 HTTP服务器(例如 Tomcat，Jetty 等)，它可以轻松测试Web应用程序。我们不需要部署WAR文件。
它提供了有用的' starter 'POM，以简化我们的Maven配置。
它提供了production-ready功能，例如metrics, health checks和externalized configuration.。
**不需要 XML 配置。**
它提供了一个用于开发和测试Spring Boot应用程序的 CLI 工具。
它提供了许多插件。
它还最大限度地减少了编写多个样板代码(必须在几乎没有任何改动的情况下将其包含在许多地方)，XML配置和注释的情况。
它提高生产力并减少开发时间。

简单来说，springboot框架提供了一个现成的应用程序编写框架，可以避免程序员进行重复的代码编写与环境配置，同时它具有完善的体系，多样的插件与测试工具。	此外，Spring Boot 还内置了内嵌的Tomcat、Jetty等Web服务器，使得开发者可以更加专注于业务逻辑的实现。

## Spring Boot的限制

Spring Boot可以使用应用程序中不会使用的**依赖项**。这些依赖性增加了应用程序的大小。

**依赖项**指的是在项目构建过程中所引入的第三方库或框架。

Spring Boot 作为后端开发框架时，功能强大且使用便捷，主要利用了以下方面：

- 简化的配置和依赖管理。
- 内嵌的 Web 服务器（如 Tomcat）。
- 自动化的配置和启动流程。
- 丰富的插件和 starter 依赖项。
- 对 RESTful API、数据库、安全、日志、测试等后端开发常用功能的支持

&nbsp;