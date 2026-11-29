[SpringAI入门指南 - 苏三说技术 - 博客园](https://www.cnblogs.com/12lisu/p/19914585)

## 该项目使用SpringAi 1.1.6版本

# 一、概念

Spring AI 是ai的JDBC，起到连接的作用

## 1.1相关概念

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/6d59ca25-f20b-452d-8c79-ca97d295cda4.png)

RAG：检索增强生成，通过将知识与相关数据向量化（embeddings）转换为一个多维小数数组称为向量，储存在特定的向量数据库中，大模型在调用时可以访问数据作参考。

大模型微调（Fine-tuning）：在已经训练好的模型基础上使用某个专业领域的数据集进一步训练，使模型能够更好地处理一个领域的事务。与RAG不同的是，它会改变模型的大脑，RAG只是作为参考。

大模型应用：大模型+传统编程

model I/O（多模态输入，格式化输出），Prompt，Tool、MCP、chain，Memory 

## 1.2 应用

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/701ed2bb-c847-4476-8901-d0f77e314b99.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a32423de-6b74-424c-ab9b-160753091193.png)

# 二、使用

## 配置pom.xml

引入仓库与依赖

**阿里云的dashscope依赖包需要fluxweb依赖包,这两个需同时导入,同时还需注意dashscope要是最新的1.1.0.0版本,否则会与1.1.6的spring由api不兼容问题,主要是assistantMessage签名不同**

```
<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>3.5.14</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>com.atguigu</groupId>
	<artifactId>backend</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>backend</name>
	<description>backend</description>
	<url/>
	<licenses>
		<license/>
	</licenses>
	<developers>
		<developer/>
	</developers>
	<scm>
		<connection/>
		<developerConnection/>
		<tag/>
		<url/>
	</scm>
	<properties>
		<java.version>17</java.version>
		<spring-ai.version>1.1.6</spring-ai.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<dependency>
			<groupId>com.alibaba.cloud.ai</groupId>
			<artifactId>spring-ai-alibaba-starter-dashscope</artifactId>
			<version>1.1.0.0</version>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webflux</artifactId>
		</dependency>
		<dependency>
			<groupId>com.mysql</groupId>
			<artifactId>mysql-connector-j</artifactId>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>
	<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.ai</groupId>
				<artifactId>spring-ai-bom</artifactId>
				<version>${spring-ai.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>
```

## 问题：

### 1.创建SpringBoot项目不要太新，否则可能与Springai的版本不相容

我就是用了4.0.0以上的，ai用了2.0.0-M6，导致一大堆问题,,1.1.6适配3.4/5.x

### 2.使用流式输出时输出乱码,或未达到预期效果(使用原生浏览器输出)

使用vue等前端组件就不会有这些问题

**原因:**

- **UTF-8 多字节截断问题（最常见）** 
- **HTTP 响应头缺失正确的编码声明**

代码返回 Flux&nbsp;，Spring WebFlux 默认使用 UTF-8，但浏览器可能未正确识别。

解决方法:

代码返回 Flux&nbsp;，Spring WebFlux 默认使用 UTF-8，但浏览器可能未正确识别。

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
<spring-ai.version>1.11.6</spring-ai.version>
<spring-ai-alibaba.version>1.1.6</spring-ai-alibaba.version>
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

## 4.会话记忆与历史

本质上是实现chatMessage接口,创建了一个数组存每一次的聊天信息,然后在每次发送给大模型时再填上这些信息,大模型回答完后再将回答加入数组

三步：定义会话存储方式（message数组、持久化数据库、实现chatMemory接口）、配置会话记忆拦截器（前文的defaultAdvisors（MessageChatMemoryAdvisor.builder(chatMemory).build()））、添加会话id `.advisors(a -> a.param(ChatMemory.CONVERSATION_ID, "123"))`（在调用时使用advisors添加，表示将会话id加入AdvisorContext，所有Advisor都能访问，类似SocketContent）MessageWindowChatMemory

