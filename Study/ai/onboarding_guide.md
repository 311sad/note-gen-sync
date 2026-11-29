# Chromatic Chat - 项目架构与业务逻辑指南 (Onboarding Guide)

欢迎加入 **Chromatic Chat (Spring AI 多会话系统)**！
本项目是一个基于 **Vue 3 (Composition API) + Vite 5 + Spring Boot 3 + Spring AI alibaba** 的前后端分离、流式（SSE）打字机响应、多标签对话记忆隔离的完整 AI 对话系统。

为了帮助您快速接管项目，本文档将以**精确到具体代码文件及函数调用级**的精度，为您全面剖析本项目的架构设计与核心逻辑。

---

## 1. 系统总体逻辑架构

本项目采用经典的**分层解耦架构**，将“前端视图层”、“全局状态同步层”、“网络代理层”、“后端控制层”、“后端业务存储层”以及“大模型记忆引擎”完全剥离。

```mermaid
graph TB
  classDef client fill:#3b82f6,stroke:#6a9bcc,stroke-width:2px,color:#fff;
  classDef server fill:#f97316,stroke:#d97757,stroke-width:2px,color:#fff;
  classDef storage fill:#22c55e,stroke:#788c5d,stroke-width:2px,color:#fff;

  subgraph ClientSide ["Client-Side (前端视图与状态)"]
    A["组件层 (ChatView.vue / ChatHistory.vue)"]:::client
    B["全局状态层 (chatStore.js)"]:::client
  end

  subgraph NetworkGateway ["网络中转网关"]
    C["Vite 动态代理 (vite.config.js)"]
  end

  subgraph ServerSide ["Server-Side (后端控制器与服务)"]
    D["REST & SSE 控制器 (SessionController / ChatController)"]:::server
    E["会话内存数据库 (ChatSessionService)"]:::server
  end

  subgraph AIMemory ["Spring AI 大模型与记忆上下文"]
    F["Spring AI ChatClient / Advisors"]:::storage
    G["MessageWindowChatMemory (滑动记忆窗口)"]:::storage
  end

  A <-->|依赖 / 触发| B
  B <-->|fetch / EventSource| C
  C <-->|路由转发 (8080)| D
  D <-->|CRUD 读写| E
  D <-->|Prompt构建 / 流式交互| F
  F <-->|隔离加载 (conversationId)| G
```

---

## 2. 核心业务流：发送消息与流式响应的“一生”

这是系统最核心的业务逻辑链条。下图详尽展示了当用户输入问题并回车时，数据流如何在前端组件、状态库、控制器、内存服务以及大模型之间进行流转，并**精确标注了每一个阶段调用的类和函数**。

```mermaid
sequenceDiagram
  autonumber
  actor User as 用户
  participant View as ChatView.vue
  participant Store as chatStore.js
  participant ChatCtrl as ChatController.java
  participant SessionSvc as ChatSessionService.java
  participant Client as Spring AI ChatClient

  User->>View: 1. 输入问题并回车/点击发送
  
  Note over View, Store: 【前端乐观更新与标题重命名】
  View->>Store: 2. 调用 updateTitleIfNew(prompt) 重命名会话
  View->>Store: 3. 调用 addMessage(userMsg) 插入用户气泡
  View->>Store: 4. 调用 addMessage(tempAiMsg) 插入打字机占位符

  Note over View, ChatCtrl: 【网络边界与 SSE 握手】
  View->>ChatCtrl: 5. 建立 EventSource 连接 (/ai/chat?prompt=xxx&chatId=yyy)
  
  Note over ChatCtrl, SessionSvc: 【后端预处理与用户消息落盘】
  ChatCtrl->>SessionSvc: 6. 调用 addMessageToSession(chatId, "user", prompt)

  Note over ChatCtrl, Client: 【记忆加载与大模型流式调用】
  ChatCtrl->>Client: 7. 调用 chatClient.prompt().advisors(...).stream().content()
  Note over Client: Advisors 会根据 chatId <br/>从 Memory 加载最近10条对话
  Client-->>ChatCtrl: 8. 返回响应式流 Flux<String>
  
  Note over ChatCtrl, Store: 【SSE 异步流式回调 & 视图滚动】
  loop 流式打字机传输 (doOnNext)
    ChatCtrl-->>View: 9. 推送单字 Token (SSE Chunk)
    View->>Store: 10. 动态更新 activeSession.messages[aiMsg].content
    View->>View: 11. 触发 scrollToBottom() 强制滚动置底
  end
  
  Note over ChatCtrl, SessionSvc: 【流结束回调 & AI 消息完整落盘】
  Client-->>ChatCtrl: 12. 流完全结束 (doOnComplete)
  ChatCtrl->>SessionSvc: 13. 调用 addMessageToSession(chatId, "ai", fullResponse)
```

### 🔍 精细化方法调用追踪

