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

&nbsp;