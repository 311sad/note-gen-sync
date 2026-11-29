### Sentinel（资源与规则）

使用：包，8080，注释

资源：Web接口，注解资源，OpenFeifn等

每种资源错误时的**异常处理：BlockExceptioinHandle、Fallback**

&nbsp;

**规则：流量控制、熔断降级（fallback），系统保护，热点参数限流**

流量控制：参数（QPS、并发线程数），集群（单个阈值，集群阈值），连接方式（直连，链接，关连（只适用快速失败）），控制方式（直接失效、预热、匀速排队（漏桶算法））

熔断降级：及时切断不稳定调用，快速返回错误信息不积压，避免服务雪崩。一般在客户端配置，用以保护客户端。使用断路器实现

# Sentinel

最重要的两个维度：**资源**（Resource）[是一种**默认行为**,**所有Web接口**包括Controller与OpenFeign都是]和**规则**（Rule），通过字节码增强和拦截器机制，在运行时对代码逻辑（资源）进行监控，并根据预设的条件（规则）执行**流量控制、熔断降级、系统负载保护**等动作，从而保障微服务架构在应对突发流量或下游故障时的稳定性。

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

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/fdee7048-f7d5-4399-982c-ecad17087441.png)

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

该电脑为Work/software文件夹下

java -jar sentinel-dashboard-1.8.10.jar

在IDEA中导入sentinel依赖

```
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

在配置中

```
sentinel:
  transport:
    dashboard: localhost:8080 
//设置sentinel控制台的运行地址
  eager: true //用处是允许微服务被提前加载项目（项目未启动时就识别到）
```

然后访问8080端口，账密均为sentinel

即可访问Sentinel控制台

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/00afbab1-24ca-4456-9837-87b204346363.png)

**簇点链路（Cluster Node Link）是 Sentinel 中用来展示服务内部所有调用链路、核心资源及其实时流量状态**的全局监控视图。

其他各种规则的设定

&nbsp;

### 创建资源

一般来说资源是一种默认行为,所有web接口(包括远程调用都是资源),可以使用声明式或编程式的方式声明.

声明式:`使用@SentinelResource(value = "createOrder", blockHandler = "handleCreateOrderBlock")`

  将createOrder()方法加上该注解,然后在浏览器中调用

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/51757c8e-9f44-42bf-b931-9963c11648dd.png)

可以看见Sentinel检测到有一个/createWeb接口,下有我们@SentinelResource声明的createOrder之下有一个Get的Http请求

我们为它加上流控规则(点击+流控 按钮)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/80ac5258-9f9c-4250-b349-b7ab020d1c2b.png)

后续可以在流控规则中查看

然后我们测试以下快速刷新访问([localhost:8082/create?userId=22&&productId=1](http://localhost:8082/create?userId=22&&productId=1))就会发现![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/8c9f907c-43f8-4d10-9868-4223f561ab27.png)

这就是流控规则生效了,注意此时的规则是保存**在内存中**的,如果我们重新启动程序就会消失.这是Sentinel中的异常处理,对应各个**规则(流量控制,熔断降级,系统保护)**的异常

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/3c167bfc-c676-4119-82ad-81e449d17ba2.png)

#### 错误返回页面

可以看见当Web接口错误时,会默认调用BlockExceptionHandler类来处理

所以,如果想要控制返回的页面,只需要重写一个BlockExceptionHandler就行了

这里先创建了一个R错误类用来返回错误信息

PrintWriter是用来快速向响应体中写入数据的

ObjectMapper是用来实现JSON与JAVA对象(POJO)的相互转换的常用方法是pojo转JSON:writeValueAsString(Object value),以及反序列化:readValue(String content, Class&nbsp; valueType

```
@Component
public class MyBlockExceptionHandle implements BlockExceptionHandler {
    private ObjectMapper objectMapper = new ObjectMapper();
    @Override
    public void handle(HttpServletRequest request, HttpServletResponse response,String resourcename, BlockException e) throws IOException, ServletException {
        PrintWriter writer = response.getWriter();
        R error = R.error(500, resourcename + e.getClass());
        response.setContentType("application/json;charset=UTF-8");
        //设置响应头内容数据类型，以防出现乱码或前端解析失败问题
        String s = objectMapper.writeValueAsString(error);
        writer.write(s);
        writer.flush();
        writer.close();
        }
}

