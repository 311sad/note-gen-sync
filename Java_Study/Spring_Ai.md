# 一、概念

Spring AI 是ai的JDBC，起到连接的作用

## 1.1相关概念

RAG：检索增强生成，通过将知识与相关数据向量化（embeddings）转换为一个多维小数数组称为向量，储存在特定的向量数据库中，大模型在调用时可以访问数据作参考。

大模型微调（Fine-tuning）：在已经训练好的模型基础上使用某个专业领域的数据集进一步训练，使模型能够更好地处理一个领域的事务。与RAG不同的是，它会改变模型的大脑，RAG只是作为参考。

大模型应用：大模型+传统编程

model I/O（多模态输入，格式化输出），Prompt，Tool、MCP、chain，Memory 

## 1.2 应用

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/701ed2bb-c847-4476-8901-d0f77e314b99.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a32423de-6b74-424c-ab9b-160753091193.png)

# 二、使用

## 问题：

### 1.创建SpringBoot项目不要太新，否则可能与Springai的版本不相容

我就是用了4.0.0以上的，ai用了2.0.0-M6，导致一大堆问题

### 2.使用流式输出时输出乱码,或未达到预期效果(使用原生浏览器输出)

**原因:**

- **UTF-8 多字节截断问题（最常见）** 
- **HTTP 响应头缺失正确的编码声明**

代码返回 Flux<String>，Spring WebFlux 默认使用 UTF-8，但浏览器可能未正确识别。

解决方法:

代码返回 Flux<String>，Spring WebFlux 默认使用 UTF-8，但浏览器可能未正确识别。

但是这种方法使用后,浏览器变为一次性返回了

#### 未达到流式输出效果原因:

Spring MVC（Servlet）不支持直接流式输出 Flux

需要 Spring WebFlux（响应式栈）才能实现真正的流式传输

解决方法:引入依赖,但如果替代了web依赖会导致报错,因为阿里云 DashScope SDK 需要 RestClient.Builder（同步 HTTP 客户端），而 WebFlux 不提供这个 Bean。

所以可以同时引入

```
<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webflux</artifactId>
		</dependency>
```

## 1.调用api（此处以阿里云为例）

#### 导入SpringAI与相关大模型厂商的依赖，配置参数，使用厂商规定的chatmodel对象与builder（）初始化ChatCline，随后使用chatCline对象进行调用

### 1.1创建Spring项目，引入依赖

依赖主要有，springai与其中的阿里云相关依赖，要考虑二者兼容问题

```
<spring-ai.version>1.0.0</spring-ai.version>
<spring-ai-alibaba.version>1.0.0.2</spring-ai-alibaba.version>
<dependency>
				<groupId>org.springframework.ai</groupId>
				<artifactId>spring-ai-bom</artifactId>
				<version>${spring-ai.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
			<dependency>
				<groupId>com.alibaba.cloud.ai</groupId>
				<artifactId>spring-ai-alibaba-bom</artifactId>
				<version>${spring-ai-alibaba.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
```

### 1.2 配置相关参数

以下是阿里云的格式，因为它使用了Spring AI Alibaba，可以不引入api地址，一般的api调用都需要引入

```
spring:
  application:
    name: SpringAI
  ai :
    dashscope:
      api-key: sk-b6548573a36d448aba82641ff0748308
      timeout: 30s
      chat:
        options:
          model: qwen-plus

server:
  port: 8080
```

### 1.3 调用api

先创造一个配置类以配置模型，

使用如下ChatClient的builder方法，再在控制器中使用构造方法的形式注入

`DashScopeChatModel` 对象就是从yaml配置文件中，的dashscope配置中的model属性中取值，注入到该对象中

```
@Configuration
public class ModelConfig {
    @Bean
    public ChatClient chatClient(DashScopeChatModel model) {
        return ChatClient.builder(model)
                .build();
    }
}
```

使用如下方法调用,call是阻塞式调用，消息会在处理完之后一起返回；stream是流式调用，消息会实时返回，实现打字机效果

```
@GetMapping("/chat")
public String chat(@RequestParam String prompt) {
    // 使用ModelConfig中的chatClient进行聊天
    String response = chatClient
            .prompt()
            .user(prompt)
            .call()
            .content();
    return response;
}
```