创建存储器，后续再通过，塞进客户端

```java
.defaultAdvisors(
                        new SimpleLoggerAdvisor(),
                        // 将记忆功能作为拦截器（Advisor）加入到客户端中
                        // 参数分别为：记忆存储器，默认的 Conversation ID，保留的历史消息条数
                        MessageChatMemoryAdvisor.builder(chatMemory).build())
```

将存储器包装为拦截器

```java
@Bean
    public MessageWindowChatMemory chatMemory() { 
        return MessageWindowChatMemory.builder().build();
    }
```

### 会话历史功能

查询所有会话ID   以及  查询某个会话ID下的所有聊天历史

通过chatMemory对象获取会话历史信息,其中message类(继承了Connent类)中有getMessageType方法,MessageType是一个枚举类型(==user,system==,assistant,tool),

会话ID的生成可以是前端传给后端,也可以从后端生成传给前端

一般需要我们自己实现一个**保存会话ID的对象**,可以是map数组也可以是其他的数据库之类的方法

```
public interface ChatMemory {

	/**
	 * The key to retrieve the chat memory conversation id from the context.
	 */
	String CONVERSATION_ID = "chat_memory_conversation_id";

	/**
	 * Save the specified message in the chat memory for the specified conversation.
	 */
	default void add(String conversationId, Message message) {
		Assert.hasText(conversationId, "conversationId cannot be null or empty");
		Assert.notNull(message, "message cannot be null");
		this.add(conversationId, List.of(message));
	}

	/**
	 * Save the specified messages in the chat memory for the specified conversation.
	 */
	void add(String conversationId, List<Message> messages);

	/**
	 * Get the messages in the chat memory for the specified conversation.
	 */
	List<Message> get(String conversationId);

	/**
	 * Clear the chat memory for the specified conversation.
	 */
	void clear(String conversationId);

}
public interface Content {
    String getText();

    Map<String, Object> getMetadata();
}
```

可以创建一个**VO类**专门用来接收记录要返回的message(role,connent属性,构造方法中可以添加对需要的枚举的判断转换[参数为Message])

使用get方法返回的是List&nbsp;类型,可以使用messages.stream.map(MessageVO()::new[等价于m →MessageVO(m)]).toList(),来转换为MessageVO对象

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

---

fetch+Stream：  
支持GET与POST方法

```
const response = await fetch(`/ai/chat?prompt=${encodeURIComponent(prompt)}`, {
      method: 'GET', 
      headers: {
        'Accept': 'text/event-stream'
      }
    })
// 【核心】获取读取流的读取器 (Reader)
    const reader = response.body.getReader()
    const decoder = new TextDecoder()
    let done = false

// 循环读取流中的每一块数据
    while (!done) {
      const { value, done: readerDone } = await reader.read()
      done = readerDone
      
      if (value) {
        // 将字节流解码为字符串
        const chunk = decoder.decode(value, { stream: true })
        
        // 【注意】后端由于是 SSE 格式，chunk 可能是 "data: Hello\n\ndata: World\n\n"
        const lines = chunk.split('\n')
        lines.forEach(line => {
          if (line.startsWith('data:')) {
            const content = line.replace('data:', '').trim()
            
            // 更新 UI
            const targetMsg = messages.value.find(m => m.id === aiMsgId)
            if (targetMsg) {
              targetMsg.content += content
              scrollToBottom()
            }
          }
        })
      }
    }
```

### 后端：

#### 1.

```java
private final ConcurrentHashMap<String, ChatSession> sessionStore = new ConcurrentHashMap<>();
```

是线程安全的hash表内存，用来存储会话

#### 2.

```java
StringBuilder aiResponseBuilder = new StringBuilder();
```

该对象用以在流式回答中接收信息，具体用法是通过流式回答的钩子实现（AOP）