#### 1. 前端触发与乐观渲染
*   **入口函数**：[ChatView.vue](file:///c:/Users/13085/Desktop/project/agentDemo/SpringAI/springai-frontend/src/designs/ChromaticLanguage/ChatView.vue#L22) ➡️ `sendMessage()`。
*   **状态处理**：
    *   调用 `chatStore.updateTitleIfNew(prompt)`：若当前对话标题为 "New Session"，自动截取前 10 个字改名。
    *   调用 `chatStore.addMessage({ role: 'user', ... })`：乐观地把用户刚输入的话画在屏幕上。
    *   调用 `chatStore.addMessage({ role: 'ai', isTemp: true, ... })`：渲染打字机正在加载的呼吸灯动画。
*   **建立网络连接**：实例化 `new EventSource('/ai/chat?prompt=...&chatId=...')` 发起流式请求。

#### 2. 后端控制器拦截与第一阶段持久化
*   **入口路由**：[ChatController.java](file:///c:/Users/13085/Desktop/project/agentDemo/SpringAI/src/main/java/com/atguigu/springai/controller/ChatController.java#L46) ➡️ `@GetMapping(value = "/chat", produces = "text/event-stream")` 映射。
*   **会话 ID 隔离决策**：
    *   `String finalSessionId = (chatId != null) ? chatId : request.getSession().getId()`。优先取前端传递的 UUID，无则兜底使用 Tomcat Session ID。
*   **持久化用户消息**：
    *   调用 `sessionService.addMessageToSession(finalSessionId, "user", prompt)`：将用户发言立刻录入后端的内存数据库中，以防刷新网页丢失。

#### 3. 大模型调用与响应式生命周期钩子
*   **大模型请求**：
    *   通过 `.advisors(a -> a.param(ChatMemory.CONVERSATION_ID, finalSessionId))` 告诉 Spring AI 当前会话 ID。后端装配好的 `MessageWindowChatMemory` 会根据这个 ID 自动提取该通道内**最近 10 条**对话记录送给模型。
*   **流式监听与第二阶段持久化**：
    *   使用 `StringBuilder aiResponseBuilder`。
    *   调用 `.doOnNext(aiResponseBuilder::append)`：AI 每吐出一个词，后端在将其推送给前端的同时，也悄悄在内存中把它们拼接起来。
    *   调用 `.doOnComplete(() -> sessionService.addMessageToSession(..., "ai", aiResponseBuilder.toString()))`：当大模型说完了（流完全关闭），触发 Reactor 回调，将拼接好的完整 AI 回复**一次性落盘保存**到服务层。

---

## 3. 全局 API 接口规范 (API Spec)

系统通过 **Vite Proxy** 巧妙地将所有以 `/ai` 和 `/api` 开头的请求转发到后端的 `http://localhost:8080` 服务：

| 接口 URL | 请求方法 | 协议类型 | 参数 | 接口作用描述 | 返回 Payload 示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/api/sessions` | `GET` | HTTP (JSON) | 无 | 获取当前所有已创建的会话列表。用于前端页面加载时恢复侧边栏。 | `[{"id": "chat-xxx", "title": "聊聊Java", "date": "5/17", "messages": []}]` |
| `/api/sessions` | `POST` | HTTP (JSON) | 无 | 创建一个新的空白会话。对应左侧加号按钮。 | `{"id": "chat-yyy", "title": "New Session", "date": "5/17", "messages": []}` |
| `/api/sessions/{id}` | `GET` | HTTP (JSON) | 路径参数 `{id}` | 获取某个特定会话的全部历史聊天消息。用于切换会话时渲染。 | `{"id": "chat-xxx", "messages": [{"id":"1","role":"user","content":"你好"}]}` |
| `/ai/chat` | `GET` | SSE 流 | `prompt` (String), `chatId` (String) | 大模型流式聊天接口。客户端建立长连接后，后端打字机推送数据。 | `text/event-stream` 数据流（块数据如 `data: 欢` ➡️ `data: 迎`） |

---

## 4. 关键组件与源码目录映射 (File Mapping)

| 文件基础名 | 物理路径 (以项目根目录为起点) | 架构分层 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `ChatView.vue` | `springai-frontend/src/designs/ChromaticLanguage/ChatView.vue` | 前端视图层 | 渲染气泡列表、发送按钮、管理 `EventSource` 的流式数据接收和自动滚动。 |
| `ChatHistory.vue` | `springai-frontend/src/components/ChatHistory.vue` | 前端组件层 | 左侧可收缩的会话历史记录栏，管理新建按钮的高亮和侧边栏折叠。 |
| `chatStore.js` | `springai-frontend/src/store/chatStore.js` | 前端状态层 | 全局数据唯一源。通过 `fetch` 与后端通信，保持前后台会话同步。 |
| `ChatController.java` | `src/main/java/com/atguigu/springai/controller/ChatController.java` | 后端流控制层 | 暴露 `/ai/chat` SSE 端点。拦截响应式流并将消息存入 SessionService。 |
| `SessionController.java` | `src/main/java/com/atguigu/springai/controller/SessionController.java` | 后端 REST 层 | 暴露 `/api/sessions` 端点。提供增删改查会话元数据的 HTTP 服务。 |
| `ChatSessionService.java`| `src/main/java/com/atguigu/springai/service/ChatSessionService.java` | 后端服务层 | 核心内存数据库。使用 `ConcurrentHashMap` 维护全部会话和消息记录。 |
| `ModelConfig.java` | `src/main/java/com/atguigu/springai/config/ModelConfig.java` | 后端配置层 | 实例化 Spring AI 大模型，配置滑动记忆窗口为 10 条消息限制。 |
