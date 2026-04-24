http协议的api的接口规范

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/ae803fbf-773a-42dc-aacf-0f8e3701108a.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f066aa5e-3a1e-4e33-b48c-362c8a068fe2.png)

# 1.简单的agent调用

使用文档：[智能体 | LangChain 中文文档](https://langchain-doc.cn/v1/python/langchain/agents.html)

常用的回答输出**:result["messages"][-1]["content"]**

```
from langchain.agents import create_agent
import os
from langchain.tools import tool
from openai import OpenAI
from langchain_openai import ChatOpenAI
from proto.marshal.compat import message

# 初始化LLM
llm = ChatOpenAI(
    api_key="sk-b6548573a36d448aba82641ff0748308",  # 替换为你真实的阿里云 API Key
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    model="qwen-plus"
)
# 创建工具


# tools = [
#     Tool(
#         name="搜索引擎",
#         func=search.run,
#         description="当你需要查找实时信息、新闻或不知道的事实时使用此工具"
#     )
# ]
@tool
def getWeather(location: str) -> str:
    """
    Get the weather in a given Location.
    Args:
        location: city name or coordinates
 """
    return f"Current weather in {location} is sunny"
# 初始化Agent
agent = create_agent(
    model=llm,
    tools=[getWeather]

)


def run_agent(query: str):
    """运行Agent并返回结果"""
    try:
        result = agent.invoke(
                              {"messages": [{"role": "user", "content": query}]}
                              )
        # 提取最终回复内容
        if isinstance(result, dict) and "messages" in result:
            return result["messages"][-1].content

        return result
    except Exception as e:
        return f"执行出错: {str(e)}"


if __name__ == "__main__":
    print("🤖 LangChain Agent 已启动！")
    print("输入问题开始对话（输入'quit'退出）\n")

    while True:
        user_input = input("你: ").strip()
        if user_input.lower() in ['quit', 'exit', '退出']:
            print("再见！")
            break

        if user_input:
            print("\nAgent思考中...")
            response = run_agent(user_input)
            print(f"\nAgent: {response}\n")
```

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/16afe538-e98c-45ec-9ea2-584679f8f755.png)

## 1.1创建流程

1. 初始化LLM
2. 创建工具
3. 创建agent
4. 调用agent

## 1.2知识点

### 1.2.1初始化大模型时使用OpenAI与ChatOpenAi的区别


|                |                      |                             |
| ------------------- | ------------------------- | -------------------------------- |
| **对比维度**            | **OpenAI (基础语言模型 LLM)**   | **ChatOpenAI (聊天模型 Chat Model)** |
| **核心范式**            | 文本续写/补全 (Text Completion) | 角色化多轮对话 (Chat Completion)        |
| **OpenAI API 接口**   | `/v1/completions`         | `/v1/chat/completions`           |
| **输入数据格式**          | 纯字符串 (String)             | 消息对象列表 (List of Message Objects) |
| **输出数据格式**          | 纯字符串 (String)             | AI消息对象 (AIMessage Object)        |
| **代表/默认模型**         | `gpt-3.5-turbo-instruct`  | `gpt-3.5-turbo`, `gpt-4o` 等      |
| **LangChain 提示词模板** | `PromptTemplate`          | `ChatPromptTemplate`             |


**在创建调用agent时需要使用ChatOpenAI初始化的LLM**

**二者的初始化格式也不同，后者多了一个model属性**

### 1.2.2 创建tool工具时，需要使用“”“ ”“” 的docstring（文档字符串）

docstring 是大语言模型（LLM）理解工具功能的“说明书”；它解决了大模型无法直接阅读本地代码逻辑的问题；通过清晰、结构化的文字描述，它能帮助智能代理（Agent）准确决定何时调用该工具，并显著降低参数传递错误和模型“幻觉”。

LangChain 会提取这段自然语言描述，将其转化为符合特定大语言模型接口规范的**结构化数据**（例如转化为 OpenAI 的 Function Calling JSON Schema）。在 Agent 运行期间，这段被转化后的 docstring 会**作为系统提示词**（System Prompt）的一部分发送给大模型

```
from dataclasses import dataclass
from langchain.tools import tool, ToolRuntime

@tool
def get_weather_for_location(city: str) -> str:
    """获取指定城市的天气。"""
    return f"{city}总是阳光明媚！"

@dataclass
class Context:
    """自定义运行时上下文模式。"""
    user_id: str

@tool
def get_user_location(runtime: ToolRuntime[Context]) -> str:
    """根据用户 ID 获取用户信息。"""
    user_id = runtime.context.user_id
    return "Florida" if user_id == "1" else "SF"
```