```java
return chatClient
                // 开启对话提示（Prompt）构建模式
                .prompt()
                // 设置用户当前输入的内容
                .user(prompt)
                // 配置针对本次调用的动态参数，使用 Advisor 修改请求上下文
                .advisors(a -> a.param(
                        // 指定要修改的参数是“会话 ID”
                        ChatMemory.CONVERSATION_ID, 
                        // 将 finalSessionId 作为该对话的唯一标识
                        finalSessionId))
                // 要求模型以流式（Stream）的方式返回结果，而不是等全部生成完再返回
                .stream()
                // 提取流式结果中的文本内容部分，忽略元数据，直接返回 Flux<String>
                .content()
                // 【关键新增】在每个数据块返回时，将其追加到 StringBuilder 中
                .doOnNext(aiResponseBuilder::append)
                // 【关键新增】当流完全结束时，将完整的 AI 回答持久化到内存会话中
                .doOnComplete(() -> sessionService.addMessageToSession(finalSessionId, "ai", aiResponseBuilder.toString()));
    
```

### 前端:

#### 1.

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

#### 2.滚动条

 overflow-y: auto;  使用css样式实现，在文字超过聊天框高度时自动显现

使用以下方法使滚动条回到底部，`scrollTop`: 当前滚动条滚过的距离

```vue
chatMessagesRef.value.scrollTop = chatMessagesRef.value.scrollHeight
```

#### 3.vue函数的定义

computed 是响应式数据，即与ref与relactive相同，当函数中的元素发生变化时会自动 更新

async 一般与await配合使用，表示该函数是异步函数，其存在主要是为了解决某些函数处理时间过长导致浏览器无法正常渲染问题，加上该声明表示该函数有可能是耗时久的函数，**浏览器会先去做别的任务，等耗时任务处理完后才回来执行，**它会自动返回一个Promise对象。await的是异步等待，只能在被async声明的函数中使用，表示暂停，知道其后的任务处理完成

&nbsp;

## 6.Tool的使用

两种使用方式：**声明式与编程式**（基于 Java 8 的 Function<Request, Response> 接口，将其注册为 Spring Bean）

### 定义

可以在一个统一的Tool组件中使用@Tool注解像定义Bean一样定义，传入的参数定义为@ToolParam，这两个注解都可以携带参数description，表示描述，用来帮助大模型理解字段的含义，参数也可以是某一个实体类型，在定义该实体时也可以使用@ToolParam注解定义字段

```
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Component;

@Component
public class WeatherTools {

    // 必须提供详尽的 description，大模型靠它来理解什么时候该用这个工具
    @Tool(description = "根据城市名称查询该城市当前的天气状况和温度")
    public WeatherResponse getWeather(WeatherRequest request) {
        // 模拟调用外部气象API
        if ("厦门".equals(request.city())) {
            return new WeatherResponse("晴天", 28.5);
        }
        return new WeatherResponse("阴天", 22.0);
    }

    // 建议入参和出参使用 Java Record，更方便生成 JSON Schema 传递给模型
    public record WeatherRequest(String city) {}
    public record WeatherResponse(String condition, double temperature) {}
}
```

调用方式也有两种，一是在配置chatCline中使用defaultTools(new toolname())调用或在调用（call（）时）使用tools（[names]）传入

## 7.advisor的使用

1. 对话记忆（Chat Memory Advisors）

由于大模型本身是无状态的，需要通过 Advisor 在每次请求时自动带上历史聊天记录。Spring AI 提供了三种不同的记忆机制：

MessageChatMemoryAdvisor

用法：从 ChatMemory 存储中读取历史记录，并以 Message 消息列表 的结构（User/Assistant 对话流）直接追加到当前的请求中。

特点：最符合主流模型（如 OpenAI、DashScope）原生多轮对话接口的组织形式。

PromptChatMemoryAdvisor

