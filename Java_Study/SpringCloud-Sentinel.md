&nbsp;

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

ObjectMapper是用来实现JSON与JAVA对象(POJO)的相互转换的常用方法是pojo转JSON:writeValueAsString(Object value),以及反序列化:readValue(String content, Class<T> valueType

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

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/7721207a-3475-437d-957c-2bdf61739d8e.png)

此时就是触发了流量控制规则返回FlowException

&nbsp;