```
@GetMapping("/chat")
public Flux<String> chat(@RequestParam String prompt) {
    // 使用ModelConfig中的chatClient进行聊天
     return chatClient
            .prompt()
            .user(prompt)
            .stream()
            .content();
}
```

## 2. 配置会话日志

SpringAI  通过AOP原理封装好了ai会话的拦截、增强功能在Advisor对象中

分为三种，SimpleLoggerAdvisor（用以日志会话），MessageChatMemoryAdvisor（用以实现大模型记忆功能）、QuestionAnswerAdvisor（实现RAG功能）

SimpleLoggerAdvisor实现代码的核心在于利用 `ChatClient.Builder` 挂载 `SimpleLoggerAdvisor`，其底层通过 **AOP 的环绕通知**（Around Advice）在 `ChatModel.call` 执行前后分别抓取 `Prompt` 输入流与 `ChatResponse` 输出流，配合 **SLF4J** 完成了对黑盒调用的全链路透明化记录。

用法是在ChatCline创建时添加defaultAdvisors(new SimpleLoggerAdvisor())，还需要在yaml文件中开启日志DEBUG级别，<你想要实现日志的包>：DEBUG

```
@Configuration
public class AiConfig {

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        return builder
                // 核心：注入内置的日志切面增强器
                // 它会在请求发出前打印 Request，在响应返回后打印 Response
                .defaultAdvisors(new SimpleLoggerAdvisor())
                .build();
    }
}
```

```
logging:
  level:
    # 开启 Spring AI 核心包的 Debug 日志
    org.springframework.ai: DEBUG
    # 如果使用了上方的自定义切面，也需要开启你所在包的 Debug 级别
    com.yourproject.ai.aspect: DEBUG
```

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/72e3cbd9-1c9a-49b5-88a0-d61baf62c269.png)分为请求日志与响应日志,其中有模型信息,用户发送信息

### 3.前后端分离时的Cors配置

创建一个配置类,实现WebMvcConfigurer接口中的addCorsMapping方法

注意在配置该类时,要加上package声明,否则可能会导致

> 这会导致 Java 编译器或 Spring 的组件扫描机制在尝试按照预期的全限定类名加载该类时出现异常，从而引发启动失败。

```
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")   //对哪些请求做映射
                .allowedOrigins("*") //允许哪些域 
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowCredentials(flase);//允许cookie,位ture时,需要指定域
    }
}
```

## 4.

## 5.尝试制作ai对话功能

### 知识点:

`EventSource` 用来实现浏览器的流式输出

实现流式输出的方法还有**Fetch API + ReadableStream、WebSocket（太重，对内存要求高）**

**fetch：**使用标准的 `fetch` 请求，但不对整个响应进行 `json()` 解析，而是获取 `response.body` 这个 **读取流（ReadableStream）**，然后一段一段地读取。相较于eventSource只能通过get发送消息，该方法可以通过POST方法发送，不会受限于消息的长度

> `EventSource` 是浏览器内置的一个对象，专门用于实现 **SSE（Server-Sent Events，服务器发送事件）**。
>
> 简单来说，它是实现 **“服务器主动推消息给浏览器”** 的一种轻量级方式。在 AI 聊天场景中，它是实现“打字机效果”的核心技术。
>
> #### **接收数据 (**`onmessage`**),处理错误/结束 (**`onerror`**),关闭(close)**

### 前端:

scrollToBottom()的作用是将窗口滑动到底部,确保信息刚发送时能被看见

```vue
const scrollToBottom = async () => {
  await nextTick()  //保证该行为是在组件渲染完成后执行,而不是新消息未完全渲染出来时
  if (chatMessagesRef.value) {
    chatMessagesRef.value.scrollTop = chatMessagesRef.value.scrollHeight
  }
}
```

该函数用作在流式输出结束后改变输出框的状态(isTemp),与关闭eventSource的连接

当后端完成流式输出后,会关闭http连接,前端发现连接关闭后,会同一触发onerror事件.

```vue
eventSource.onerror = (error) => {
      console.error('SSE Error:', error)
      const targetMsg = messages.value.find(m => m.id === aiMsgId)
      if (targetMsg) {
        targetMsg.isTemp = false
      }
      isLoading.value = false
      eventSource.close()
    }
```

&nbsp;