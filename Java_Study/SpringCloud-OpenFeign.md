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