用法：读取历史记录后，将其转换为文本，嵌入到 System Prompt（系统提示词） 内部。

特点：适合一些对多轮 Message 格式支持不够好、或者需要严格在 System 级别控制记忆逻辑的模型。

VectorStoreChatMemoryAdvisor

用法：在大规模长文本对话中，它不会无脑携带所有历史，而是通过 向量数据库（Vector Store）进行相似度检索，只把与当前问题最相关的历史片段提取出来塞进 Prompt。

2. 知识检索增强（QuestionAnswerAdvisor）

用法：这是实现 RAG（检索增强生成） 的终极偷懒神器。你只需要丢给它一个 VectorStore（向量数据库），它就会在用户提问时，自动把输入拿去向量库做相似度搜索，然后将搜出来的文档（Documents）作为上下文自动拼接到 Prompt 里。

3. 内容安全合规（SafeGuardAdvisor）

用法：用于构建安全网。你可以传入一组敏感词或违规词列表。当用户的 Prompt 触发了这些词时，该 Advisor 可以直接拦截并阻止请求发送给 LLM，或者在 LLM 响应包含违规词时进行重写或拦截。

4. 日志与监控（SimpleLoggerAdvisor）

用法：在测试或生产排查问题时非常实用，它会自动打印出传给大模型的完整 ChatClientRequest（包含组装后的各种提示词）以及大模型返回的 ChatClientResponse（包含 Token 消耗、元数据等）。

## 5.自定义 Advisor 的开发

当内置组件无法满足你的业务（例如：你想在接口层**统一计算并记录用户扣除的 Token 积分**，或者**做统一的权限校验**）时，你可以编写自定义 Advisor。

Spring AI 提供了两个核心接口：

- `CallAroundAdvisor`：用于处理阻塞/非流式（Non-streaming）的请求。
- `StreamAroundAdvisor`：用于处理流式（Streaming Flux）的请求。

```
import org.springframework.ai.chat.client.advisor.api.CallAroundAdvisor;
import org.springframework.ai.chat.client.advisor.api.CallAroundAdvisorChain;
import org.springframework.ai.chat.client.advisor.api.AdvisedRequest;
import org.springframework.ai.chat.client.advisor.api.AdvisedResponse;
import org.springframework.core.Ordered;

public class TokenUsageAdvisor implements CallAroundAdvisor {

    @Override
    public AdvisedResponse aroundCall(AdvisedRequest advisedRequest, CallAroundAdvisorChain chain) {
        // 1. 【Before 阶段】可以在这里拦截或修改请求（例如：给用户的 Prompt 强行加上后缀）
        System.out.println("Advisor 拦截 - 准备发送给模型的 Prompt: " + advisedRequest.userText());

        // 2. 放行，驱动链路流转（调用下一个 Advisor，直至进入大模型）
        AdvisedResponse advisedResponse = chain.nextCall(advisedRequest);

        // 3. 【After 阶段】模型返回结果了，在此拦截响应并读取 Metadata
        if (advisedResponse.response().getMetadata() != null) {
            var usage = advisedResponse.response().getMetadata().getUsage();
            if (usage != null) {
                System.out.printf("【Token 审计】提示词消耗: %d, 补全消耗: %d, 总计: %d%n",
                        usage.getPromptTokens(), usage.getGenerationTokens(), usage.getTotalTokens());
                // 在这里可以编写你的数据库扣减积分积分逻辑
            }
        }

        return advisedResponse;
    }

    @Override
    public int getOrder() {
        // 返回该 Advisor 在执行链中的优先级，数字越小优先级越高
        return Ordered.LOWEST_PRECEDENCE;
    }

    @Override
    public String getName() {
        return "TokenUsageAdvisor";
    }
}
```

## 8.结构化输出

强制模型返回指定格式（如 **JSON、Java Bean、List** 或者是自定义的领域模型）的数据