```

<img src="https://cdn.jsdelivr.net/gh/311sad/1@main/7721207a-3475-437d-957c-2bdf61739d8e.png" alt="image.png" width="503" height="32">

此时就是触发了流量控制规则返回FlowException

### 异常控制如果没被捕获会一直向上抛

当@SentinelResource注释的资源发生异常时，会根据他的注释（优先级为blockHandle>fallback>defaultfallback）寻找解决错误的方法，若都没有则一直向上抛直到被接收

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/062c8b8a-0706-4c45-9021-5f691af8a88a.png)

> 根据图中从上到下的层级，它们分别代表以下概念：
>
> #### 1. 根节点（上下文 / Context）
>
> - **名称：** `sentinel_spring_web_context`
> - **作用：** 这是 Sentinel 在 Spring Web 环境下默认创建的**上下文名称（Context Name）**。它代表了当前链路的入口起点。所有的 Spring MVC 路由请求都会在这个上下文之下进行传播。
>
> #### 2. 默认错误路由资源
>
> - **名称：** `/error`
> - **作用：** 这是 Spring Boot 默认的全局错误处理路径。当系统内部发生未捕获的异常并转向默认错误页面时，会触发这个资源的监控。
>
> #### 3. Web 资源节点（Web Entry）
>
> - **名称：** `/create`
> - **作用：** 这是一个标准的 **HTTP 接口资源**。它是通过 Spring MVC 的 URL 映射（例如 `@PostMapping("/create")`）自动生成的资源，代表前端请求的入口地址。
>
> #### 4. 自定义埋点资源（Custom Resource）
>
> - **名称：** `createOrder`
> - **作用：** 这是一个通过 `@SentinelResource(value = "createOrder")` 手动定义的**业务方法资源**。它嵌套在 `/create` 接口的调用链路下方，用于更细粒度地对核心业务逻辑进行限流或熔断保护。
>
> #### 5. Feign 外部调用资源（Feign Rpc Resource）
>
> - **名称：** `GET:http://service-product/product/{id}`
> - **作用：** 这是一个通过 **Feign 进行远程服务调用（RPC）的客户端资源**。Sentinel 会自动拦截 Feign 的 HTTP 请求，将其作为一个资源记录在链路中，方便对微服务之间的调用进行降级或熔断（如预防雪崩）。
>
> #### 6. 模糊匹配资源 / 兜底资源
>
> - **名称：** `/**`
> - **作用：** 这是 Spring Web 默认的拦截器路径匹配规则。代表所有未精确匹配到具体路由的其他静态资源或兜底请求路径。

自定义埋点资源的业务错误被fallback接收，Sentinel的规则错误被Blockhandle接收。Web资源节点的错误被BlockExceptionHandle接收。

### 规则

#### 流控规则：控制一定时间的流量，参数有QPS（统计每秒请求数）和线程开发数（统计开发线程数）；

集群阈值模式：单机均摊（每台多少流量），总体阈值（总共多少流量）

&nbsp;


|        |                                                |                                                                                                                                                                                                           |
| ----------- | --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **细化配置维度**  | **可选策略**                                            | **具体作用与业务场景**                                                                                                                                                                                                  |
| **1. 阈值类型** | **QPS (每秒查询率) 并发线程数**                             | **QPS：** 限制接口每秒被调用的次数（最常用）。 **线程数：** 限制该接口同时最多有多少个线程在处理，防止慢接口耗尽整个 Tomcat 或 Spring Boot 的线程池。                                                                                                                 |
| **2. 流控模式** | **直接**直接调控 **关联**根据另一项指标调控 **链路****针对指定调用方限制** | **直接：** 谁超标就限流谁。 **关联：** 保护核心接口。例如“入库单生成”和“查询库存”接口关联，当入库单生成流量过大时，直接限制查询接口，保障写操作成功。 **链路：** 针对特定的调用链路限流。例如同一个 `updateStock` 方法，只限制从 HTTP 接口过来的流量，不限制从定时任务过来的流量。                                             |
| **3. 流控效果** | **快速失败** **Warm Up (预热) 排队等待**                  | **快速失败：** 超出阈值直接抛异常阻断。 **Warm Up：** 适用于系统长期处于低水位，突然来大流量的场景。例如阈值是 100，它会在设定时间内从 33 (100/3) 缓慢增加到 100，给数据库建立连接、缓存预热留出时间。 **排队等待：** 严格控制请求通过的间隔时间（漏桶算法）。例如 1 秒只允许过 10 个请求，即每 100ms 处理一个，多余的排队，超时才丢弃，实现“削峰填谷”。 |


