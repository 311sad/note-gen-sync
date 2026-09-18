  LangGraph的流式打印有一个重要的参数stream_mode.

  这个参数有几种预设的值可以使用:


| 取值颗粒度        | 数据内容                             | 最常见用途         |
| ------------ | -------------------------------- | ------------- |
| values（默认）   | 图步骤级，全量 State 字典状态快照             | 同步、查看全貌       |
| updates（本项目） | 节点级，`{节点名: 增量State}`             | 工具调用追踪、步骤进度流转 |
| messages     | Token 级，`(AIMessageChunk, meta)` | 打字机实时吐字       |
| custom       | 业务级，开发者自定义对象                     | 进度条百分比、阶段状态汇报 |
| debug        | 引擎底层级，引擎 trace 事件包               | 框架级排错与轨迹回放    |


这时候肯定有聪明的同学要问了.既然message是将模型输出的每一个token都打印出来,那干嘛还要使用update节点打印?

  这是因为update节点打印是**输出图节点返回的数据**,主要区别是输出那些纯代码逻辑的节点返回的数据,这些在模型输出中是不存在的,例如安全判定.

  这些不同mode的流式输出有不同的返回结构,**代码解包与打印方法都不同**.使用时需要注意


| stream_mode 模式    | 产出数据包结构（Payload 形态）                                                                             | Python 类型                | 核心打印 / 解包代码写法                                                                                                        | 换行控制与形态             | 常见代码失误                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------- | ------------------- | --------------------------------------------------------- |
| **messages**      | `(AIMessageChunk, metadata)`例：`(AIMessageChunk(content="你"), {"langgraph_node": "planner"})`   | 二元元组 `tuple`             | `chunk, meta = packet``if chunk.content:` `print(chunk.content, end="", flush=True)`                               | 不换行，逐字跳动的打字机流       | 漏写 `end=""` 导致一字占一行；或直接 `print` 把 `(chunk, meta)` 整串打出来   |
| **updates**（当前项目） | `{node_name: {state_key: state_value}}`例：`{"planner": {"messages": [AIMessage(...)]}}`         | 双层嵌套字典 `dict[str, dict]` | `for node, update in packet.items():` `msgs = update.get("messages", [])` `console.print(Panel(msgs[-1].content))` | 正常换行，块状卡片、表格、步骤条    | 试图拿它做逐字流式打字；或忘了外层还要解一层 `node_name` 的 key                  |
| **values**（默认模式）  | `{state_key: state_value}`（全量 State）例：`{"messages": [Human(...), AI(...)], "current_step": 1}` | 单层全量字典 `dict`            | `msgs = packet.get("messages", [])``if msgs:` `print(f"最新: {msgs[-1].content}")`                                   | 正常换行，图步骤结束的状态全貌     | 直接 `for m in packet["messages"]` 遍历，导致从第 1 轮到当前轮的历史不断重复刷屏 |
| **custom**        | 节点内 `writer(obj)` 传入的任意数据例：`{"progress": 0.85, "task": "向量检索"}`                                | 自定义对象（通常为 dict）          | `pct = packet.get("progress")``print(f"\r进度: {pct*100}%", end="", flush=True)`                                      | 行内覆盖（配合 `\r` 原地跳动）  | 假定它是固定结构而未做类型校验，不同节点传不同格式时报 `KeyError`                    |
| **debug**         | `{"type": "task", "step": 1, "payload": {...}}`例：包含 task_id、writes、checkpoint                  | 框架跟踪字典 `dict`            | `step = packet.get("step")``logger.debug(f"Step {step}: {packet.get('type')}")`                                     | 正常换行，底层引擎 Trace 日志行 | 直接用 `print()` 输出到前台，终端被海量底层调度信息淹没                         |


&nbsp;