使用原理：`StructuredOutputConverter`（结构化输出转换器），Spring AI 会自动在你的 **Prompt 末尾追加**一段指令（形如 “*请返回如下格式的 JSON...*”），并在收到大模型响应后自动利用 Jackson 反序列化为 Java 对象。

结构化输出转换器类型：`BeanOutputConverter` (返回自定义 Java 对象)、`MapOutputConverter` (返回键值对 Map)、`ListOutputConverter` (返回数组/集合 List)

```
// 1. 定义你期望的返回结构 (使用 Record 非常优雅)
public record ActorsFilms(String actor, List<String> movies) {}

// 2. 组装 ChatClient 并使用实体类直接接收
ActorsFilms actorsFilms = chatClient.prompt()
    .user("给我推荐演员成龙的 3 部经典电影。")
    .entity(ActorsFilms.class) // 核心：直接指定返回的实体类型
    .call()
    .content();

System.out.println("演员: " + actorsFilms.actor());
System.out.println("电影列表: " + actorsFilms.movies());
```

Map

```
.entity(new ParameterizedTypeReference<Map<String, Object>>() {})
```

List

```
.entity(new ParameterizedTypeReference<List<String>>() {})
```

entity（）的作用是将返回的自然语言转化为对应对象，底层调用的是结构化输出转换器

当你调用 `.entity(User.class)` 时，Spring AI 在背后为你自动完成了一系列复杂操作：

1. **生成格式指令**：在发送给 AI 的提示词（Prompt）中自动追加格式要求。它会基于你传入的 `User.class` 生成一个 JSON Schema（JSON 模式），并明确指示模型“**必须以符合此 Schema 的 JSON 格式响应，且不要包含任何额外解释**”。
2. **发送与接收**：将整合了格式要求的完整 Prompt 发送给 AI 模型，并接收模型返回的文本。理想情况下，该文本是一个符合要求的 JSON 字符串。
3. **自动解析与映射**：模型返回文本后，`entity()` 方法的底层转换器（如 `BeanOutputConverter`）会自动执行解析和转换：
  - 接收 AI 返回的 JSON 字符串。
  - 使用 Jackson 等 JSON 解析库，根据 `User` 类的定义（字段名、类型）进行反序列化。
  - 最终生成一个填充好数据的 `User` 实例返回给你。

**字段名映射 (**`@JsonProperty`**) Java实体类字段名与ai生成的字段名不同**

**字段描述 (**`@JsonPropertyDescription`**) 用来更好地提示ai应该填入的信息**

当你定义一个 `record` 时，Java 编译器会自动为你生成以下全部内容：

1. **一个全参数的构造方法**
2. **所有字段的私有 final 存储**（因此 record 是**不可变**的）
3. **所有字段的 public getter 方法**（注意：getter 的名称就是字段名本身，**不带 get 前缀**）
4. **合理的** `equals()` **和** `hashCode()` **方法**（基于所有字段）
5. **清晰的** `toString()` **方法**

### 如何解决返回的输出不准确的问题

1.强类型（jsonSchema）校验，可使用`@JsonPropertyDescription` 来保证准确性

2.自愈（将返回的错误信息重新喂给大模型解决），通过在调用阶段.option(RetryOptions.builder().maxAttempts(3).build())

3.多层兜底，小模型降级，将输出的错误信息交给小模型解析

4.人工校验，本地补丁，适用于格式可预测

## 9.RAG（Retrieval-Augmented Generation，检索增强生成）

> ## 核心要点总结
>
> - **两大核心阶段**：离线数据灌入（ETL）与在线检索生成（Query）。
> - **核心组件支撑**：`DocumentReader`（读源）、`DocumentTransformer`（切分）、`VectorStore`（存储/检索）。
> - **极简实现技巧**：在基础应用中，利用 Spring AI 内置的 `QuestionAnswerAdvisor` 可以做到“一行代码”优雅织入 RAG。

