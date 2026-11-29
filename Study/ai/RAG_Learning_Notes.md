# 📝 实习技术学习笔记：生产级 RAG 系统与 RAG Agent 实战

**日期**：2026年08月07日  
**主题**：RAG 核心流程、Milvus 数据库、SDK 架构、LangChain & LangGraph 重构与流式机制  
**整理人**：AI 研发实习生  

---

## 🧩 一、 RAG (检索增强生成) 标准流程

RAG 旨在通过“外挂私有知识库”解决 LLM 的**幻觉问题**与**知识滞后性**。

```
[知识库文件] ──> 1. Chunking 切片 ──> 2. Embedding 向量化 ──> 3. 写入 Milvus 向量库
                                                                   │ (存储/检索)
[用户提问] ──────> 4. Query 向量化 ─────────> 5. 余弦相似度检索 ◄───────┘
                                                   │ (Top-K 关联上下文)
                                                   ▼
[合成 RAG Prompt] ───────────────────> 6. LLM (DeepSeek) 生成 ──> [精准回答]
```

1. **Indexing（索引）**：文档 $\rightarrow$ 滑动窗口切片 $\rightarrow$ 向量化 $\rightarrow$ 存入 Milvus。
2. **Retrieval（检索）**：Query $\rightarrow$ 向量化 $\rightarrow$ 余弦相似度近邻检索 Top-K 向量切片。
3. **Generation（生成）**：提取上下文 $\rightarrow$ 拼接 Prompt $\rightarrow$ 喂给 DeepSeek 大模型生成回答。

---

## 🛠️ 二、 核心 API 函数与类速查

### 1. 向量 Embedding 模型 (`sentence-transformers`)
* **`SentenceTransformer(model_path)`**：加载本地/在线向量模型（如 `BAAI/bge-small-zh-v1.5`，维度 **512**）。
* **`embedder.encode(texts, normalize_embeddings=True)`**：批量计算归一化高维向量。

### 2. 向量数据库 SDK (`pymilvus.MilvusClient`)
* **`MilvusClient(uri="http://localhost:19530")`**：连接 Milvus 服务（自动支持降级为本地单机 `milvus_demo.db`）。
* **`client.create_collection(name, dimension=512, metric_type="COSINE")`**：创建余弦相似度集合。
* **`client.insert(collection_name, data)`**：批量写入向量与元数据。
* **`client.search(collection_name, data=[query_vector], limit=top_k)`**：执行向量检索。

### 3. 大模型客户端 (`openai.OpenAI`)
* **`llm_client.chat.completions.create(...)`**：向 DeepSeek 发起多轮对话或工具调用决策。

---

## 🧠 三、 从普通 RAG 到 RAG Agent (智能体) 的进化

| 维度 | 普通 RAG 脚本 | RAG Agent (智能体) |
| :--- | :--- | :--- |
| **记忆机制** | 无记忆（单次问答） | **`AgentMemory` 上下文管理**（维护历史对话与截断） |
| **检索触发** | 机械死板（每次强行查库） | **自主决策 (ReAct Loop)**（闲聊直接回答，业务问题自动调工具） |
| **能力交互** | 单向回答 | 支持 **Tool Calling（工具调用）** 与工具结果自动二次合成 |

---

## ⚙️ 四、 OpenAI / DeepSeek SDK 架构设计解析

### 1. 树状命名空间设计 (`client.chat.completions.create`)
为什么不能直接 `client.create()`？为了防止 API 冲突，SDK 采用树状层级划分：
* `client.chat.completions.create(...)` ➔ **多轮对话生成** (`POST /v1/chat/completions`)
* `client.embeddings.create(...)` ➔ **向量计算** (`POST /v1/embeddings`)
* `client.images.generate(...)` ➔ **图片生成** (`POST /v1/images/generations`)

### 2. 关键参数与两阶段 ReAct 机制
* `tools=AGENT_TOOLS`：向 LLM 注入函数 JSON Schema 清单。
* `tool_choice="auto"`：让 LLM 自主决定是否调用工具。
* **两阶段调用过程**：
  1. **阶段 1（带 `tools`）**：LLM 思考并输出 `tool_calls`（包含调用的工具名与入参）。
  2. **阶段 2（带工具执行结果）**：将 `role: tool` 结果存入消息历史，LLM 总结输出最终回答。

---

## 🔗 五、 LangChain & LangGraph 框架重构对比

改用 **LangChain** 与 **LangGraph** 可大幅简化原生 ReAct 代码：

| 功能模块 | 原生 SDK 代码 (手写) | LangChain + LangGraph 框架 |
| :--- | :--- | :--- |
| **工具定义** | 手写数十行 JSON Schema | 增加 **`@tool`** 装饰器自动解析参数 |
| **模型调用** | `llm_client.chat.completions.create` | 统一抽象为 **`llm.invoke()`** / **`bind_tools()`** |
| **Agent 循环** | 手写 50+ 行两阶段 `if tool_calls` 循环 | **`create_react_agent`** 自动图调度 |
| **记忆管理** | 手写数组 append 与手动截断 | **`MemorySaver()`** 自动持久化管理 |

---

## ⚡ 六、 LangGraph 流式输出 (Streaming) 机制与避坑

### 1. 为什么要使用 `stream`？
* **降低首字延迟 (TTFT)**：从死等 3~5 秒变为几十毫秒内首字输出，呈现丝滑打字机效果。
* **实时观测 Agent 状态**：能实时捕捉 Agent 当前停留在哪个节点、正在调用什么工具。

### 2. 流式模式对比与避坑
* **`stream_mode="values"`（坑）**：按**节点快照**输出，等整个 Step 结束才返回整块文本，造成打字卡顿。
* **`stream_mode="messages"`（正解）**：按 **Token 碎片 (`AIMessageChunk`)** 输出，搭配 `print(msg.content, end="", flush=True)` 才能实现真正的逐字流式打字。

---

## ⚠️ 七、 实战避坑与运维备忘录

1. **Docker Compose 与 MinIO 端口隔离**：
   * `minio server /minio_data --console-address ":9001"`：将 **S3 API 端口 (9000)** 与 **Web Console 界面端口 (9001)** 分离，配合端口映射稳定访问后台。
   * Docker 容器网络互相访问使用服务名解析（如 `ETCD_ENDPOINTS: etcd:2379`）。
2. **`uv` 高性能包管理**：
   * `uv add langchain langchain-openai langgraph` 快速安装项目依赖。
   * `uv run <script.py>` 自动在虚拟环境中执行脚本。

---

## 💡 八、 总结心得
RAG Agent 的核心在于：**合理的切片粒度 + 高维 Embedding 匹配 + 严谨的 ReAct 工具决策 + 优秀的打字机流式交互**。