热点参数限流是流量控制的精细化运用：

> **面临问题：** 在电商秒杀、热门动态浏览等场景中，类似 `/product/{id}` 这种获取商品详情的接口，其整体的并发量可能都在可控范围内。但如果系统突然出现了一款爆款商品（例如 `id=1001` 的限量版商品），针对这一个特定 `id` 的请求量会瞬间激增，可能直接冲垮底层数据库。如果我们此时使用普通的“流量控制”直接限制 `/product/{id}` 这个接口的总量，就会导致其他购买普通商品（如 `id=1002`）的正常用户也被无辜拒绝，产生误杀。
>
> **解决策略：** 引入热点参数限流。Sentinel 会统计传入该接口的特定参数（如方法列表里的第一个参数 `id`）的各个具体值，并分别计算它们的 QPS。当某个特定值（如 `1001`）的 QPS 超过设定阈值时，单独拦截带有该值的请求，而携带其他值（如 `1002`）的正常请求则不受任何影响。

> **可能会发生的问题：配置了热点规则却完全不生效。** 在 Spring Boot 项目中，很多开发者发现配置了热点参数规则后，依然拦不住流量。这是因为 Sentinel 默认的 Web 拦截器只能拦截 HTTP 的 URL 路径，它不会自动去深入解析和提取 URL 问号后面的参数（如 `?id=1001`）。
>
> **相关知识点与解决方案：**
>
> - **必须使用** `@SentinelResource` **注解：** 热点限流的底层是基于 AOP 切面拦截机制实现的。只有在 Controller 层的方法上显式添加 `@SentinelResource(value = "resourceName")` 注解，Sentinel 才能通过反射机制拦截到该方法的运行，并精准提取出方法签名中的具体入参值。
> - **参数类型限制：** Sentinel 热点限流的参数值目前仅支持基本数据类型（如 `int`, `long` 等）以及 `String`。如果你的接口入参是一个复杂的自定义实体类对象（如 `OrderDTO`），热点规则是无法直接解析对象内部属性的，需要对其进行专门的代码处理或扁平化传参。

熔断降级：当服务链中的某个服务发生异常时，触发熔断降级，使用降级兜底策略。优点是这样服务可以正常运行下去，缺点是数据不准确（有些数据敏感的服务就没办法使用熔断降级）

`spring.cloud.sentinel.web-context-unify=false（该命令的作用是上下文解绑）`，最经典的故障表现就是：你在控制台辛辛苦苦配置了精确到具体入口的链路限流规则，但使用压测工具打入流量时，发现系统依然被瞬间击穿，限流规则如同虚设，这往往是初学者排查微服务雪崩隐患时最容易卡住的死角。

### 熔断降级

切断不稳定调用，实现快速返回错误信息，不积压，避免服务雪崩

配置在本地，用以保护客户端

使用熔断器实现，有闭合（可以访问），打开（返回错误信息），半开（已恢复，可重新访问）

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/dcaff3bd-d5dd-46aa-b94c-f2b415488fe4.png)

#### 慢比例调用

统计窗口内，慢请求数量 / 总请求数 超过该比例，则触发熔断。主要指标：RT  接口响应时间（指一次请求从发起调用到收到完整返回的耗时）

 比例阈值 慢请求数量/总请求数量超过该比例会触发熔断  

统计时长 统计多长时间内的请求

熔断时长 触发熔断后多久恢复