流程是提取，切片（chunk），向量化（embedding），存储（向量数据库）

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/b7b19313-c6c9-45c5-a6ce-78c34d72016d.png)要在保证精度的情况下使用算法优化

## RAG 的两大阶段编码

### 1. 离线阶段：构建向量输入流（ETL 管道）

Spring AI 提供了一套非常直观的流式组件：`DocumentReader` -> `DocumentTransformer` -> `VectorStore`。

Java

```
@Autowired
private VectorStore vectorStore; // 注入你配置好的向量数据库（如 PGVector, Milvus, Redis 等）

public void initKnowledgeBase(Resource pdfResource) {
    // 1. 读取原始文档 (例如一份仓库管理系统的内部规范 PDF)
    PagePdfDocumentReader pdfReader = new PagePdfDocumentReader(pdfResource);

    // 2. 转换与切分 (大模型单次接收有 Token 限制，必须切成碎片)
    // TokenTextSplitter 默认按 Token 大小切分，确保每一块(Chunk)大小适中，并带有重叠部分(Overlap)以保持语义连续
    TokenTextSplitter splitter = new TokenTextSplitter(500, 100, 5, 10000, true);
    List<Document> documents = splitter.apply(pdfReader.get());

    // 3. 灌入向量数据库 (此步骤底层会自动调用 EmbeddingModel 将文本转为向量并持久化)
    vectorStore.accept(documents);
}

```

### 2. 在线阶段：检索并喂给大模型

当向量库里已经有了数据，如何优雅地在业务接口里使用它？Spring AI 提供了两种实现手段。

#### 方案 A：使用 Advisor 拦截器（极简推荐 ⭐️⭐️⭐️⭐️⭐️）

如果你不需要魔改检索逻辑，可以直接挂载 `QuestionAnswerAdvisor`。它会默默帮你打理好“查库 -> 拼 Prompt”的一切脏活累活。

Java

```
@RestController
@RequestMapping("/ai")
public class KnowledgeChatController {

    private final ChatClient chatClient;

    // 构造时直接将 QuestionAnswerAdvisor 声明为默认顾问
    public KnowledgeChatController(ChatClient.builder builder, VectorStore vectorStore) {
        this.chatClient = builder
                .defaultAdvisors(new QuestionAnswerAdvisor(vectorStore, SearchRequest.defaults()))
                .build();
    }

    @GetMapping("/rag/chat")
    public String chatWithKnowledge(@RequestParam String message) {
        // 表面上只是正常的提问，但内置的 Advisor 已经悄悄完成检索并替换了 Prompt 架构
        return chatClient.prompt()
                .user(message)
                .call()
                .content();
    }
}

```

#### 方案 B：底层手动编排（灵活度高，适合精细控制 ⭐️⭐️⭐️）

如果你想在检索出来后做一层**权限过滤**、或者做**重排序（Rerank）**、或者想限制只拿匹配度大于 0.8 的数据，可以手动提取：

Java

```
public String manualRagChat(String userQuery) {
    // 1. 手动去向量库做相似度检索，并限制只拿相关度最高的前 3 条
    List<Document> similarDocuments = vectorStore.similaritySearch(
            SearchRequest.query(userQuery).withTopK(3)
    );

    // 2. 将捞出来的文档片段拼接成纯文本上下文
    String context = similarDocuments.stream()
            .map(Document::getContent)
            .collect(Collectors.joining("\n"));

    // 3. 编排进用户提示词中
    return chatClient.prompt()
            .user(u -> u.text("""
                    你是一个严谨的内部助手。请根据以下参考内容回答用户的问题。如果参考内容中没有提到，请直接回答"知识库中无相关记载"，切勿胡乱编造。
                    
                    【参考内容】：
                    {context}
                    
                    【用户问题】：
                    {question}
                    """).param("context", context).param("question", userQuery))
            .call()
            .content();
}
```

&nbsp;