## astream_events

使用LangChain核心接口（Runable）中的astream_events（agent.astream_events）

### astream_events用于监听模型运行状态与底层数据流,能够流式输出 Agent 思考、调用工具、检索文档等.(像deepseek深度思考一样).返回的是字符串字典（`event["event"]`）

```
async def astream_events(
    input: Any,
    config: Optional[RunnableConfig] = None,
    *,
    version: Literal["v1", "v2"],
    include_names: Optional[Sequence[str]] = None, 
    include_types: Optional[Sequence[str]] = None, 
    include_tags: Optional[Sequence[str]] = None,
    exclude_names: Optional[Sequence[str]] = None, 
    exclude_types: Optional[Sequence[str]] = None, 
    exclude_tags: Optional[Sequence[str]] = None,
    **kwargs: Any
) -> AsyncIterator[StreamEvent]:
```

input  输入内容    config  配置的会话id   

version  **必填项**。指定事件流 API 的版本，目前强烈建议强制写 `"v2"`，它提供了更稳定和统一的事件输出格式。

include_types   过滤器。你可以只监听特定类型的事件（比如只监听大模型打字，不监听工具调用），从而减少系统开销。

&nbsp;

返回的字典内容

```
{

"event": "on_chat_model_stream",  # 事件类型

    "name": "ChatOpenAI",             # 触发事件的组件名称

    "run_id": "1234-5678-abcd",       # 本次运行的唯一 ID

    "data": {                         # 核心数据载荷

        "chunk": AIMessageChunk(content="你好") 

    }

}
```

事件类型有:`on_chain_start` / `on_chain_end`：整个 Agent 任务开始/结束,`on_chat_model_stream`：大语言模型正在逐字输出文本,`on_tool_start` / `on_tool_end`：Agent 决定调用某个外部工具（如联网搜索、查询数据库），以及工具运行完毕返回结果

---

## json.dumps

json.dumps 将Python对象(dict,str等)转换为json

json.loads 将json转换为Python对象

如果没有s就是操作文件的

_extract_json_block 提取json

`model_dump`：Pydantic 模型 → 字典（V2 版 `.dict()`）

`model_dump_json`：Pydantic 模型 → JSON 字符串（V2 版 `.json()`）

yield是一种用于创建生成器的关键字,它不会像return一样直接销毁函数的运行状态,而是停下来输出后继续运行函数.

---

## 前端接收流式消息（SSE）的方式

### **一、 主流实现方式**

#### **1. Fetch API +** `ReadableStream`**（最常用，推荐）**

- **特点**：支持 `POST` 请求（可带请求头、复杂 Body 参数），非常适合大模型对话场景。
- **原理**：通过 `response.body.getReader()` 获取字节流读取器，配合 `TextDecoder` 实时转码并追加到 UI。

#### **2. 原生** `EventSource` **(SSE - Server-Sent Events)**

- **特点**：浏览器原生支持 HTTP 长连接推送。
- **局限**：仅支持 `GET` 请求，且无法方便地配置 Header（如传输 Auth Token）。

#### **3.** `WebSocket`

- **特点**：双向全双工通信。**双向、高频、低延迟、有状态**的场景才使用。
- **适用场景**：实时游戏、多方协作、聊天室等需要客户端频繁向服务端推送数据的场景。

&nbsp;