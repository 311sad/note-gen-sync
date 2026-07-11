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

&nbsp;