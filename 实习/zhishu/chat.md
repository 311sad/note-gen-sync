#### chat_router

&nbsp;

```
agents = await agent_manager.get_agents_info(include_configurable_items=False)

```

调用AgentManager类中的get_agents_info方法查询所有智能体对象,后面的include_configurable_items参数

False：仅返回智能体基本信息（ID、名称、描述等）

True：额外包含可配置项详情（configurable_items，如可调整的参数选项

```
async def call(query: str = Body(...), meta: dict = Body(None), current_user: User = Depends(get_required_user)):
  
```

Body表示从请求体中获取对象,()中的值为默认值,不写就是无默认值

```
model = select_model(
    model_provider=meta.get("model_provider"),
    model_name=meta.get("model_name"),
    model_spec=meta.get("model_spec") or meta.get("model"),
)
```

动态选择ai模型,需要参数供应商,模型名称,模型规格

```
return StreamingResponse(
        stream_agent_chat(
            query=payload.query,
            agent_config_id=payload.agent_config_id,
            thread_id=payload.thread_id,
            meta=dict(payload.meta or {}),
            image_content=payload.image_content,
            current_user=current_user,
            db=db,
        ),
        media_type="application/json",
    )
```

这段代码的作用是：**把 Agent 的流式输出直接作为 HTTP 流返回给前端**。

含义拆解：

1. `stream_agent_chat(...)`

调用服务层的异步生成器，边执行边产出结果（chunk），参数来自请求 `payload` + 当前用户 + 数据库会话。

2. `StreamingResponse(...)`

FastAPI 的流式响应包装器，不等全部完成才返回，而是实时推送。

3. `media_type="application/json"`

声明响应内容类型是 JSON（通常是按行输出的 JSON chunk）。

一句话：前端可以“边生成边看到回答”，而不是等整段回答完成后一次性返回。

&nbsp;