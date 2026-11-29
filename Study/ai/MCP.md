## **整体流程总结**


| **角色**         | **核心职责** | **关键步骤**                                                                                                                            |
| -------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **MCP Server** | 暴露业务能力   | ① 添加依赖 → ② 编写 `@Tool` 工具类 → ③ 注册 `ToolCallbackProvider` → ④ 配置 SSE 端点                                                               |
| **MCP Client** | 消费远程工具   | ① 配置 SSE 连接地址 → ② 注入 `ToolCallbackProvider`，其会自动访问sse地址并获取工具→ ③ Spring AI 自动识别并调用远程工具 → ④通过 `defaultToolCallbacks()` 绑定到 ChatClient |


MCP（Model Context Protocol，模型上下文协议）开发的核心在于构建一个标准化的双向通信通道，让大语言模型能够安全地访问外部数据和执行工具。开发过程主要涉及理解其C/S架构、配置资源（Resources）/提示词（Prompts）/工具（Tools）三大核心组件、选择合适的传输层，并处理好系统对接时的权限隔离与微服务框架整合。它基于 JSON-RPC 标准，规范了 AI 应用程序（MCP Client，如前端对话框或 AI 代理）与各类外部数据源或工具（MCP Server）之间的交互标准。

**MCP 如何实现标准化连接**

底层消息协议基于JSON-RPC协议，传输基于Studio/SSE/Streamable HTTP

# 使用Java开发MCP

## MCP Java SDK 架构

