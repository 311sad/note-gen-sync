http协议的api的接口规范

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/ae803fbf-773a-42dc-aacf-0f8e3701108a.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f066aa5e-3a1e-4e33-b48c-362c8a068fe2.png)

# 1.简单的agent调用

使用文档：[智能体 | LangChain 中文文档](https://langchain-doc.cn/v1/python/langchain/agents.html)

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


|                     |                           |                                  |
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

&nbsp;