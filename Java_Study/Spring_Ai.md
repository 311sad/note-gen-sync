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

## 1.调用api（此处以阿里云为例）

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

使用如下方法调用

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

&nbsp;