![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/0686628a-20df-4c5c-8925-1228ae4ae863.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f937821d-1495-47a9-b667-872c622574b5.png)以上是分布式架构的演进，各个阶段的各个概念

Spring Cloud 是一套用于构建微服务架构的工具集，它为开发者提供了在分布式系统中快速构建常见模式（如服务发现、配置管理、智能路由、断路器等）的标准化解决方案。

它的核心原理是利用 Spring Boot 的自动配置特性，将业界成熟的微服务组件（如 Netflix OSS、Alibaba 等开源项目）集成在一起，解决多个独立服务之间的通信和治理问题。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/0649a63c-a6a4-42e9-b569-f0385a8f478d.png)单体架构的优点是部署简单，缺点是难以处理高并发，因为一台服务器的性能有限。所以，就演进到了集群架构以应对该问题。

域名是用来代替难记的ip地址的，一般需要用户自己购买，然后与ip地址进行映射。节点指的是服务器。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/0ed32309-2268-4c21-9042-255b08b9009b.png)

集群架构（是当代企业常用的分布式架构）

一群服务器统称为集群，每个服务器就是一个副本（部署的都是同一个应用）

用户需要先访问一个域名，这个域名指向的ip地址部署了一个网关作为路由

一般会有一个服务器用来部署网关（请求流量的入口，一般使用Nginx），由网关进行流量转发，起到路由的作用，转发时会兼顾负载均衡，确保每台服务器的负担不会太轻或太重。

服务器的台数也不是固定的，根据公司的财政情况或其他因素，会对服务器进行扩缩容

 数据库也可以像服务器一样进行扩展与拆分（比如专门创建一个副本数据库用来应对大量的读操作）

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/5660a9da-3067-451a-b1ae-8e423a1ebfea.png)分布式架构与集群架构的区别在于，分布式架构是将程序拆分为一个个功能的独立模块部署在不同的服务器上，而集群架构下的服务器部署的是同一个程序。

分布式架构需要防止**单点故障**（当服务唯一部署在一台服务器上时，当这台服务器发生故障就会使整个应用瘫痪），所以我们需要将同一个服务部署在不同的服务器上，

同时为了防止**服务雪崩**（当服务链中的某个服务出现故障时，导致请求它的服务陷入等待），此时就需要通过**服务熔断（快速失败机制，当设定时间内的请求失败数超过某值，就直接停止向该服务的所有请求重新发送，该功能由springcloud Alibaba sentinel提供）**

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/580b5af1-ca4b-403f-804d-0b74ae1fe286.png)  部署在不同的服务器上的服务如何找到对应的服务？

通过注册中心实现（包含服务注册、服务发现与配置中心三个功能）。服务在部署时需向注册中心发送注册信息，注册中心中有服务-ip映射表，知道那一台服务器上有上门服务，这样服务在每次**远程调用**（RPC，http请求，返回json数据，这只是一种方式）前就可以通过服务发现找到对应的服务。配置中心管理的是服务配置的注册、更新与推送，当一个服务的配置发生改变后，配置中心会**同步**更改部署在其他服务器上的服务的配置。

服务与服务之间的远程调用是不经过网关的。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/4963fde4-3d34-40cf-b18b-9914edec7e88.png)分布式架构也与集群架构一样，通过**网关**管理请求路由，网关通过访问注册中心可以了解到各个服务部署的服务器（需要配置转发规则，例如/order/xxx 的请求需要转发至订单服务），服务间的调用一般不经过api网关。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/66e017d5-51eb-4e5e-9a7a-fb9b4b20fc25.png)分布式事务：当一次请求需要执行两个服务对数据库的操作时（这两个操作是属于同一事务，例如在订单下达时增加用户积分，这两个数据库操作是事务，中间是不能失败的）

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/2d6bb880-9dff-4139-98fd-56c6c1fb4069.png)SpringCloud的各个模块提供的功能：

Alibaba Nacos：注册中心与配置中心

Gateway：网关

OpenFeign：远程调用

Alibaba Sentinel：服务熔断

seata：分布式事务

分布式架构

将项目拆分为一个个独立的功能模块进行部署，就能解决多语言开发与高并发问题，这就是微服务

微服务的特点是自治，能做到独立部署，数据隔离，与语言无关

## 项目的构建

技术栈版本选择

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/717cef51-9c27-4576-887e-b4a35319c47c.png)项目工程结构

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/014f81a3-7dfa-4e52-9daf-05106a7e8325.png)

# Demo项目创建

## 父项目

是一个springboot项目，在pom文件中使用bom管理的方式管理依赖

