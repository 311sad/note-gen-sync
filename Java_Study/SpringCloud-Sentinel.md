&nbsp;

# Sentinel

最重要的两个维度：**资源**（Resource）和**规则**（Rule），通过字节码增强和拦截器机制，在运行时对代码逻辑（资源）进行监控，并根据预设的条件（规则）执行**流量控制、熔断降级、系统负载保护**等动作，从而保障微服务架构在应对突发流量或下游故障时的稳定性。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/9e769ce5-919a-47fd-86e4-47b9841b1f54.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/4271f25d-7442-4081-9e81-4fa09c6e4155.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/6ef04cc6-0974-42bd-8b9d-5c1400979194.png)

### Sentinel 的核心原理

> Sentinel 的工作原理基于**责任链模式（ProcessorSlotChain）和滑动窗口算法**。
>
> 1. **资源封装与拦截**：当请求进入系统时，Sentinel 会将需要保护的代码块、接口或方法定义为“资源”。系统会为该资源创建一个执行链条（Slot Chain）。
> 2. **数据统计（StatisticSlot）**：在责任链中，核心组件通过滑动窗口算法实时统计资源的 QPS（每秒查询率）、响应时间（RT）、异常比例等核心指标。
> 3. **规则校验（FlowSlot / DegradeSlot 等）**：获取到统计数据后，后续的校验插槽会判断当前流量是否触发了预设的限流规则或熔断降级规则。如果触发，则抛出 `BlockException`，直接拒绝请求或执行降级逻辑（Fallback）；如果未触发，则放行请求。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/7e811ba8-c726-48bc-bd31-c8efd4316a9e.png)

# 使用方式

## 启动方式

访问 Sentinel 的官方 GitHub 仓库 Release 页面（[https://github.com/alibaba/Sentinel/releases），在](https://github.com/alibaba/Sentinel/releases），在) Assets 列表中找到最新的编译包（例如 `sentinel-dashboard-1.8.x.jar`），并将其下载到一个固定的本地目录中。

```
java [-Dserver.port=8080] 
[-Dsentinel.dashboard.auth.username=admin ]
[-Dsentinel.dashboard.auth.password=ComplexPwd123 -Xms256m -Xmx256m] -jar sentinel-dashboard-1.8.x.jar
```

一般下列命令就行

```
java -jar sentinel-dashboard-1.8.x.jar
```

&nbsp;

&nbsp;