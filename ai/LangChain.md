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


| 参数名                | 类型                          | 是否必填           | 默认值     | 作用                                                                                                                                                                                                                                                                                                   |
| ------------------ | --------------------------- | -------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `model`            | `str                        | BaseChatModel` | 是       | 无                                                                                                                                                                                                                                                                                                    |
| `tools`            | `Sequence[BaseTool          | Callable       | dict]   | None`                                                                                                                                                                                                                                                                                                |
| `system_prompt`    | `str                        | SystemMessage  | None`   | 否                                                                                                                                                                                                                                                                                                    |
| `middleware`       | `Sequence[AgentMiddleware]` | 否              | `()`    | 中间件列表。用于在 agent 执行过程中插入控制逻辑，例如动态 prompt、消息裁剪、工具拦截、容错、HITL 等。LangChain v1 很多高级能力都通过 middleware 实现。([reference.langchain.com]([https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com) "agents |
| `response_format`  | `ResponseFormat             | type           | dict    | None`                                                                                                                                                                                                                                                                                                |
| `state_schema`     | `type[AgentState]           | None`          | 否       | `None`                                                                                                                                                                                                                                                                                               |
| `context_schema`   | `type                       | None`          | 否       | `None`                                                                                                                                                                                                                                                                                               |
| `checkpointer`     | `Checkpointer               | None`          | 否       | `None`                                                                                                                                                                                                                                                                                               |
| `store`            | `BaseStore                  | None`          | 否       | `None`                                                                                                                                                                                                                                                                                               |
| `interrupt_before` | `list[str]                  | None`          | 否       | `None`                                                                                                                                                                                                                                                                                               |
| `interrupt_after`  | `list[str]                  | None`          | 否       | `None`                                                                                                                                                                                                                                                                                               |
| `debug`            | `bool`                      | 否              | `False` | 是否开启调试日志。开启后会输出更详细的节点执行、状态更新和流转信息。([reference.langchain.com]([https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com](https://reference.langchain.com/python/langchain/agents?utm_source=chatgpt.com) "agents                                                                |
| `name`             | `str                        | None`          | 否       | `None`                                                                                                                                                                                                                                                                                               |
| `cache`            | `BaseCache                  | None`          | 否       | `None`                                                                                                                                                                                                                                                                                               |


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

```
       详见[Messages - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/messages) 的多模态，不同数据格式要看各个官方文档
```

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


|                    |     |                                                     |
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

# 4.提示词

prompt是信息本身，message是信息载体


| 维度     | system prompt       | system message    |
| ------ | ------------------- | ----------------- |
| 本质     | 一段文本（指令内容）          | 一种消息类型（结构）        |
| 作用     | 定义模型行为              | 在对话中承载 prompt     |
| 是否独立存在 | ❌ 不能单独用             | ✅ API 中必须用        |
| 出现位置   | message 的 content 中 | message 的 role 字段 |
| 类比     | “命令内容”              | “装命令的信封”          |


### 在 LangChain 中：

```
from langchain.schema import SystemMessage

msg = SystemMessage(
    content="你是一个Python专家"
)
```

- `SystemMessage` → system message  
- `"你是一个Python专家"` → system prompt

## 4.1提示词工程

## Prompt 的基本结构

一个高质量 prompt 通常包含 4 个核心部分：

### 1️⃣ 角色（Role）

告诉模型“你是谁”

```
你是一个资深后端工程师
```

---

### 2️⃣ 任务（Task）

明确要干什么

```
请解释什么是递归下降语法分析
```

---

### 3️⃣ 约束（Constraints）

限制输出方式

```
要求：
- 使用简单语言
- 不超过200字
```

---

### 4️⃣ 输出格式（Format）

规定结果长什么样

```
请按如下格式输出：
定义：
优点：
缺点：
```

还有**输出示例**

## 4.2常见 Prompt 技巧（非常关键）

### 1️⃣ Few-shot（示例驱动）

给模型“样例”，它会模仿

```
输入：1+1
输出：2

输入：2+2
输出：4

输入：3+3
输出：
```

👉 模型会自动继续模式

---

### 2️⃣ Chain-of-Thought（思维链）

让模型“分步骤思考”

```
请一步一步推理并给出答案
```

👉 对数学、逻辑题非常有效

---

### 3️⃣ 明确格式（结构化输出）

```
请用JSON格式输出：
{
  "定义": "",
  "示例": ""
}
```

👉 在工程里非常重要（方便解析）

---

### 4️⃣ 约束 + 负面提示

```
不要编造信息，如果不确定请说明
```

👉 可以减少“幻觉”

# 5.Pydantic 模型

👉 **Pydantic 模型 = 带类型校验和自动转换的 Python 类数据结构定义工具**

核心能力是：

- 数据校验（Validation）
- 类型转换（Parsing）
- 数据序列化（Serialization）

```
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
使用：
user = User(name="Tom", age="18")
print(user)
```

age会被自动转化为int类型，原本是string

### 5.1增强校验

```
from pydantic import BaseModel, Field

class User(BaseModel):
    name: str = Field(min_length=2)
    age: int = Field(gt=0, lt=120)
```

👉 约束：  
name 至少 2 个字符  
age 在 1~119

## 5.2用例（tool）

```
from pydantic import BaseModel
from langchain.tools import tool

class WeatherInput(BaseModel):
    city: str

@tool(args_schema=WeatherInput)
def get_weather(city: str):
    """查询天气"""
    return f"{city} 晴天"
```

👉 作用：


| 部分           | 作用                   |
| ------------ | -------------------- |
| WeatherInput | 定义参数结构               |
| args_schema  | 告诉 LLM 参数长什么样        |
| Tool         | 自动生成 function schema |


## 5.3工程中的真实作用

### 1️⃣ Optional（可选字段）

默认值是必要的

```
from typing import Optional

class User(BaseModel):
    name: str
    email: Optional[str] = None
```

---

## 2️⃣ 默认值

```
age: int = 18
```

---

## 3️⃣ 别名（alias）

```
class User(BaseModel):
    user_name: str = Field(alias="userName")
```

👉 支持前端 JSON：

```
{
  "userName": "Tom"
}
```

---

## 4️⃣ 嵌套模型（很常用）

```
class Address(BaseModel):
    city: str

class User(BaseModel):
    name: str
    address: Address
```

---

## 5️⃣ 列表类型

```
from typing import List

class User(BaseModel):
    tags: List[str]
```

---

## 6️⃣ 自定义校验（高级）

### v1 写法：

```
from pydantic import validator

class User(BaseModel):
    age: int

    @validator("age")
    def check_age(cls, v):
        if v < 0:
            raise ValueError("年龄不能为负")
        return v
```

---

### v2 推荐写法：

```
from pydantic import field_validator

class User(BaseModel):
    age: int

    @field_validator("age")
    def check_age(cls, v):
        if v < 0:
            raise ValueError("年龄不能为负")
        return v
```

---

## 7️⃣ 模型配置（Config）

```
class User(BaseModel):
    name: str

    class Config:
        extra = "forbid"  # 禁止多余字段
```

👉 防止前端乱传字段（很实用）

---

## 8️⃣ ORM 模式（对接数据库）

```
class Config:
    from_attributes = True  # v2
```

👉 可以直接解析 ORM 对象

# 5.4常见类

### 5.4.1 BaseModel（定结构）

> **BaseModel = 数据模型基类（负责解析 + 校验 + 转换）**

能自动类型转化，自动校验，支持dict/json与对象的相互转化

### 5.4.2 Field（定规则）

> **Field = 给字段增加“元信息 + 校验规则”**

用例：

```
from pydantic import BaseModel, Field

class User(BaseModel):
    name: str = Field(..., min_length=2, max_length=10)
    age: int = Field(gt=0, lt=120)
```


| 参数            | 作用                            |
| ------------- | ----------------------------- |
| `...`         | 必填字段（类似 @NotNull）             |
| `default`     | 默认值（不能与…同时用）                  |
| `gt / lt`     | 大于 / 小于                       |
| `min_length`  | 字符串最小长度                       |
| `description` | 描述（给 LLM 用，**影响 tool 调用准确率**） |
| alias         | 别名                            |


# 6.工具

在底层，**工具是可调用的函数（本质）**，输入和输出明确，传递给[聊天模式](https://docs.langchain.com/oss/python/langchain/models). 模型根据对话上下文决定何时调用工具，以及提供哪些输入论证。对应的是tool call（），模型在判断需要调用时，会执行该函数，将参数（需要的变量，要调用的工具）封装在tool call字段中。

```
{
  "tool_call": {
    "name": "get_weather",
    "arguments": {"city": "北京"}
  }
}
```

## 6.1创建工具

创建工具最简单的方法是使用`@tool`装饰器。默认情况下，函数的文档字符串会成为工具的描述，帮助模型了解何时使用：

默认情况下，工具名称来源于函数名，可使用@tool("web_search"，description=（docstring内容，挑一个地方写）)定义工具名

```
from langchain.tools import tool

@tool
def search_database(query: str, limit: int = 10) -> str:
    """Search the customer database for records matching the query.

    Args:
        query: Search terms to look for
        limit: Maximum number of results to return
    """
    return f"Found {limit} results for '{query}'"

```

其中，""" """为docstring，是**必不可少**的，用于让LLM模型了解工具，帮助模型决定什么时候调用工具  

## 6.2类比理解

类比后端


| LangChain | 后端         |
| --------- | ---------- |
| Tool      | API        |
| Agent     | Controller |
| LLM       | 调度器        |


它与普通函数不同

Tool：

- 有语义描述（docstring）
- 有结构化参数（Pydantic）
- 可被 LLM 自动选择（tool call）

## 6.3使用Pydantic模型创建

```
from pydantic import BaseModel, Field
from typing import Literal

class WeatherInput(BaseModel):
    """Input for weather queries."""
    location: str = Field(description="City name or coordinates")
    units: Literal["celsius", "fahrenheit"] = Field(
        default="celsius",
        description="Temperature unit preference"
    )
    include_forecast: bool = Field(
        default=False,
        description="Include 5-day forecast"
    )

@tool(args_schema=WeatherInput)
def get_weather(location: str, units: str = "celsius", include_forecast: bool = False) -> str:
    """Get current weather and optional forecast."""
    temp = 22 if units == "celsius" else 72
    result = f"Current weather in {location}: {temp} degrees {units[0].upper()}"
    if include_forecast:
        result += "\nNext 5 days: Sunny"
    return result
```

## !!! 6.4 预定义工具

在 LangChain 中，“预定义工具（built-in tools）”指的是：
👉 框架**已经帮你封装好**的、可以直接拿来用的 Tool（无需自己实现函数逻辑）

这些工具本质上已经帮你做了：

- 参数 schema 定义（通常基于 Pydantic）
- description（提示 LLM 如何使用）
- 实际执行逻辑（API / 本地调用）

---

# 一、LangChain 常见预定义工具分类

我按**工程用途**帮你分一下（比官方文档更清晰）

---

## 1️⃣ 搜索类工具（最常用）

### 🌐 SerpAPI / 搜索引擎

```python
from langchain.tools import SerpAPIWrapper
```

👉 用途：

- 搜索互联网信息
- 类似 Google

---

### 🌐 DuckDuckGo

```python
from langchain.tools import DuckDuckGoSearchRun
```

👉 特点：

- 免费
- 不需要 API Key

以自定义工具的形式调用

```
@tool
def duckduckgo_search(query: str) -> str:
    """
    Search for information on the internet using DuckDuckGo.

    Use this tool when you need to find real-time information,
    news, or facts that you don't know.

    Args:
        query: The search query string

    Returns:
        Search results as a text string
    """
    try:
        search = DuckDuckGoSearchRun()
        return search.invoke(query)
    except Exception as e:
        return f"Search error: {str(e)}"
```

---

📌 工程经验：

> 搜索类 Tool 通常是 Agent 的“基础能力”，没有它基本做不了开放问答

---

## 2️⃣ 代码执行类工具

### 🐍 Python REPL

```python
from langchain.tools import PythonREPLTool
```

👉 能力：

- 执行 Python 代码
- 做计算 / 数据处理

---

📌 示例：

```python
agent.invoke("计算 123 * 456")
```

👉 实际流程：

- LLM 生成 Python 代码
- Tool 执行
- 返回结果

---

📌 类比：

> PythonREPLTool ≈ “远程代码执行引擎”

---

## 3️⃣ HTTP / API 调用工具

### 🔗 Requests 工具

```python
from langchain.tools import RequestsGetTool
```

👉 用途：

- 调 REST API
- 抓取网页数据

---

📌 示例：

```python
agent.invoke("获取 https://api.example.com 的数据")
```

---

## 4️⃣ 文件系统工具

```python
from langchain.tools import (
    ReadFileTool,
    WriteFileTool,
    ListDirectoryTool
)
```

---

👉 能力：


| 工具                | 作用   |
| ----------------- | ---- |
| ReadFileTool      | 读取文件 |
| WriteFileTool     | 写文件  |
| ListDirectoryTool | 查看目录 |


---

📌 使用场景：

- 自动生成代码文件
- Agent 操作本地项目

---

## 5️⃣ 数据库工具

### 🗄 SQL Database Tool

```python
from langchain.tools.sql_database import QuerySQLDataBaseTool
```

👉 能力：

- 自动生成 SQL
- 查询数据库

---

📌 工程理解：

> LLM → 生成 SQL → Tool 执行 → 返回结果

---

## 6️⃣ Shell 工具（高权限）

```python
from langchain.tools import ShellTool
```

👉 能力：

- 执行 Linux 命令

⚠️ 风险极高（生产慎用）

---

## 7️⃣ 时间 / 数学工具

### ⏰ 时间工具

```python
from langchain.tools import TimeTool
```

---

### ➗ 数学工具

```python
from langchain.tools import Calculator
```

👉 用于：

- 精确计算（避免 LLM 算错）

---

## 8️⃣ 结构化工具（推荐重点掌握）

### StructuredTool

```python
from langchain.tools import StructuredTool
```

👉 特点：

- 基于 Pydantic
- 参数更严谨
- 更适合生产

---

📌 示例：

```python
tool = StructuredTool.from_function(func)
```

---

# 二、如何加载预定义工具？

LangChain 提供统一入口：

```python
from langchain.agents import load_tools

tools = load_tools(["serpapi", "llm-math"])
```

---

👉 常见名称：


| 名称          | 对应工具     |
| ----------- | -------- |
| serpapi     | 搜索       |
| llm-math    | 数学计算     |
| python_repl | Python执行 |


---

# 三、预定义工具 vs 自定义工具


| 对比   | 预定义工具 | 自定义工具 |
| ---- | ----- | ----- |
| 开发成本 | 低     | 高     |
| 灵活性  | 一般    | 高     |
| 控制能力 | 弱     | 强     |
| 推荐场景 | 快速验证  | 生产系统  |


---

# 四、你必须知道的工程经验（重点）

---

## ⚠️ 1. Tool 不在多，在“准”

👉 太多工具：

- LLM 不知道选哪个
- 调用错误率上升

建议：
👉 控制在 **3~8 个核心工具**

---

## ⚠️ 2. 搜索 + 计算 = 基础组合

```text
搜索工具 + PythonREPLTool
```

👉 这是最常见的 Agent 配置

---

## ⚠️ 3. Tool 描述决定效果

即使是预定义工具：

👉 也可以重写 description（非常建议）

---

## ⚠️ 4. 生产环境尽量用 StructuredTool

原因：

- 参数可控
- 更安全
- 更稳定

---

# 五、底层本质总结

👉 所有预定义工具，本质都是：

> **封装好的 Function Calling + 参数 Schema + 执行逻辑**

---

# 六、一句话总结

> **LangChain 预定义工具 = 官方帮你封装好的“可直接被 LLM 调用的能力模块”**

---

如果你接下来要做项目（比如智能问答 / Agent 系统），我可以帮你设计：

👉 **“最小可用 Tool 组合（新手不踩坑版）”**
👉 或 **“企业级 Agent 工具架构（带分层设计）”**

## 6.5 Runtime上下文内容

## **访问上下文**

当工具能够访问运行时信息，如对话历史、用户数据和持久内存时，它们最为强大。本节介绍如何在工具内访问和更新这些信息。工具可以通过`ToolRuntime`参数，提供：


| 组成部分               | 描述                                        | 使用场景                 |
| ------------------ | ----------------------------------------- | -------------------- |
| **State**          | 短期记忆——当前对话（消息、计数器、自定义字段）存在的可变数据           | 访问通话记录，跟踪工具通话次数      |
| **Context**        | 不可变配置在调用时传递（用户ID，会话信息）                    | 根据用户身份个性化回答          |
| **Store**          | 长期记忆——能够在对话中保存下来的持久数据                     | 保存用户偏好，维护知识库         |
| **Stream Writer**  | 在工具执行过程中实时发布更新                            | 展示长期运营的进展            |
| **Execution Info** | 当前执行的身份和重试信息（线程ID、运行ID、尝试次数）              | 访问线程/运行ID，根据重试状态调整行为 |
| **Server Info**    | 在LangGraph服务器上运行时的服务器特定元数据（助手ID、图ID、认证用户） | 访问助手ID、图表ID或认证用户信息   |
| **Config**         | `RunnableConfig`执行死刑                      | 访问回调、标签和元数据          |
| **Tool Call ID**   | 当前工具调用的唯一标识符                              | 日志调用和模型调用的相关工具       |


&nbsp;

# 7. 记忆(Memory)

记忆分为短期记忆与长期记忆,二者的区别在于作用域而不在于时间长短

> 短期记忆是“**当前对话上下文**”，长期记忆是“**可检索的外部知识**”，两者最终都会被拼进 prompt，但**获取方式**完全不同

## 短期记忆:当前对话的上下文

## 长期记忆:跨对话作用,可持久化的知识/信息（数据库 / 向量库）


| 维度       | 短期记忆（Short-term） | 长期记忆（Long-term） |
| -------- | ---------------- | --------------- |
| 本质       | prompt 上下文       | 外部存储            |
| 存储位置     | 内存 / state       | DB / 向量库        |
| 生命周期     | 会话级              | 跨会话             |
| 是否参与每次推理 | ✅ 一定参与           | ❌ 按需检索          |
| 数据规模     | 小（受 token 限制）    | 大（可无限扩展）        |
| 实现方式     | messages         | RAG / DB        |


关键区别：

- 短期记忆：**直接带上**
- 长期记忆：**先找再带上**

## 7.1短期记忆

[详见Short-term memory - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/short-term-memory)

### 7.1.1简单调用

导包→create时设定checkpointer=InMemorySaver()→会话invoke时带上"configurable": {"thread_id": "user_001"},属性,用来标识区分会话

```
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

def get_weather(city: str) -> str:
    """查询城市天气"""
    return f"{city} 今天晴天"

agent = create_agent(
    model="gpt-4o-mini",
    tools=[get_weather],
    checkpointer=InMemorySaver()
)
```

==checkpoint本质上存的是过去会话的message==

### 7.1.2 生产环境不要用InMemorySaver()

`InMemorySaver` 只适合本地测试。服务一重启，记忆就没了。

而且它是存储在内存中的,容易导致**内存溢出**问题

生产环境建议用数据库型 checkpointer，比如 PostgreSQL。官方也建议生产中使用数据库-backed checkpointer。

需要安装langgraph.checkpoint.postgres包

概念上类似：

```
from langchain.agents import create_agent

from langgraph.checkpoint.postgres import PostgresSaver  


DB_URI = "postgresql://postgres:postgres@localhost:5442/postgres?sslmode=disable"
with PostgresSaver.from_conn_string(DB_URI) as checkpointer:
    checkpointer.setup() # auto create tables in PostgreSQL
    agent = create_agent(
        "gpt-5.4",
        tools=[get_user_info],
        checkpointer=checkpointer,
    )
```

## 7.1.3 短期记忆的核心流程

```
用户输入
   ↓
根据 thread_id 读取历史 messages
   ↓
Agent 推理 / 调工具
   ↓
生成回复
   ↓
把新 messages 保存回 checkpointer
```

本质上是prompt的拼接

## 必须注意：短期记忆会越来越长

长对话会带来三个问题：

```
1. token 超限
2. 成本变高
3. 模型被旧信息干扰
```

官方文档也明确提到，长对话历史可能超出上下文窗口，即使没超出，也会让模型响应更慢、成本更高，并可能被陈旧信息干扰。

常见处理方式：

```
最近消息保留：只保留最近 N 轮
摘要压缩：把旧消息总结成 summary
删除无用消息：过滤工具日志、重复内容
```

## 7.1.4 定制代理内存

默认情况下，代理使用`AgentState`管理短期记忆，特别是通过密钥记录对话历史。`messages`你可以延长`AgentState`以添加额外字段。自定义状态模式传递给`create_agent`使用`state_schema`参数。

```
AgentState存message,拓展后可存其他字段
```

```
from langchain.agents import create_agent, AgentState
from langgraph.checkpoint.memory import InMemorySaver


class CustomAgentState(AgentState):
    user_id: str
    preferences: dict

agent = create_agent(
    "gpt-5.4",
    tools=[get_user_info],
    state_schema=CustomAgentState,
    checkpointer=InMemorySaver(),
)

# Custom state can be passed in invoke
result = agent.invoke(
    {
        "messages": [{"role": "user", "content": "Hello"}],
        "user_id": "user_123",
        "preferences": {"theme": "dark"}
    },
    {"configurable": {"thread_id": "1"}})
```

### 7.1.5 记忆管理策略

控制messages长度

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/77481fdb-c189-4379-a47e-3d69b85cb82f.png)1️⃣ 窗口裁剪（Window）

👉 **只保留最近 N 轮**

**记忆不完整,有记忆丢失的风险**

### 适用

- 聊天机器人
- 实时对话

### 使用

`AgentState` 是官方提供的存储message以实现短期记忆的类

`@before_model` 是中间件，作用是在调用大模型之前执行，类似AOP操作

`REMOVE_ALL_MESSAGES` 是 LangGraph 提供的特殊标记，用来清空消息列表。`RemoveMessage(id=REMOVE_ALL_MESSAGES)`

`*new_messages` new_messages是List[BaseMessage],*new_messages是BaseMessage,可以保持结构一致

```
from langchain.messages import RemoveMessage
from langgraph.graph.message import REMOVE_ALL_MESSAGES
from langgraph.checkpoint.memory import InMemorySaver
from langchain.agents import create_agent, AgentState
from langchain.agents.middleware import before_model
from langgraph.runtime import Runtime
from langchain_core.runnables import RunnableConfig
from typing import Any


@before_model
def trim_messages(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    """Keep only the last few messages to fit context window."""
    messages = state["messages"]

    if len(messages) <= 3:
        return None  # No changes needed

    first_msg = messages[0]
    recent_messages = messages[-3:] if len(messages) % 2 == 0 else messages[-4:]
    new_messages = [first_msg] + recent_messages

    return {
        "messages": [
            RemoveMessage(id=REMOVE_ALL_MESSAGES),
            *new_messages
        ]
    }

agent = create_agent(
    your_model_here,
    tools=your_tools_here,
    middleware=[trim_messages],
    checkpointer=InMemorySaver(),
)

config: RunnableConfig = {"configurable": {"thread_id": "1"}}

agent.invoke({"messages": "hi, my name is bob"}, config)
agent.invoke({"messages": "write a short poem about cats"}, config)
agent.invoke({"messages": "now do the same but for dogs"}, config)
final_response = agent.invoke({"messages": "what's my name?"}, config)

final_response["messages"][-1].pretty_print()
"""
================================== Ai Message ==================================

Your name is Bob. You told me that earlier.
If you'd like me to call you a nickname or use a different name, just say the word.
"""
```

### 使用案例

```
messages = [
    {"role": "user", "content": "你好"},
    {"role": "assistant", "content": "你好"},
    {"role": "user", "content": "我在学Java"},
    {"role": "assistant", "content": "不错"},
    {"role": "user", "content": "帮我写接口"},
]

messages = trim_window(messages, k=3)
```

👉 最终只保留最后3条

---

## 2️⃣ Token 限制（Token Budget）

👉 **按 token 数量裁剪，而不是条数**

### 适用

- &nbsp;

长文本场景  

- &nbsp;

多语言（长度不均）  

### 示例（简化版）

```
def trim_by_tokens(messages, max_chars=500):
    total = 0
    result = []
    for msg in reversed(messages):
        total += len(msg["content"])
        if total > max_chars:
            break
        result.insert(0, msg)
    return result
```

### 使用案例

```
messages = trim_by_tokens(messages, max_chars=200)
```

👉 控制“输入大小”，防止 token 爆

---

## 3️⃣ 摘要压缩（Summary）

👉 **把旧对话压缩成一句话/一段话**

**最优**

### 适用

- &nbsp;

长对话  

- &nbsp;

多轮任务  

---

### 使用

总结消息历史，可以使用内置的`SummarizationMiddleware`

[SummarizationMiddlewareApi](https://reference.langchain.com/python/langchain/agents/middleware/summarization/SummarizationMiddleware?_gl=1*13tnmrg*_gcl_au*MTY5MjQxOTU3My4xNzc3MTg5MDkw*_ga*MjAwMTI2NzgwOC4xNzc3MTg5MDkx*_ga_47WX3HKKY2*czE3NzcxODkwOTAkbzEkZzEkdDE3NzcxOTEyMjYkajYwJGwwJGgw)

```
from langchain.agents import create_agent
from langchain.agents.middleware import SummarizationMiddleware
from langgraph.checkpoint.memory import InMemorySaver
from langchain_core.runnables import RunnableConfig


checkpointer = InMemorySaver()

agent = create_agent(
    model="gpt-5.4",
    tools=[],
    middleware=[
        SummarizationMiddleware(
            model="gpt-5.4-mini",
            trigger=("tokens", 4000),
            keep=("messages", 20)
        )
    ],
    checkpointer=checkpointer,
)

config: RunnableConfig = {"configurable": {"thread_id": "1"}}
agent.invoke({"messages": "hi, my name is bob"}, config)
agent.invoke({"messages": "write a short poem about cats"}, config)
agent.invoke({"messages": "now do the same but for dogs"}, config)
final_response = agent.invoke({"messages": "what's my name?"}, config)

final_response["messages"][-1].pretty_print()
"""
================================== Ai Message ==================================

Your name is Bob!
"""
```

---

使用参数表


| 参数名                                   | 类型                                  | 作用             | 使用方式                       | 工程经验（重点）                                                                                                                                                                                            |
| ------------------------------------- | ----------------------------------- | -------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `model`                               | LLM / ChatModel                     | 用于生成摘要的模型      | `model=ChatOpenAI(...)`    | ⚠️ **不要用主模型**，建议用便宜模型降低成本                                                                                                                                                                           |
| `trigger`                             | `ContextSize`（如 `("tokens", 4000)`） | 触发摘要的条件        | `trigger=("tokens", 4000)` | 推荐用 tokens，而不是 message 数量，更稳定 ([LangChain 文档](https://docs.langchain.com/oss/python/migrate/langchain-v1?utm_source=chatgpt.com "LangChain v1 migration guide"))                                    |
| `keep`                                | `ContextSize`（如 `("messages", 20)`） | 摘要后保留多少上下文     | `keep=("messages", 20)`    | 默认保留最近 20 条消息 ([LangChain](https://reference.langchain.com/python/langchain/agents/middleware/summarization/SummarizationMiddleware?utm_source=chatgpt.com "SummarizationMiddleware"))              |
| `token_counter`                       | Callable                            | 自定义 token 计算函数 | `token_counter=your_fn`    | ⚠️ 默认估算不准（不含 system/tool）                                                                                                                                                                           |
| `summary_prompt`                      | Prompt / str                        | 控制摘要生成方式       | `summary_prompt="..."`     | 强烈建议自定义，否则容易丢关键信息                                                                                                                                                                                   |
| `max_summary_tokens`                  | int                                 | 限制摘要输出长度       | `max_summary_tokens=200`   | 防止 summary 自己膨胀                                                                                                                                                                                     |
| `trim_messages`（或内部行为）                | bool / 内部逻辑                         | 是否在总结前裁剪输入     | 默认开启                       | 防止 summarization 调用本身爆 token                                                                                                                                                                        |
| `context retention policy`（由 keep 控制） | tuple                               | 控制最终上下文结构      | `("tokens", 3000)` 等       | 支持 tokens / messages / 百分比 ([LangChain](https://reference.langchain.com/python/langchain/agents/middleware/summarization/SummarizationMiddleware?utm_source=chatgpt.com "SummarizationMiddleware")) |


`trigger支持三种写法`


| 写法                  | 含义        |
| ------------------- | --------- |
| `("tokens", 4000)`  | 按 token 数 |
| `("messages", 50)`  | 按消息数      |
| `("fraction", 0.8)` | 占模型上下文比例  |


Keep的写法


| 写法                  | 含义             |
| ------------------- | -------------- |
| `("messages", 20)`  | 保留最近20条        |
| `("tokens", 3000)`  | 保留最近3000 token |
| `("fraction", 0.3)` | 保留30%上下文       |


## 4️⃣ 内容删除

👉 **删除无价值信息**

**有无法回滚的风险**

### 应删除：

- &nbsp;

Tool 中间结果  

- &nbsp;

debug日志  

- &nbsp;

重复内容  

---

### 示例

删除前两条信息

若要删除全部:RemoveMessage(id=REMOVE_ALL_MESSAGES)

```
from langchain.messages import RemoveMessage  

def delete_messages(state):
    messages = state["messages"]
    if len(messages) > 2:
        # remove the earliest two messages
        return {"messages": [RemoveMessage(id=m.id) for m in messages[:2]]}
```

---

&nbsp;