```yaml
<dependencyManagement>
    <dependencies>
       <dependency>
          <groupId>org.springframework.cloud</groupId>
          <artifactId>spring-cloud-dependencies</artifactId>
          <version>${spring-cloud.version}</version>
          <type>pom</type>
          <scope>import</scope>
       </dependency>
       <dependency>
          <groupId>com.alibaba.cloud</groupId>
          <artifactId>spring-cloud-alibaba-dependencies</artifactId>
          <version>${spring-cloud-alibaba.version}</version>
          <type>pom</type>
          <scope>import</scope>
       </dependency>
    </dependencies>
</dependencyManagement>
```

可以有效解决依赖冲突问题，需要使用某个子依赖时，只需要在子项目中声明，会自动匹配到仓库中最合适的版本

&nbsp;

## Nacos

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/cfa50654-ecdf-4df0-bcb4-cb812f0215e5.png)

### 安装： 以下网址为nacos官方网址

### [https://nacos.io/zh-cn/docs/v2/quickstart/quick-start.html](https://nacos.io/zh-cn/docs/v2/quickstart/quick-start.html)

也可以使用docker部署

```bash
docker run -d --name nacos
-p 8848:8848 -p 9848:9848 -p 9849:9849 -e MODE=standalone
-e JVM_XMS=256m -e JVM_XMX=256m
-e JVM_XMN=128m -e NACOS_AUTH_TOKEN=VGhpSXNBQmFzZTY0U2VjcmV0S2V5Rm9yTmFjb3NBdXRoZW50aWNhdGlvbg==
-e NACOS_AUTH_IDENTITY_KEY=nacos -e NACOS_AUTH_IDENTITY_VALUE=nacos
nacos-registry.cn-hangzhou.cr.aliyuncs.com/nacos/nacos-server:v2.3.2
```

部署完成后在[http://localhost:8848/nacos/](http://localhost:8848/nacos/) 上访问查看服务数量与详细信息

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/84f08cd3-2b29-43ea-b625-1eab01e31b67.png)

## Service模块

  主要作用是用来定义微服务的实例

  pom文件中需添加后续微服务会使用的依赖,此处为远程调用与服务发现

```
<dependencies>
    <dependency>
        <groupId>com.alibaba.cloud</groupId>
        <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-openfeign</artifactId>
    </dependency>
</dependencies>
```

  还需要在对应的微服务模块中application.properties中添加

```
spring.cloud.nacos.server-addr=127.0.0.1:8848
```

  可以在IDEA的服务中创建并复制实例，方便后期测试

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/37572108-91bf-42fa-b211-245513271588.png)

 步骤：复制实例配置→在修改选项中打开配置实参→添加  - -server.prot=7000

## 服务发现

使用DiscoveryClient或NacosServiceDiscovery对象提供的API

发现被**@EnableDiscoveryClient**注释注解的微服务

主要有service , ServiceInstance , Host和Port

```

@SpringBootTest
public class DiscoveryTest {
    @Autowired
    DiscoveryClient discoveryClient;
    @Autowired
    NacosServiceDiscovery nacosServiceDiscovery;
    @Test
    void  nacosServiceDiscoveryTest() throws NacosException {
        for (String service : nacosServiceDiscovery.getServices()) {
            System.out.println("service = " + service);
            List<ServiceInstance> instances = nacosServiceDiscovery.getInstances(service);
            for (ServiceInstance instance : instances) {

                System.out.println("ip： "+instance.getHost()+"； "+"port = " + instance.getPort());
            }
        }
    }
    @Test
    void discoveryClientTest(){
        for (String service : discoveryClient.getServices()) {
            System.out.println("service = " + service);
            List<ServiceInstance> instances = discoveryClient.getInstances(service );
            for (ServiceInstance instance : instances) {
                System.out.println("ip: "+instance.getHost()+"; "+"port = " + instance.getPort());
            }
        }
    }
}
```

两个API的区别:


| **维度** | `DiscoveryClient`    | `NacosServiceDiscovery`    |
| ------ | -------------------- | -------------------------- |
| 所属框架   | Spring Cloud Commons | Spring Cloud Alibaba Nacos |
| 抽象层级   | **接口**（抽象）           | **具体类**（实现）                |
| 耦合度    | 低，无关注册中心             | 高，绑定 Nacos                 |
| 可移植性   | 切换注册中心无需改代码          | 切换需重写                      |
| 异常     | 无 checked 异常         | 抛 `NacosException`         |


最后使用`Product product =restTemplate.getForObject(url, Product.class);` 完成简要的远程调用。restTemplate可以使用专门的配置类定义后注册为Bean然后注入。

