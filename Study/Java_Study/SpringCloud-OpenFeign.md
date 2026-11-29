# 概括

### 编写OpenFeign远程调用客户端（业务API与第三方服务API）

### OpenFeign的配置：连接超时，读取超时，拦截器，日志，重传等

## 日志功能（配置+Bean）

### 拦截器：拦截器的编写需继承RequestInterceptor重写其中的apply(RequestTemplate requestTemplate)方法

###        将拦截器注册为组件整个容器共有 或 在openfeign配置中声明拦截器的引用   

### 重传：注册Bean

### Falback：继承一个远程调用客户端，重写其方法并注册为一个组件，在配置中开启sentinel服务熔断，在feignClient中设置fallback参数为继承的类

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/171d5b84-c446-4f1f-b6b7-8cec036dc856.png)

分为声明式与编程式的方式,编程式在前文使用Nacos进行远程调用时使用过了(配合负载均衡的远程调用).

## 使用方式

使用@EnableFeignClient注释启动类

然后创建一个@FeignClientAPI端口对象用来调用自定义的远程方法

此处的@GetMapping代表着发送,而不是接收

```
@FeignClient(value = "service-product")
public interface ProductFeignClient {
    @GetMapping("/product/{id}")
    public Product getProductById(@PathVariable("id") Long id);
}
```

```java
Product product = productFeignClient.getProductById(productId);
```

### 使用场景

1. 业务API，自己的微服务的注册中心中的地址，直接复制Controller业务函数的签名
2. 第三方API，自定义URL，按照第三方调用规则调用第三方服务

### 进阶用法：日志

先在配置文件中打开日志

```
logging: 
    level: 
        com.atguigu.order.feign: debug
```

然后在任意个配置类中添加配置组件

```
@Bean
Logger.Level feignLoggerLevel() {
return Logger.Level.FULL;
}
```

### 进阶用法：超时控制

防止服务雪崩（当一个服务卡住时，整个服务链都卡住）

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/e096772e-2a04-4718-b9e0-671f6e9b39cc.png)

连接超时指的是建立连接的限定时间，默认为10s

读取超时指的是处理业务的限定时间，默认为60s

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a9802b48-c0cd-46ba-93ef-be8e8e5ba433.png)

可以在getProductById中使用TimeUnit.SECONDS.sleep(100)来模拟商品获取服务超时的场景.

### 超时控制配置

feignname指的是客户端的名字，一般是value的值。也可以是default，这样当name不匹配时，就使用默认的配置

配置属性的优先级高于Bean配置属性

#### 可以使用ctrl+左键点击config查看其他的配置属性

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/88275ce9-4dcd-44e7-9019-fd861effe44f.png)

#### 官方说明这些属性一般默认不提供，但是会查找，也就是说，可以自行创建以下Bean，然后OpenFeign会自行查并使用它。就与前文的日志配置相同

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/540531c2-85f0-42f2-85ac-7052e40f6508.png)

如设置Retryer重试器

与日志相同，先自定义地创建一个Retryer的Bean，可以看到Retryer提供了多态的Default接口，供我们选择重试的参数

```
@Bean
Retryer feignRetryer() {
    return new Retryer.Default(100, 1000, 5);
}
```

```
public Default() {
    this(100L, TimeUnit.SECONDS.toMillis(1L), 5);
}

public Default(long period, long maxPeriod, int maxAttempts) {
    this.period = period;
    this.maxPeriod = maxPeriod;
    this.maxAttempts = maxAttempts;
    this.attempt = 1;
}
```

### 拦截器

类似AOP

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/c8871264-9756-415e-b1b8-4735ab18daf4.png)

#### 使用方式

先实现RequestIntercepter接口

```
//拦截器
//@Component
public class XTokenRequestIntercepter implements RequestInterceptor{
    @Override
    public void apply(RequestTemplate requestTemplate) {
        System.out.println("feign拦截器执行了。。。");
        requestTemplate.header("X-Token", "123456");
    }

}
```

在配置文件中（上述的config）中修改requestIntercepter的值中添加实现的Intercepter全限定名

```
spring:
  application:
    name: service-order
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
    openfeign:
      client:
        config:
            default:
                connect-timeout: 5000
                read-timeout: 5000
            service-product:
                logger-level: full
                connect-timeout: 5000
                read-timeout: 5000
                request-interceptors:
                  - com.atguigu.order.intercepter.XTokenRequestIntercepter
                retryer: feign.Retryer.Default
  config:
    import: nacos:aservice-order.properties
server:
  port: 8080
```

或者可以使用@Component注解，让Spring容器自行根据配置找到拦截器

前者只对该openfeign客户端游侠，后者被注册为组件，对所有都有效

## Fallback

兜底返回机制，作用是让业务可以继续进行下去，以及让用户有更好的使用体验，而不是一直看到报错

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/781cd7aa-9e83-4f18-831e-eb539e6085a6.png). 使用方法

先继承一个FeignClient（如：ProductFeignClient），去实现其中的远程调用方法，作为兜底返回函数，注意要注册为组件，才能被SpringCloud发现，并注入到FeignClient中

```
@Component
public class ProductFeignClientFallback implements ProductFeignClient {
    @Override
    public Product getProductById(Long id) {
        System.out.println("服务降级了。。。");
        Product product = new Product();
        product.setId(id);
        product.setName("Fallback " + id);
        product.setPrice(new java.math.BigDecimal("99.99"));
        product.setNum(100);
        return product;

    }
}
```

再在对应的Client中，声明fallback属性即可。测试demo时需要把重试服务关闭，否则失败后会一直重试，直到重试结束。

```

@FeignClient(value = "service-product",fallback = ProductFeignClientFallback.class)
public interface ProductFeignClient {
    @GetMapping("/product/{id}")
    public Product getProductById(@PathVariable("id") Long id);
}
```

不过现在只会返回错误信息，如果需要真正使用兜底函数则需要配合Sentinel

导入Sentinel依赖

```
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

在yaml文件中打开sentinel服务熔断功能

```
feign:
  sentinel:
    enabled: true

```

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/3934f469-e4c3-4485-aab0-9e8a126980f2.png)