> 工具应有良好的文档说明：其名称、描述和参数名称将成为模型提示的一部分。  
> LangChain 的 `@tool` **[装饰器](https://reference.langchain.com/python/langchain/tools/#langchain.tools.tool)** 会添加元数据，并通过 `ToolRuntime` 参数启用运行时注入

`ToolRuntime` 允许模型在调用工具时从上下文注入数据，该数据在agent调用时作为参数传入

agent.invoke(  
    {"messages": [{"role": "user", "content": "外面的天气怎么样？"}]},  
    config=config,  
    context=Context(user_id="1")  
)

### ** 1.2.3create_agent()使用及其参数


| 参数名                | 类型                                            | 是否必填 | 默认值     | 作用                                                                                                                                                                                                                                |
| ------------------ | --------------------------------------------- | ---- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `model`            | `str | BaseChatModel`                         | 是    | 无       | 指定 agent 使用的聊天模型。可以是模型字符串，如 `"openai:gpt-5.4"`，也可以直接传 `ChatOpenAI` 这类模型实例。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                        |
| `tools`            | `Sequence[BaseTool | Callable | dict] | None` | 否    | `None`  | 工具列表。可传 LangChain Tool、普通函数，或工具定义字典。若为 `None` 或空列表，则 agent 只有模型节点，没有工具循环。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                         |
| `system_prompt`    | `str | SystemMessage | None`                  | 否    | `None`  | 系统提示词。LangChain v1 中它是旧版 `prompt` 参数的重命名。可传字符串或 `SystemMessage`。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                                  |
| `middleware`       | `Sequence[AgentMiddleware]`                   | 否    | `()`    | 中间件列表。用于在 agent 执行过程中插入控制逻辑，例如动态 prompt、消息裁剪、工具拦截、容错、HITL 等。LangChain v1 很多高级能力都通过 middleware 实现。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain")) |
| `response_format`  | `ResponseFormat | type | dict | None`         | 否    | `None`  | 配置结构化输出。可以传 `ToolStrategy`、`ProviderStrategy`、Pydantic 模型类或 schema 字典。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                            |
| `state_schema`     | `type[AgentState] | None`                     | 否    | `None`  | 自定义 agent 状态结构。用于扩展默认 `AgentState`，例如增加 `user_id`、`preferences` 等字段。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                              |
| `context_schema`   | `type | None`                                 | 否    | `None`  | 运行时上下文 schema。用于给 agent 注入依赖或上下文数据。LangChain v1 的迁移文档也提到，运行时上下文推荐走 `context`。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                     |
| `checkpointer`     | `Checkpointer | None`                         | 否    | `None`  | 检查点持久化器，用于保存单线程/单会话状态，常用于短期记忆、对话记忆。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                                                               |
| `store`            | `BaseStore | None`                            | 否    | `None`  | 跨线程持久化存储。适合多会话、多用户共享/长期数据保存。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                                                                      |
| `interrupt_before` | `list[str] | None`                            | 否    | `None`  | 在指定节点执行前中断。适合做用户确认、人审等。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                                                                           |
| `interrupt_after`  | `list[str] | None`                            | 否    | `None`  | 在指定节点执行后中断。适合在输出后插入额外处理。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                                                                          |
| `debug`            | `bool`                                        | 否    | `False` | 是否开启调试日志。开启后会输出更详细的节点执行、状态更新和流转信息。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                                                                |
| `name`             | `str | None`                                  | 否    | `None`  | 给编译后的 agent 图命名。嵌入到其他图里作为子图时很有用，尤其适合多 agent 系统。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                                                   |
| `cache`            | `BaseCache | None`                            | 否    | `None`  | 为 graph execution 启用缓存。([reference.langchain.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com "agents | langchain"))                                                                           |


使用场景


| 场景                                 | 常用参数                                                     |
| ---------------------------------- | -------------------------------------------------------- |
| 最简单的 agent                         | `model`、`tools`、`system_prompt`                          |
| 需要结构化 JSON 输出                      | `response_format`                                        |
| 需要会话记忆                             | `checkpointer`                                           |
| 需要自定义状态字段                          | `state_schema`                                           |
| 需要动态 prompt / 工具拦截 / 容错/根据文本长度选择模型 | `middleware`                                             |
| 需要人工审批                             | `interrupt_before` / `interrupt_after` 或 HITL middleware |
| 调试执行过程                             | `debug=True`                                             |


### ** 1.2.4 invoke(),stream()使用

前者是阻塞式调用,后者是流式调用,区别在于返回消息的方式不同

stream**多了一个**stream_mode参数

注意不能在invoke中使用system_prompt


| 参数名        | 类型              | 是否必填 | 默认值   | 说明          |
| ---------- | --------------- | ---- | ----- | ----------- |
| `input`    | `dict           | Any` | ✅ 必填  | 无           |
| `config`   | `RunnableConfig | dict | None` | ❌ 可选        |
| `**kwargs` | 任意              | ❌ 可选 | -     | 透传参数（很少直接用） |


## 常见 stream_mode

### 1）`values`（推荐）

👉 只返回最终输出流（最像聊天）

```
for chunk in agent.stream(
    {"input": "讲个笑话"},
    stream_mode="values"
):
    print(chunk["messages"][-1].content, end="")
```

---

### 2）`updates`

👉 返回 Agent 每一步状态（调试用）

```
for chunk in agent.stream(
    {"input": "计算 12 * 35"},
    stream_mode="updates"
):
    print(chunk)
```

输出类似：

```
{
  "actions": [...],
  "observations": [...],
  "output": "420"
}
```

---

### 3）`messages`

👉 返回 token 级别（最细粒度）

返回 (chunk, metadata)

```
for chunk,metadata in agent.stream(
    {"input": "介绍AI"},
    stream_mode="messages"
):
    print(chunk.content)
```

### 带自定义 state（如果用了 state_schema）

```
agent.invoke({
    "messages": [...],
    "user_id": "123",
    "preferences": {"lang": "zh"}
})
```

👉 这些字段会进入 AgentState

config参数

```
config = {
    "configurable": {
        "thread_id": "thread-1"
    },
    "tags": ["test"],
    "metadata": {"source": "demo"}
}
```


| 字段             | 类型        | 说明                              |
| -------------- | --------- | ------------------------------- |
| `configurable` | dict      | 传递运行时变量（最常用是 thread_id）用于记忆     |
| `tags`         | list[str] | 打标签（用于 tracing / observability） |
| `metadata`     | dict      | 附加元信息                           |
| `callbacks`    | list      | 回调函数（日志、监控等）                    |
| `run_name`     | str       | 本次运行名称                          |


### !!! agent的执行流程


```mermaid
graph TD
    A["agent.invoke(input, config)"] --> B["初始化 State<br/>写入 messages / 自定义状态"]
    B --> C["进入 LangGraph Runtime"]
    C --> D["Model Node<br/>调用 LLM + 可用 tools + system_prompt"]
    D --> E{"模型是否返回 tool_calls?"}

    E -- 否 --> F["生成最终 assistant 消息"]
    F --> G["结束并返回完整 State"]

    E -- 是 --> H["Tool Node<br/>执行一个或多个工具"]
    H --> I["把 tool 结果写回 messages / state"]
    I --> J{"是否中断或需人工审批?"}

    J -- 是 --> K["interrupt_before / interrupt_after<br/>或 HITL 暂停"]
    K --> L["恢复执行"]
    L --> D

    J -- 否 --> D
```


invoke→LLM→tool call→(interrupt)→LLM→…→输出

# 2.模型

## 2.1初始化

1. 引入依赖 pip install -U langchain
2. 配置环境变量（api key）
3. 初始化模型（1.x新版可以使用langchain。chat.models包可以不用导入各模型开发商专用的包,阿里云不适配该包）

## 2.2调用

### 2.2.1阻塞式调用

使用invoke(),会在回答全部生成时才返回

### 2.2.2流式调用

使用stream() ,模型生成回答有多少返回多少

```
for chunk in llm.stream(user_input):
    # chunk 是 AIMessageChunk 对象，直接访问 content
    if hasattr(chunk, 'content'):
        print(chunk.content, end="", flush=True)
```

在agent中的调用

```
result1 = agent.stream(
    {
        "messages": [{"role": "user", "content": user_input}],
        "user_id": "u123",
        "preferences": {"lang": "zh"}
    },
{"configurable": {"thread_id": "thread-1"}},
    stream_mode="messages"
)

for chunk,metadata in result1:
        print(chunk.content, end="", flush=True)
```

## !!!在agent中的调用比在大模型的调用多了一段messages(必要)还有其他属性,流式调用还多了一个stream_mode(必要),不同mode流式调用的输出方式也不同

# 3.消息(Message)

LangChain中的Message（消息）是构建聊天模型（Chat Models）对话交互的核心基础数据单元，是一个**标准消息类型**。它不仅仅是一段纯文本，更是**带有“角色标签”的信息载体**。它定义了信息的发送方身份（如系统、用户、AI或工具），使得大模型能够清晰地理解对话的上下文逻辑与各方职责。

存在langchain_core.messages包中

**content属性不一定传的是字符串，还能用来传文件，称为多模态消息**

**当然，要求模型要支持多模态**

           详见[Messages - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/messages) 的多模态，不同数据格式要看各个官方文档

```
messages = [
    {"role": "system", "content": "你是一个助手"},
    {"role": "user", "content": "你好"}
]
```

等价于

```
from langchain_core.messages import HumanMessage, SystemMessage

messages = [
    SystemMessage(content="你是一个助手"),
    HumanMessage(content="你好")
]
```


|                         |          |                                                          |
| ----------------------- | -------- | -------------------------------------------------------- |
| **消息类型 (Message Type)** | **角色定位** | **核心作用与说明**                                              |
| **SystemMessage**       | 导演/规则制定者 | 提供背景上下文、设定AI的人设或工作规则（如：“你是一个资深翻译官”）。通常放在消息列表的最开头。        |
| **HumanMessage**        | 提问者/用户   | 代表真实用户的输入内容或需求（如：“帮我写一段Python代码”）。                       |
| **AIMessage**           | 响应者/AI助手 | 代表大语言模型生成的回复内容。它也可能包含 AI 决定调用外部工具的指令（Tool Calls）。        |
| **ToolMessage**         | 外部工具/执行器 | （也称 FunctionMessage）代表外部工具或函数执行后返回的结果。它告诉 AI 工具运行的产出是什么。 |
| **ChatMessage**         | 自定义角色    | 允许开发者为其指定任意非标准角色的消息（较少使用，一般用于特定的小众模型）。                   |


它们都有一个统一的基类**BaseMessage**

**每个Message的结构也不同**

```
AIMessage(
    content="",
    tool_calls=[
        {
            "name": "calculator",
            "args": {"expression": "2+2"},
            "id": "call_1"
        }
    ]
)
```

```
ToolMessage(
    content="4",
    tool_call_id="call_1"
)
```

```
from langchain_core.messages import HumanMessage

HumanMessage(
    content: Union[str, List[dict]],必要，后面可选 
    additional_kwargs: dict = {},   存额外信息
    response_metadata: dict = {},一般由模型返回时使用（HumanMessage 很少用）
    name: Optional[str] = None,指定用户名称（多角色对话）
    id: Optional[str] = None唯一标识一条消息（用于追踪）
)
content的内部结构：可用来传图片等数据
HumanMessage(
    content=[
        {"type": "text", "text": "帮我看看这张图"},
        {
            "type": "image_url",
            "image_url": {"url": "https://example.com/image.png"}
        }
    ]
)
```

HumanMessage在传参数时可以不写content，使用位置参数自动识别，若只有一个参数，则直接写在括号里，**若有多个参数**则需使用【】字典的形式，原本的 提问也不能直接用字符串写入，要{"type": "text", "text": "帮我看看这张图"}这种形式

### 实验

使用qwen3.5-plus多模态模型

！！！在找图片的过程中，网上直接复制的图像连接是略缩图连接，需要进行一次解码才能得到图片的直达URL，解码主要看略缩图URL的查询参数url后的内容

```
try:
    message = HumanMessage([
        {"type": "text", "text": query},
        {"type": "image", "url": "https://pic.code-nav.cn/post_cover/1610518142000300034/irOpezPH1SuofM5u.png"}
    ])
    result = agent.invoke(
        {
            "messages": message,
            "user_id": "u123",
            "preferences": {"lang": "zh"}
        },
        {"configurable": {"thread_id": "thread-1"}}
    )
```

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/56d66115-2256-4c13-a322-7cb21293de9a.png)这里是传在线url图片，若要查看本地图片，则需要先把本地图片转化为base64的格式，再按官方文档格式上传

&nbsp;