![MCP Stack Architecture](https://java2ai.com/assets/images/mcp-stack-eb3e28445f73760dfcddb24484f4ab1d.svg)

#### MCP Client：用于发现与链接MCP服务端，管理客户端操作，就像SpringAI的chatClient一样用来配置各种属性（提示词，调用模型，拦截器）后调用

#### MCP Server：用来调用服务，它是封装了底层业务系统能力的服务器，负责执行客户端发来的指令，并将内部数据打包成符合 MCP 标准格式返回。

#### MCP Session：

中间层管理通信模式并维护连接状态：

- *McpSession* - 核心会话管理接口
- *McpClientSession* - 客户端特定的会话实现
- *McpServerSession* - 服务器端特定的会话实现

#### Transport：底层处理实际的消息传输和序列化

# SpringAI MCP Server的使用

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>1.0.0-M7</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
    </dependency>
</dependencies>
```

使用Pom管理器，引入spring-ai-starter-mcp-server-webmvc依赖

注意此时使用的SpringBoot版本是4.x.x以下，因为4.x.x版本适配SpringAI2.0，默认使用的是Jackson 3 (`tools.jackson`)，3.几的使用的是**Jackson 2 (**`com.fasterxml.jackson`**)**

## 创建Tool，注册工具集

创建工具类，若使用的是McpTool注释则不需要再通过ToolCallbackProvice对象注册为模型可用的工具集

```java
package com.atguigu.mcpserver.tool;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

@Service
public class MathTool {
    @Tool(description = "计算两个数的和")
    public int add(int a, int b) {
        return a + b;
    }
    @Tool(description = "计算两个数的差")
    public int subtract(int a, int b) {
        return a - b;
    }
    @Tool(description = "计算两个数的积")
    public int multiply(int a, int b) {
        return a * b;
    }
    @Tool(description = "计算两个数的商")
    public double divide(int a, int b) {
        if (b == 0) {
            throw new IllegalArgumentException("除数不能为零");
        }
        return (double) a / b;
    }
}

```

```java
@Bean
    public ToolCallbackProvider livingCityTools(MathTool mathTool) {
        return MethodToolCallbackProvider.builder().toolObjects(mathTool).build();
    }
```

### 配置文件

```yaml
spring:
  application:
    name: mcp-server
  ai:
    mcp:
      server:
        enabled: true
        name: mcp-server
        version: 1.0.0
        sse-endpoint: /sse
        sse-message-endpoint: /mcp
        capabilities:
          tool: true
```

支持**Streamable HTTP**

**更改依赖和配置文件**

&nbsp;

```
<artifactId>spring-ai-starter-mcp-server-webflux</artifactId>
```

&nbsp;

```yaml
spring:
  application:
    name: mcp-server
  ai:
    mcp:
      server:
        enabled: true
        name: mcp-server
        version: 1.0.0
        # SSE 模式（已注释）
        # sse-endpoint: /sse
        # sse-message-endpoint: /mcp
        # Streamable HTTP 模式
        type: SYNC
       protocol: STREAMABLE
        capabilities:
          tool: true
server:
  port: 8081
```


| 完整配置项                                       | 所属配置层级          | 核心含义                         | 作用与使用场景                                                                                 | 默认值           |
| ------------------------------------------- | --------------- | ---------------------------- | --------------------------------------------------------------------------------------- | ------------- |
| `spring.application.name`                   | Spring Boot 根配置 | 当前 Spring Boot 应用的唯一标识名      | 1. 服务注册到 Nacos/Eureka 等注册中心的服务名；2. 日志、监控、链路追踪的应用区分标识；3. MCP 客户端握手时的应用身份标识               | `application` |
| `spring.ai.mcp.server.enabled`              | MCP 服务端总开关      | 是否自动启用 MCP Server 的自动装配与端点暴露 | 设为`true`时，容器启动自动创建 SSE MCP 服务、注册通信端点、加载所有`@Tool`工具；设为`false`则关闭 MCP 服务，智能体无法远程调用本服务的工具  | `true`        |
| `spring.ai.mcp.server.name`                 | MCP 服务端基础信息     | MCP 协议规范的服务端名称               | 客户端建立连接握手时，服务端向大模型 / Agent 声明的工具服务名称；多 MCP 服务聚合场景下，Agent 可通过该名称区分不同工具服务源                | 无             |
| `spring.ai.mcp.server.version`              | MCP 服务端基础信息     | MCP 协议规范的服务端版本号              | 握手阶段与客户端同步版本，做版本兼容校验；客户端与服务端版本差距过大时会拒绝连接，避免协议解析报错                                       | 无             |
| `spring.ai.mcp.server.sse-endpoint`         | MCP 通信端点配置      | SSE 长连接建立地址（服务→客户端下行推送通道）    | Agent / 客户端通过`GET`请求该路径建立持久 SSE 长连接，服务端通过此连接向客户端推送工具列表、执行结果、日志、异常信息                     | `/sse`        |
| `spring.ai.mcp.server.sse-message-endpoint` | MCP 通信端点配置      | 客户端上行请求接口（客户端→服务端指令发送通道）     | Agent / 客户端通过`POST`请求该路径发送握手、工具调用、工具列表查询、参数传递等指令，是客户端向服务端下发任务的核心入口                      | `/mcp`        |
| `spring.ai.mcp.server.capabilities.tool`    | MCP 能力集配置       | 是否对外暴露工具调用能力                 | 设为`true`时，服务端自动扫描项目中所有`@Tool`注解的函数，向 Agent 下发工具清单与调用规则；设为`false`则不暴露任何工具，Agent 无法执行技能调用 | `true`        |


## 测试方法

npx @modelcontextprotocol/inspector --sse [http://localhost:8080/sse](http://localhost:8080/sse)

使用如上命令**安装并运行 Inspector 代理**在浏览器中可视化地查看MCP是否启动成功

# MCP Client的使用

底层的连接组件会自动追加/mcp，所以不需要在路径中添加，否则会重复

### 使用配置的方式

```
spring.ai.mcp:
  client:
    enabled: true
    sse:
      connections:
        mcp-server:
          url: http://localhost:8081
```

这样ToolCallbackProvider toolCallbackProvider对象就会自动去连接mcp并获取工具,后续只需要在模型的ChatClient创建时带上**ToolCallbackProvider** toolCallbackProvider形参,然后使用.defaultToolCallbacks(callbacks)为模型挂载上工具即可.

由于有的模型不支持Function Calling,以下是验证方法

```
ToolCallback[] callbacks = toolCallbackProvider.getToolCallbacks();
System.out.println("已注册工具数量: " + callbacks.length);
for (ToolCallback cb : callbacks) {
    System.out.println("工具: " + cb.getToolDefinition().name());
}
```

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/1031e853-fe53-4371-9b50-275219770557.png)

以下是完整代码

```

    @Bean
    public ChatClient chatClient(DashScopeChatModel model, ChatMemory chatMemory, ToolCallbackProvider toolCallbackProvider) {

        // 加这行看工具数量
        ToolCallback[] callbacks = toolCallbackProvider.getToolCallbacks();
        System.out.println("已注册工具数量: " + callbacks.length);
        for (ToolCallback cb : callbacks) {
            System.out.println("工具: " + cb.getToolDefinition().name());
        }
        return ChatClient.builder(model)
                .defaultToolCallbacks(callbacks)
//                .defaultToolCallbacks(toolProvider.getToolCallbacks())
                // 配置默认的拦截器（Advisors），这些拦截器会在每次发起请求时自动执行
                .defaultAdvisors(
                        // 注册日志拦截器，方便在控制台调试输入输出
                        new SimpleLoggerAdvisor(),
                        // 注册记忆拦截器，将刚才注入的 chatMemory 绑定到客户端
                        // 这样大模型就能通过该 Advisor 自动感知到历史对话内容
                        MessageChatMemoryAdvisor.builder(chatMemory).build())
                // 结束构建过程，返回完整的 ChatClient 实例
                .build();
    }
```

&nbsp;