以下是简单的远程调用：

```java
private Product getProductFormRemote(Long id) {
    List<ServiceInstance> instances = discoveryClient.getInstances("service-product");
    ServiceInstance instance = instances.get(0);
    String url = "http://"+instance.getHost()+":"+instance.getPort()+"/product/"+id;
    log.info("远程请求url:{}",url);
    Product product =restTemplate.getForObject(url, Product.class);
    return product;
}
```

## 远程调用

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/0e11c738-e3ef-4575-a83d-0ca19e27d9f7.png)

负载均衡loadBalancerClient的choose函数是轮询服务端口的，与discoveryClient不同的就是ServiceInstance的获取方式不同。

```
ServiceInstance instance = loadBalancerClient.choose("service-product");
```

负载均衡的调用方式：

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/88a79c39-3bc5-4c3a-b632-e388c889c24e.png)

引入依赖后使用@Autowired注入   或使用@LoadBalance注解Rest Template的方式直接使用

```
    // 进阶 3 ：基于注解的负载均衡 
    private Product getProductFromRemoteWithLoadBalanceAnnotation(Long prod uctId){ 
 String url = "http://service-product/product/"+productId; //2 、给远程发送请求； service-product 会被动态替换 
Product product = restTemplate.getForObject(url, Product.class);
 return product; }
```

1. 负载均衡调⽤只需要传⼊服务名
2. 请求发起之前会⾃动去注册中⼼确定微服务地址
3. 如果微服务宕机，会⾃动剔除在线名单，请求将不会发过去

## 配置中心

遵循先导入优先与外部优先（在spring.config.import导入中先导入的配置优先极高,在项目配置中的配置优先级不如导入的配置）

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/7d1129ae-025d-4774-a310-5aa8c010aa02.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/37cbed29-2884-42c3-9c7d-e9a644479039.png)

若引入了依赖但未配置spring.config.import则会发生如下报错，解决方法也同下

```
No spring.config.import property has been defined

Action:

Add a spring.config.import=nacos: property to your configuration.
	If configuration is not required add spring.config.import=optional:nacos: instead.
	To disable this check, set spring.cloud.nacos.config.import-check.enabled=false.
```

以下代码是使用@RefreshScope自动更新地获取配置

```
@RefreshScope
//自动配置更新
@RestController
public class OrderController {
    @Autowired
    private  OrderService orderService;
    @Value("${order.timeout}")
    private String timeout;
    @Value("${order.auto-confirm}")
    private String autoConfirm;
    @GetMapping("/config")
    public String getConfig()
    {
        return "order.timeout:"+timeout+",order.auto-confirm:"+autoConfirm;
    }
```

也可以使用@ConfigurationProperties(prefix = "order")无感自动刷新，与实体类映射相似，只需要配置好变量名称就会自动填入，随后只需要注入对象即可，不需要写那么多**@Value**

```
@Component
@ConfigurationProperties(prefix = "order")
@Data
public class OrderProperties {

    private String timeout;

    private String autoConfirm;
}
```

```
@Autowired
OrderProperties orderProperties;
@GetMapping("/config")
public String getConfig()
{
    return "timeout: " + orderProperties.getTimeout() + ", autoConfirm: " + orderProperties.getAutoConfirm();
}
```

### NacosConfigManage

监听指定配置文件的变化，实例代码使用了**Lambda**函数简化

```
@SpringBootApplication
public class OrderMainApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderMainApplication.class, args);
    }
    @Bean
    ApplicationRunner applicationRunner(NacosConfigManager manager){
        return args -> {
            ConfigService configService = manager.getConfigService();
            //获取配置中心
            //监听指定配置中心的配置变化
            configService.addListener("service-order.properties",
                    "DEFAULT_GROUP", new Listener() {
            @Override
            public Executor getExecutor() {
                return Executors.newFixedThreadPool(4);
                //可以自定义线程池
            }

            @Override
            public void receiveConfigInfo(String configInfo) {
                //当配置中心的配置发生变化时，会触发这个方法
                System.out.println("configInfo = " + configInfo);
                System.out.println("邮件发送。。。");
            }
        });
    };
}
}

```

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/bf0d6a83-6d9a-46e8-8554-9e0b8adc69d7.png)

### 数据隔离,多环境配置

使用spring.profiles.active与—-多文档的方式实现不同环境下的配置文件加载

#### namespace决定环境,group决定微服务

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/2ec62e8f-3472-40f8-b130-1bb2db753a81.png)

&nbsp;