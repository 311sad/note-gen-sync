## 后端编码流程

思维导图见xmind文件

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/0e622b1a-5573-4922-904f-66c602031a5d.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/9395baa6-7d87-4bcf-8dd6-9bd057bdee3b.png)

后端的完整请求：

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/4e9fc676-ed2a-4c62-a17b-48085396429d.png)

DNS：域名系统

CDN：内容分发网络，**是由大量边缘服务器组成的分布式网络。**

&nbsp;

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/56135543-d641-45f7-aca4-ae3f652cfc12.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a2ff9b4e-ad1c-4a73-b2e8-13718b61ed15.png)

decimal是十进制精确定点小数

&nbsp;

Spring Boot为什么快？

1. 起步依赖（web starter），就是自带的依赖
2. 约定大于配置，依赖引入后自动装配
3. 内嵌Tomcat服务器，jar打包直接运行

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/e55cfe7b-9f72-494d-b58b-44d4fd2ea229.png)

DTO 数据传输对象，VO视图对象。前者是通过打包数据实现减少数据传输，比如将多个接口的入参打包一起请求。后者是返回给前端的数据，是根据前端需求设计的。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/f5b1612d-092a-4e7e-95f5-1e712c8fd38e.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a7d7b301-74e8-4c1a-b762-ba66a8f38b93.png)

网关：Nginx   Spring Cloud

作用是路由（负载均衡）、限流、日志、鉴权（通过过滤器实现）、CORS。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/44f8f058-ed39-443b-9056-ede7288e2011.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/9b162d6a-ce0f-4f6d-a22f-0f239c5f0be3.png)

JWT：header（元数据，签名算法、token类型），payload（基本字段数据，如用户id、权限等，以base64的形式），signature（前两个用签名算法配合公钥得出，在服务端用私钥验签）。为了不出现**会话过期不充分**问题（登出或封禁token依然有效，使用两小时的access token与七天的refresh token想配合）

&nbsp;

传输用TLS保证安全，后续用JWT来身份认证，存入密码用BCrypt保证安全。

网关透传就是在网关解析一次jwt得出用户id与权限等信息后，在后续的服务中直接使用，不用重复解析。是**对请求头的修改**，与后续后端校验与否无关。网关每次解析，是用**很小的本地计算成本**<span data-notegen-color="#f9fafb" style="color: #f9fafb">，换取</span>**统一的安全边界、后端的减负、以及集中化的策略控制**<span data-notegen-color="#f9fafb" style="color: #f9fafb">。</span>

RBAC 权限控制系统

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/15286e78-dc8d-4c56-a18a-96d04da8cf91.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/cfbf04cc-37c4-44f3-b1df-153c4aee2eb0.png)\

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/420ae30a-6f1e-453a-af82-1af8b97b1382.png)

分布式网关可能会有**雪崩**问题，通过sentinel组件解决，外加网关的限流、熔断、降级兜底。

中间件**消息队列MQ**，主要起到缓冲与解耦的作用，请求不需要处理完才返回已受理，而是进MQ就返回，但这也导致了**数据不一致（最终一致性，牺牲短暂不一致）**。在生产大于消费速率或者写入速度大于MQ承载能力、强一致性与低延迟要求、消费端未做幂等与限流的情况下MQ会称为瓶颈。一般工程是**入口限流 + MQ 削峰 + 消费端幂等与限流 + 下游扩容。**

常见的实现**幂等**的方式：数据库唯一约束（主键或者unique key），服务端签发token（存redis），幂等表（数据库），状态机与乐观锁。

**冒烟测试**：简单测试核心功能，判断是否有严重缺陷。  **回归测试**：修改代码后跑回归测试，主要看历史功能是否被破坏（旧功能是否还能用）

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/d4274b48-bfce-4314-9147-0a00d37b858b.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/6e43707a-1276-4c90-b2fc-fd3105b93343.png)

explain是关系型数据库分析SQL查询的执行效果的命令

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/92107807-bfb6-4a6a-b4e9-4938927ad841.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/acff8135-056a-4006-b7ca-88a4f9f35dfe.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/482c1855-aad7-47b4-9218-484914b96d52.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/95a3f64e-027b-44c5-98d8-e095c0da80c7.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a27d98d6-469e-4340-98d1-fc4884cb7808.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/0468e102-bd26-40e9-8b0c-6f5b62372dcc.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/70fc5766-2d3a-46cb-ae30-cf9ade3c5e9a.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/96711a3f-c19b-484a-a63c-822beaf54b5c.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/16a42056-c16c-4618-a686-981fa702a0c9.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/842327d4-7152-46ac-ba1b-f7fed079b931.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/beedd421-6753-4cbf-a83f-dd8dfd4d2033.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/19f06b71-052e-49c1-96c2-903f857fc392.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/4b03ce86-714f-4461-a6b5-9459bfadc3a1.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/afff48e9-a527-4753-8f7a-13793d9b28da.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/55e52eb6-3036-4aeb-9f7e-2422a13d6f12.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/48988490-0e8f-4e3d-a206-880c87c1d3a4.png)

==比较的是对象内存地址（引用），equal比较的是对象的值

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/854dcd5c-c776-40a1-9269-303d9fd944d4.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/5d8e1f4d-89df-445c-bf57-55287b0abe45.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/1cedb89a-5c8e-40d5-81de-18ee1f9ae0f7.png)