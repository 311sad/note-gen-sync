# 学前准备

## 一、Java基础语法

## 二、面向对象编程

特点：封装、继承、多态（现今可能多个抽象）

封装隐藏提供接口，保证安全性

继承实现代码复用与层级关系，减少代码重复使用，提高开发效率与代码可读性

多态提升代码的可拓展性

抽象 降低复杂性，定义规范

## 三、集合框架与泛型

![image.png](https://raw.githubusercontent.com/311sad/1/main/22a99ec8-2b73-419d-8256-32de5d3fd2ad.png?token=BBQZXCDTWVEI6XASN2NLKVTJVJQA4)

上图为java集合的框架，他们一般是通过接口的形式来实现，这种方式有一种好处：统一使用规范。这就意味着程序员只要掌握同一的方法名称就可以使用这些集合，list顺序存储，set检索较快，map为键值对存储，其各个子类也有各自的特点。

```
java.util
├── Collection（单值集合根接口）
│   ├── List（有序、可重复）
│   │   ├── ArrayList（数组实现，查询快）
│   │   ├── LinkedList（双向链表，增删快，也实现了Deque）
│   │   └── Vector（线程安全，基本不用）
│   ├── Set（无序、唯一）
│   │   ├── HashSet（基于HashMap，O(1)查找）
│   │   ├── LinkedHashSet（有序版HashSet）
│   │   └── TreeSet（红黑树实现，按自然顺序/自定义Comparator排序）
│   └── Queue / Deque（队列/双端队列）
│       ├── PriorityQueue（堆实现优先级队列）
│       └── ArrayDeque（推荐用作栈/队列）
└── Map（键值对集合，独立于Collection）
    ├── HashMap（数组+链表+红黑树，JDK8+）
    ├── LinkedHashMap（有序Map，插入/访问顺序）
    ├── TreeMap（红黑树，按key排序）
    ├── Hashtable（线程安全，过时）
    └── ConcurrentHashMap（高并发首选，JDK8+分段锁→CAS+同步块）
```

**一句话记忆**：

- 需要**顺序 + 重复** → List（ArrayList 99%场景首选）
- 需要**唯一** → Set（HashSet 普通去重，TreeSet 需要排序）
- 需要**键值对** → Map（HashMap 普通，LinkedHashMap 保持插入顺序）
- 需要**线程安全** → ConcurrentHashMap / Collections.synchronizedXXX（ Hashtable 已过时）

**必须掌握的泛型写法（集合中最常用）**


| 写法                     | 含义                  | 使用场景                        | 注意事项 / 陷阱                         |
| ---------------------- | ------------------- | --------------------------- | --------------------------------- |
| List&nbsp;&nbsp;     | 只能存 String          | 普通列表                        | —                                 |
| List<?>                | 任意类型（只读安全）          | 方法参数（不知道具体类型，只读）            | 不能 add（除 null 外）                  |
| List<? extends Number> | Number 或其子类（上界通配符）  | 只读集合（如打印、计算总和）              | 能 get 为 Number，不能 add（除 null）     |
| List<? super Integer>  | Integer 或其父类（下界通配符） | 可写集合（如添加元素）                 | 能 add Integer 及其子类，get 出来是 Object |
| List&nbsp;&nbsp;     | 泛型方法/类中的类型参数        | 自定义工具类、泛型方法，自适应使用类型，suo'y'p | —                                 |


**PECS 原则（面试高频）**：  
**Producer Extends** → 生产者用 ? extends T（只读，从集合取数据）  
**Consumer Super** → 消费者用 ? super T（只写，向集合放数据）

### 3. 必须熟练掌握的常用操作（能手写出来）

Java

```
// List 常用操作
List<String> list = new ArrayList<>();
list.add("A"); list.add("B");
list.add(1, "C");              // 指定位置插入
list.remove("A");              // 按元素移除
list.remove(0);                // 按索引移除
list.set(0, "Z");              // 修改
String first = list.get(0);
boolean has = list.contains("B");
int index = list.indexOf("C");
list.sort(Comparator.naturalOrder());   // JDK8+ 排序

// 遍历方式（4种都要会）
for (String s : list) {}                  // 增强for
Iterator<String> it = list.iterator();
while (it.hasNext()) { it.next(); }
list.forEach(System.out::println);        // Lambda
for (int i = 0; i < list.size(); i++) {}

// Set（去重）
Set<String> set = new HashSet<>();
set.add("A"); set.add("A");   // 只会存一个

// Map 常用
Map<String, Integer> map = new HashMap<>();
map.put("age", 18);
map.putIfAbsent("score", 100);         // JDK8+
Integer age = map.get("age");
Integer defaultVal = map.getOrDefault("height", 170);
map.computeIfAbsent("key", k -> computeValue(k));  // 懒加载
map.forEach((k, v) -> System.out.println(k + ":" + v));
map.keySet(); map.values(); map.entrySet();
```

## 四、optional、Lambda + Stream API

## 1.optional

**Java 中的 Optional 是 Java 8 引入的非常重要的特性，主要目的就是：**

**“把可能为 null 的值包装起来，强制你更安全、更明确地处理‘值可能不存在’的情况，尽量减少 NullPointerException“**


| 方法                    | 说明            |
| --------------------- | ------------- |
| `isPresent()`         | 判断值是否存在       |
| `get()`               | 获取值（不存在时抛异常）  |
| `orElse(T other)`     | 不存在时返回默认值     |
| `orElseGet(Supplier)` | 不存在时延迟计算默认值   |
| `orElseThrow()`       | 不存在时抛异常       |
| `ifPresent(Consumer)` | 存在时执行操作       |
| `map(Function)`       | 存在时转换值        |
| `flatMap(Function)`   | 避免嵌套 Optional |
| `filter(Predicate)`   | 条件过滤          |


```
// 1. 避免层层 null 检查
public String getCity(User user) {
    return Optional.ofNullable(user)
        .map(User::getAddress)
        .map(Address::getCity)
        .orElse("Unknown");
}

// 2. 条件执行
optionalValue.ifPresent(v -> System.out.println("值: " + v));

// 3. 异常处理
User user = findById(id)
    .orElseThrow(() -> new NotFoundException("用户不存在"));

// 4. 过滤
optional.filter(s -> s.length() > 5)
        .ifPresent(System.out::println);
```

## [2.Stream](http://2.Stream) API+Lambda

Lambda 表達式本質上是匿名函數的簡潔寫法，主要用來實作只有單一抽象方法的介面（Functional Interface）

```
// 傳統匿名類別（很囉嗦）
Comparator<Integer> cmp = new Comparator<Integer>() {
    public int compare(Integer a, Integer b) {
        return Integer.compare(a, b);
    }
};

// Lambda（超簡潔）
Comparator<Integer> cmp = (a, b) -> Integer.compare(a, b);

// 甚至更短（型別推斷 + 方法參考）
Comparator<Integer> cmp = Integer::compare;
```

&nbsp;

**Stream 是 Java 8 引入的一种对集合（Collection）或数组等数据源进行函数式处理的高级抽象接口。**

它**不是数据结构**，也不是存储数据的容器，而是**对数据的一种“视图”或“管道”**，允许你以声明式（而不是命令式）的方式对数据进行过滤、映射、排序、分组、聚合等操作。在执行一次操作（消费）后就会消失。


| 目的      | Stream 方法                                   | Lambda / 方法參考 範例                                                 | 說明                            |
| ------- | ------------------------------------------- | ---------------------------------------------------------------- | ----------------------------- |
| 過濾      | `filter()`                                  | `x -> x > 0` 或 `Objects::nonNull`                                | 保留符合條件的元素                     |
| 轉換      | `map()`                                     | `x -> x * 2` 或 `String::toUpperCase`                             | 一對一轉換                         |
| 攤平巢狀    | `flatMap()`                                 | `list -> list.stream()`                                          | 把多層集合變成單層                     |
| 排序      | `sorted()`                                  | `(a,b) -> a.compareTo(b)` 或 `Comparator.naturalOrder()`          | 需實作 Comparable 或提供 Comparator |
| 去重      | `distinct()`                                | —                                                                | 依 equals() 去重                 |
| 取前 N 個  | `limit(n)`                                  | —                                                                | 分頁常用                          |
| 跳過前 N 個 | `skip(n)`                                   | —                                                                | 分頁常用                          |
| 收集結果    | `collect()`                                 | `Collectors.toList()` / `toSet()` / `joining()` / `groupingBy()` | 終端操作                          |
| 匹配檢查    | `anyMatch()` / `allMatch()` / `noneMatch()` | `x -> x.startsWith("A")`                                         | 短路求值（找到就停）                    |
| 找第一個    | `findFirst()`                               | —                                                                | 返回 Optional                   |


stream+optional写法

```
List<String> roles = userOpt
    .stream()                                  // Optional → Stream（最多1个元素）
    .flatMap(u -> u.getRoles().stream())
    .map(Role::getName)
    .toList();
```

除了.stream()是将optional对象转化为stream对象其他都是stream方法

 [stream详细笔记](https://github.com/311sad/note-gen-sync/blob/main/stream.md) 

## 五、异常处理

异常处理的优点是可以***隐藏异常***，对异常进行降级处理，避免程序因某个异常停止运行，也可以***对原始异常进行包装***，可以优化用户的使用体验（想象一下一个软件在使用时出错并弹出一大堆看不懂的红色文字），与此同时也隐藏了业务逻辑漏洞，保证了**安全性。**

### 什么时候要抛出异常呢？   当该异常（核心业务条件不满足或程序出现不可恢复性错误）使后续操作变得无意义或不可能成功时。

#### 1.异常的层次结构

Java 中的所有异常和错误都继承自 Throwable 类。以下是异常的继承树（使用表格表示，便于理解）：


| 类/接口                                             | 描述                                                | 示例                                                                      |
| ------------------------------------------------ | ------------------------------------------------- | ----------------------------------------------------------------------- |
| **Throwable**                                    | 所有异常和错误的根类。包含 getMessage()、printStackTrace() 等方法。 | -                                                                       |
| **Error**                                        | 表示严重的系统级错误，通常不可恢复，程序不应捕获。                         | OutOfMemoryError、StackOverflowError                                     |
| **Exception**                                    | 表示可恢复的异常，分为 Checked 和 Unchecked 两种。               | -                                                                       |
| - **Checked Exception**                          | 编译时检查的异常，必须处理（捕获或声明 throws）。                      | IOException、SQLException                                                |
| - **Unchecked Exception** (RuntimeException 的子类) | 运行时异常，不需编译时处理，通常是编程错误。                            | NullPointerException、ArrayIndexOutOfBoundsException、ArithmeticException |


- **Checked Exception vs Unchecked Exception：** Checked 异常强制开发者处理（如 IO 操作），Unchecked 异常是运行时问题（如空指针），不强制处理，但建议捕获以避免程序崩溃。

2.常见异常示例

- NullPointerException：访问 null 对象。
- ArrayIndexOutOfBoundsException：数组越界。
- ClassCastException：类型转换错误。
- IOException：输入输出异常，如文件读写。
- SQLException：数据库操作异常。
- 也可以自定义异常类（自定义异常通常继承 Exception（Checked）或 RuntimeException（Unchecked）。）

3.try-with-resource

Java 的 try-with-resources 异常处理机制 是 Java 7 引入的重要特性，主要解决传统 try-catch-finally 写法中资源关闭容易遗漏或掩盖异常的问题。

 try-with-resources就是在try中进行初始化

java

```
try (FileInputStream fis = new FileInputStream("a.txt");
     BufferedInputStream bis = new BufferedInputStream(fis);
     MyResource mr = new MyResource()) {

    // 业务代码...
    throw new RuntimeException("业务异常");

} catch (Exception e) {
    // e 是业务异常
    // fis.close()、bis.close()、mr.close() 三个异常都可能被抑制
    System.out.println(e);
    for (Throwable t : e.getSuppressed()) {
        t.printStackTrace();
    }
}
```

关闭顺序：mr → bis → fis（声明的相反顺序）

try中抛出的异常为主异常，主异常会抑制关闭时发生的异常，称为被抑制的异常，用getSuppressed（）获取（try中的异常通常为业务异常较重要，所以不覆盖），若此时catch中再抛出异常则会覆盖主异常，造成主异常丢失，在需要覆盖前最好记录主异常。

&nbsp;

## 六、Maven

Maven 是一个Java 项目构建和管理工具，帮你自动下载和管理所有 jar 包 + 提供标准化的构建流程。从前要自己找并放到正确的位置，现在只要在pom.xml中输入相关信息，Maven就会自动帮你找

以下是简要概述，具体学习路线在   [Maven](https://github.com/311sad/note-gen-sync/blob/main/Maven.md) （点不开自己文件夹里找）

### 1.项目结构

构建成功后 的项目结构

> hello-maven
>
> ├── pom.xml                  ← 核心配置文件（购物清单）
>
> └── src
>
> ```
> ├── main
>
> │   └── java
>
> │       └── com
>
> │           └── myfirst
>
> │               └── [App.java](http://App.java)     ← 主程序
>
> └── test
>
>     └── java
>
>         └── com
>
>             └── myfirst
>
>                 └── [AppTest.java](http://AppTest.java)   ← 测试类
> ```

pom.xml文件

```
<project ...>
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.myfirst</groupId>          <!-- 公司/组织名 -->
  <artifactId>hello-maven</artifactId>    <!-- 项目名 -->
  <version>1.0-SNAPSHOT</version>         <!-- 版本号，SNAPSHOT=开发中 -->

  <properties>
    <maven.compiler.source>17</maven.compiler.source>  <!-- 用 Java 17 编译 -->
    <maven.compiler.target>17</maven.compiler.target>
  </properties>

  <dependencies>
    <!-- 这里放你需要的第三方库 -->
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.13.2</version>
      <scope>test</scope>   <!-- 只在测试时用，打包不带 -->
    </dependency>
  </dependencies>
</project>
```

### 2.常用命令

在 hello-maven 目录下依次执行下面命令，感受一下：


| 命令                | 作用                  | 结果文件在哪                              |
| ----------------- | ------------------- | ----------------------------------- |
| mvn clean         | 删除之前编译生成的文件         | —                                   |
| mvn compile       | 编译 main 里的 java 文件  | target/classes                      |
| mvn test          | 编译 + 运行所有测试         | —                                   |
| mvn package       | 编译 + 测试 + 打包        | target/hello-maven-1.0-SNAPSHOT.jar |
| mvn clean package | 先清空再打包（最常用组合）       | target/xxx.jar                      |
| mvn install       | 打包 + 安装到本地仓库（~/.m2） | 本地仓库可被其他项目引用                        |


第一次运行会下载很多东西（耐心等 1–5 分钟），之后就很快了。

3.添加依赖

1. 在 pom.xml 的
  &nbsp;
   里加：
  &nbsp;

XML

```
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.34</version>  <!-- 2025–2026 最新版 -->
    <scope>provided</scope>
</dependency>
```

2. 保存 → 在 IDE 里点 Maven 刷新（或命令行 mvn idea:idea / Reimport）
3. 写个带 @Data 的类试试，编译通过就说明依赖生效了！

## 七、HTTP 基础 + RESTful 风格

### 1.http基础

```
                            ++可以从**使用浏览器的开发者工具 (F12) 查看 Network 面板**开始，观察每一个真实的请求和响应。++
```

HTTP（HyperText Transfer Protocol，超文本传输协议）是互联网上应用最为广泛的一种网络协议。 它定义了**浏览器（客户端）与服务器**之间交换数据的格式和规则。

http1.0为短连接（非持久连接）（请求完直接断开，每次都要建立tcp连接），1.1为长连接（也叫 持久连接）（连接复用，客户端不用时向服务端发送Connection：close首部给服务端），http2实现多路复用（一个连接并发传输多个流）

**http与https的区别在哪？   https的安全性更高，为加密传输，需要证书**

### HTTP 的基本特点

- **请求/响应模型**：总是由客户端发起请求，服务器做出响应。
- **无状态 (Stateless)**：协议本身不保留之前交易的任何状态。 每次请求都是独立的（后来通过 Cookie 和 Session 解决了这个问题）。
- **灵活**：可以传输文本、图片、视频、JSON 等任何类型的数据（由 内容类型决定）。
- **应用层协议**：运行在 TCP/IP 协议栈之上，默认端口是 **80**（HTTPS 是 **443**）。

**常用方法**


| 方法      | 幂等？ | 安全？ | 带 body？ | 典型语义（RESTful 视角）     | 实际最常见场景         |
| ------- | --- | --- | ------- | -------------------- | --------------- |
| GET     | 是   | 是   | 通常不     | 获取资源（只读）             | 查列表、查详情、搜索      |
| POST    | 否   | 否   | 是       | 创建资源 / 提交数据 / 触发动作   | 注册、登录、上传文件、支付   |
| PUT     | 是   | 否   | 是       | 整体替换资源（全量更新）         | 更新用户全部信息        |
| PATCH   | 部分  | 否   | 是       | 局部更新资源               | 只改昵称或头像         |
| DELETE  | 是   | 否   | 很少      | 删除资源                 | 删除账号、删除订单       |
| HEAD    | 是   | 是   | 不       | 只拿响应头，不拿 body        | 检查资源是否存在、获取文件大小 |
| OPTIONS | 是   | 是   | 很少      | 询问服务器支持哪些方法（CORS 预检） | 跨域预检请求          |


### 2.HTTP 报文长什么样？（最核心！）

&nbsp;

![9cc489dbeb8a84e7d4c80d163a5299fb_720.jpg](https://raw.githubusercontent.com/311sad/1/main/8de3f219-71a7-4f54-bfb0-c2eca91914ae.jpeg?token=BBQZXCFJPM2LUOFZCAUYYGDJWFS6G)

&nbsp;

请求报文（Request）结构

请求行 →   GET /api/users?page=2 HTTP/1.1  
请求头 →   `Host: api.example.com`  
           `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)`  
           `Accept: application/json`  
           `Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`  
           `Content-Type: application/json   ← POST/PUT/PATCH 才有意义`  
           `Content-Length: 38`

请求体（可选）→  
{"name": "hard", "age": 18}  
响应报文（Response）结构

`状态行 →   HTTP/1.1 200 OK`  
`响应头 →   Date: Wed, 11 Mar 2026 09:58:00 GMT`  
           `Content-Type: application/json`  
           `Content-Length: 128`  
           `Cache-Control: max-age=3600`  
           `Set-Cookie: session=abc123; HttpOnly; Secure`

`响应体（可选）→`  
`{`  
  `"code": 0,`  
  `"data": {`  
    `"id": 1001,`  
    `"name": "hard"`  
  `}`  
`}`

### HTTP 请求的结构 (Request)

一个完整的 HTTP 请求由四部分组成：

1. **请求行 （请求线）**：包括方法、URL、协议版本。
  - 例如：'GET /index.html HTT获取 /index.html HTTP/1.1
2. **请求头（请求头）**：键值对形式，说明客户端环境、数据格式等。
  - 主持人: 目标域名。
  - 用户代理: 浏览器标识。
  - 接受: 客户端能接收的内容类型。
3. **空行**：用于分隔头部和正文。
4. **请求体 （请求身体）**：发送给服务器的数据（GET 方法通常没有，POST 方法常用于提交表单或 JSON）。

---

### HTTP 响应的结构 (Response)

1. **状态行 （状态线）**：协议版本、状态码、状态描述。
  - 例如：HTTP/1.1 200 OK
2. **响应头（响应头）**：服务器信息、缓存控制、Cookie 设置等。
  - 内容类型: 返回的数据类型（如 ,文本/HTMLapplication/json）。
  - 套装饼干: 告诉浏览器保存 Cookie。
3. **空行**：分隔符。
4. **响应体（响应体）**：服务器返回的实际数据（HTML 源码、图片二进制流、JSON 等）。

### 3.状态码

2xx成功  3xx重定向   4xx客户端错误  5xx服务端错误


| 类别     | 码   | 含义                    | 你最可能遇到的场景                  |
| ------ | --- | --------------------- | -------------------------- |
| 2xx    | 200 | OK                    | GET/POST 成功                |
| &nbsp; | 201 | Created               | POST 创建资源成功（常带 Location 头） |
| &nbsp; | 204 | No Content            | DELETE/PUT 成功，不返回 body     |
| 3xx    | 301 | Moved Permanently     | 永久重定向（SEO 友好）              |
| &nbsp; | 304 | Not Modified          | 缓存有效，浏览器直接用本地缓存            |
| 4xx    | 400 | Bad Request           | 参数错误、JSON 格式错              |
| &nbsp; | 401 | Unauthorized          | 未登录 / Token 过期             |
| &nbsp; | 403 | Forbidden             | 登录了但没权限                    |
| &nbsp; | 404 | Not Found             | 资源不存在                      |
| &nbsp; | 429 | Too Many Requests     | 触发限流                       |
| 5xx    | 500 | Internal Server Error | 服务器代码崩了                    |
| &nbsp; | 502 | Bad Gateway           | 网关/负载均衡器问题                 |
| &nbsp; | 503 | Service Unavailable   | 服务器维护或过载                   |


### 4.无状态问题的解决方案：Cookie 与 Session

由于 HTTP 是无状态的，为了让服务器“记住”用户，引入了：

1. **饼干**：服务器发给客户端的小数据，客户端存放在本地，下次请求时带上。
2. **会议**：服务器端保存的用户会话记录。
3. **Token (如 JWT)**：现代 Web 开发常用的身份校验方式，更适合移动端和跨域场景。

由于http请求是无状态的，其实现服务器的负载均衡就变得容易


| &nbsp;                 | &nbsp;      | &nbsp;     | &nbsp;   | &nbsp;     |
| ---------------------- | ----------- | ---------- | -------- | ---------- |
| **方案**                 | **状态存储在哪里** | **负载均衡效果** | **可扩展性** | **复杂度**    |
| **会话保持 (Sticky)**      | 单台服务器内存     | 一般         | 差        | 低          |
| **Session 共享 (Redis)** | 中央缓存        | 优秀         | 优秀       | 中          |
| **客户端 Token (JWT)**    | 客户端自己       | 极佳         | 极佳       | 中（涉及加密/安全） |


回话保持是同一台客户端一直发送给同一台服务器，这会导致请求堆积，如果该服务器宕机，会使其中的session消失

session共享是通过一个公共的缓存（Redis）实现，将session储存在其中由服务器在需要时访问

JWT是用户登录后，服务器生成一个加密的 Token（包含用户 ID、过期时间等信息）发给客户端。客户端之后的每次请求都在 Header 中带上这个 Token。服务器通过**算法验证**（不需要查数据库或缓存）Token 的合法性。

### 5.RESTful api

（1）概念：**RESTful API** 是目前互联网构建后端服务最主流的架构风格。它的全称是 **REpresentational State Transfer**（表述性状态转移）。

RE：指的是各类资源，有多种不同的展现形式，比如xml，html，JSON。一般使用英文小写名词复数表示其URI（统一标识符），有时候为了方便管理可以在前方添加版本

S：http传输是无状态的

## **重点为两个核心与六个约束：**

**两个核心：资源表示性和状态传输      六个约束：客户端服务端分离（互不干扰）、统一接口（统一规范，便于理解）、无状态（每次请求都是独立的，服务端不保存，必要信息都在请求中）、缓存（可选，缓存重复性内容与客户端减轻服务端压力）、分层系统（传输目标服务器不一定为最终服务器）、按需代码(服务端返回时可选择性地带上可执行代码)**

&nbsp;

GET /users/123/posts/456   规范为使用名词小写复数＋分层(每层都用)，不用动词，用-连字符过滤、排序与分页 (Query Parameters)

对于列表接口，不要把过滤条件写在路径里，而应使用查询参数：

- **过滤**：GET /users?gender=male
- **排序**：GET /users?sort=age,desc
- **分页**：GET /users?page=2&size=20

# REST的优点：规范统一，方便理解，节省解释沟通成本，提高开发效率

还有其他的接口命名规范

### 总结对比：该选哪一个？


|              |          |                |            |            |          |
| ------------ | -------- | -------------- | ---------- | ---------- | -------- |
| **规范**       | **通信方式** | **数据格式**       | **优点**     | **缺点**     | **场景**   |
| **RESTful**  | 请求/响应    | JSON/XML       | 标准化、简单、易缓存 | 容易产生冗余数据   | Web 通用接口 |
| **GraphQL**  | 请求/响应    | JSON           | 按需取值、效率高   | 学习曲线陡、缓存复杂 | 复杂前端、App |
| **gRPC**     | 请求/响应/流  | Protobuf (二进制) | 性能极强、类型安全  | 浏览器支持弱、不可读 | 微服务内部通信  |
| **SOAP**     | 请求/响应    | XML            | 极其严谨、支持事务  | 沉重、解析慢、难开发 | 金融、遗留系统  |
| **Webhooks** | 异步推送     | JSON/XML       | 实时、省资源     | 调试难、需外网 IP | 异步通知、自动化 |


&nbsp;

&nbsp;

&nbsp;

---

# springboot简介

Spring Boot是一个构建在Spring框架顶部的项目。它提供了一种简便，快捷的方式来设置，配置和运行基于Web的简单应用程序。它用于创建独立的基于Spring的应用程序，因为它需要最少的Spring配置，因此可以运行。

## Spring Boot的优点

它创建**独立 Spring应用程序**，这些应用程序可以使用Java -jar 启动。  
借助不同的嵌入式 HTTP服务器(例如 Tomcat，Jetty 等)，它可以轻松测试Web应用程序。我们不需要部署WAR文件。  
它提供了有用的' starter 'POM，以简化我们的Maven配置。  
它提供了production-ready功能，例如metrics, health checks和externalized configuration.。  
**不需要 XML 配置。**  
它提供了一个用于开发和测试Spring Boot应用程序的 CLI 工具。  
它提供了许多插件。  
它还最大限度地减少了编写多个样板代码(必须在几乎没有任何改动的情况下将其包含在许多地方)，XML配置和注释的情况。  
它提高生产力并减少开发时间。

简单来说，springboot框架提供了一个现成的应用程序编写框架，可以避免程序员进行重复的代码编写与环境配置，同时它具有完善的体系，多样的插件与测试工具。	此外，Spring Boot 还内置了内嵌的Tomcat、Jetty等Web服务器，使得开发者可以更加专注于业务逻辑的实现。

## Spring Boot的限制

Spring Boot可以使用应用程序中不会使用的**依赖项**。这些依赖性增加了应用程序的大小。

**依赖项**指的是在项目构建过程中所引入的第三方库或框架。

Spring Boot 作为后端开发框架时，功能强大且使用便捷，主要利用了以下方面：

- 简化的配置和依赖管理。
- 内嵌的 Web 服务器（如 Tomcat）。
- 自动化的配置和启动流程。
- 丰富的插件和 starter 依赖项。
- 对 RESTful API、数据库、安全、日志、测试等后端开发常用功能的支持

## SpringBoot的体系结构

![Spring Boot Architecture](https://www.cainiaojc.com/static/upload/210423/1633000.png)

**展示层:** 表示层负责处理HTTP请求，将JSON参数转换为对象，并对请求进行身份验证并将其传输到业务层。简而言之，它由**视图**即前端部分组成。

**业务层:** 业务层处理所有**业务逻辑** >。它由服务类组成，并使用数据访问层提供的服务。它还执行**授权**和**验证**。

**持久层:** 持久层包含所有**存储逻辑**，并将业务对象与数据库行进行相互转换。

**数据库层:** 在数据库层中， **CRUD** (创建，检索，更新，删除）

## **Spring Initializr**

&nbsp;

**Spring Initializr是Spring guan官方提供的jvm项目脚手架工具，可以一键生成规范的Spring Boot项目框架，**它提供了用于创建基于JVM的项目的可扩展API。