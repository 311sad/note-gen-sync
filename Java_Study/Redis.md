Redis是基于内存的键值对存储系统，会通过定时快照或日志操作记录存储备份于磁盘

特点是：性能强大（基于内存），可持久性（磁盘备份），支持存储多种数据结构（键值对中的值可以存多种类型数据string，list，set，zset，hashset），灵活的数据过期策略

Redis主要包含5种基础数据类型（String、List、Hash、Set、ZSet）以及几种高级数据结构。熟练掌握这些结构的特性与常用命令，是构建高性能缓存、实现分布式锁、排行榜等典型后端业务场景的核心基础。

为了便于您查阅与对比，我将为您分类梳理这些核心命令，并辅以形象易懂的比喻来解释每种数据结构的底层逻辑。最后，我们还会拓展一些在实际生产环境中极其容易触发的性能隐患及应对策略。

---

### 1. String（字符串）

**💡 形象比喻**：就像一个**万能的“单格储物箱”**。你可以在里面放简单的文本（比如 "Hello"）、数字（比如点赞数 100），甚至可以把整个复杂的 Java 对象序列化成 JSON 字符串塞进去。

这是最基础的键值对类型，常用于常规缓存、计数器、分布式锁等。


|                               |                                       |           |
| ----------------------------- | ------------------------------------- | --------- |
| **命令**                        | **作用与描述**                             | **时间复杂度** |
| **SET** `key value`           | 存入一个字符串键值对。                           | $O(1)$    |
| **GET** `key`                 | 获取指定 key 的值。                          | $O(1)$    |
| **SETEX** `key seconds value` | 存入键值对，并同时设置过期时间（秒）。常用于验证码、Session 缓存。 | $O(1)$    |
| **SETNX** `key value`         | 仅当 key 不存在时才存入。**核心应用：实现简单的分布式锁。**    | $O(1)$    |
| **INCR** / **DECR** `key`     | 将 key 存储的数字值加 1 / 减 1。常用于文章阅读量、点赞数统计。 | $O(1)$    |


### 2. Hash（哈希）

**💡 形象比喻**：就像一个**“带抽屉的文件柜”**。在代码层面，它非常类似于 `Map<String, Map<String, Object>>`。当需要存储一个对象（如用户信息：姓名、年龄、邮箱），且经常需要局部修改其中某一个字段时，Hash 是最佳选择。


|                                |                                    |           |
| ------------------------------ | ---------------------------------- | --------- |
| **命令**                         | **作用与描述**                          | **时间复杂度** |
| **HSET** `key field value`     | 为指定哈希表中的字段（field）赋值。               | $O(1)$    |
| **HGET** `key field`           | 获取哈希表中指定字段的值。                      | $O(1)$    |
| **HMSET** `key f1 v1 f2 v2`    | 批量设置哈希表中的多个字段。（较新版本可直接用 `HSET` 替代） | $O(N)$    |
| **HGETALL** `key`              | 获取哈希表中所有的字段和值。                     | $O(N)$    |
| **HDEL** `key field1 [field2]` | 删除哈希表中的一个或多个字段。                    | $O(N)$    |


### 3. List（列表）

**💡 形象比喻**：就像一根**“两头通的管子”**（底层是双向链表）。你可以从左边塞入物品，也可以从右边取出来。它保证了元素插入的顺序。非常适合用来实现简单的消息队列、最新动态时间线（Timeline）等功能。


|                                     |                                  |           |
| ----------------------------------- | -------------------------------- | --------- |
| **命令**                              | **作用与描述**                        | **时间复杂度** |
| **LPUSH** / **RPUSH** `key v1 v2`   | 从列表的左侧（表头）/ 右侧（表尾）插入一个或多个元素。     | $O(1)$    |
| **LPOP** / **RPOP** `key`           | 移除并返回列表的左侧 / 右侧第一个元素。            | $O(1)$    |
| **LRANGE** `key start stop`         | 获取列表指定范围内的元素（`0 -1` 代表获取全部）。     | $O(S)$    |
| **BLPOP** / **BRPOP** `key timeout` | 阻塞式弹出元素。如果列表为空，客户端会被阻塞直到有新元素或超时。 | $O(1)$    |


### 4. Set（集合）

**💡 形象比喻**：就像一个**“严查身份证的布袋”。里面存放的物品完全无序，但绝对不允许重复**。它天生支持数学上的交集、并集操作，非常适合做用户标签（Tags）、抽奖系统去重、社交平台计算“共同好友”。


|                                |                                       |                 |
| ------------------------------ | ------------------------------------- | --------------- |
| **命令**                         | **作用与描述**                             | **时间复杂度**       |
| **SADD** `key member1 member2` | 向集合中添加一个或多个成员，自动去重。                   | $O(1)$          |
| **SMEMBERS** `key`             | 返回集合中的所有成员。                           | $O(N)$          |
| **SISMEMBER** `key member`     | 判断 member 元素是否是集合的成员（类似于 `contains`）。 | $O(1)$          |
| **SINTER** `k1 k2`             | 求多个集合的**交集**（例如求共同关注）。                | $O(M \times K)$ |
| **SUNION** `k1 k2`             | 求多个集合的**并集**。                         | $O(N)$          |


### 5. ZSet / Sorted Set（有序集合）

**💡 形象比喻**：就像一个**“附带分数的成绩榜单”**。它在 Set 不重复的基础上，给每个元素强行绑定了一个分数（Score）。Redis 会根据这个分数自动对元素进行升序/降序排列。这是实现各类热搜榜、游戏积分排行榜的终极武器。


|                                          |                           |                 |
| ---------------------------------------- | ------------------------- | --------------- |
| **命令**                                   | **作用与描述**                 | **时间复杂度**       |
| **ZADD** `key score1 m1 score2 m2`       | 向有序集合添加成员，或更新已存在成员的分数。    | $O(\log N)$     |
| **ZRANGE** `key start stop [WITHSCORES]` | 按分数**从小到大**返回指定区间的成员。     | $O(\log N + M)$ |
| **ZREVRANGE** `key start stop`           | 按分数**从大到小**返回（常用于排行榜前十名）。 | $O(\log N + M)$ |
| **ZSCORE** `key member`                  | 获取某个特定成员的分数。              | $O(1)$          |
| **ZRANK** / **ZREVRANK** `key member`    | 获取某成员的排名（从小到大排 / 从大到小排）。  | $O(\log N)$     |


```markdown
zrange key start stop [byscore] [rev] [limit offset count] [withscores
```

- start/stop：用于指定查询区间，但是在不同模式下，其代表的含义也不相同
 - 默认模式下，`start~stop`表示的是名次区间，且该区间为闭区间。名次从0开始，且可为负数，-1表示倒数第一，-2表示倒数第二，以此类推。
 - byscore模式下（声明了byscore参数），则`start~stop`表示的就是分数区间，该区间默认仍为闭区间。在该模式下，可以在`start`或`stop`前增加`(`来表示开区间，例如`(1 (5`，表示的就是`(1,5)`这个开区间。除此之外，还可以使用`-inf`和`+inf`表示负无穷和正无穷。
  - byscore：用于切换到分数模式
  - rev：表示降序排序。在byscore模式下使用rev参数需要注意查询区间，start应大于stop。
  - limit：该选项只用于byscore模式，作用和sql语句中的limit一致
  - withscores：用于打印分数

---

### ⚠️ 延伸探讨：生产环境中的隐患与规范

在后端高并发开发中，单纯知道命令怎么敲是不够的，我们需要警惕以下问题以及采取的解决方案：

1. **BigKey（大键）问题**
  - **产生原因**：当一个 Hash 或 Set 中存放了数万甚至数百万个元素，或者一个 String 类型的值达到了数 MB。由于 Redis 是单线程处理命令的，对 BigKey 执行 `HGETALL` 或 `SMEMBERS` 这样的 $O(N)$ 命令时，会导致线程严重阻塞，后续所有请求排队等待，引发超时甚至雪崩。
  - **解决方案**：业务设计上进行拆分（将一个大的 Hash 拆分为多个小 Hash）。查询时，坚决避免使用 `KEYS *`、`HGETALL`、`SMEMBERS`，而是使用渐进式遍历命令：`SCAN`、`HSCAN`、`SSCAN`。
2. **缓存穿透与工具选择**
  - **产生原因**：大量请求查询一个数据库和缓存中都不存在的数据。
  - **拓展知识点**：除了上述基础类型，Redis 还提供了 **Bitmaps（位图）**。我们可以利用它构建**布隆过滤器（Bloom Filter）**，用极小的内存开销，以 $O(1)$ 的速度快速判断一个 key 是否存在，从而将非法的穿透请求拦截在数据库之前。

最后总结来说：Redis 的命令虽然繁多，但其核心设计思想始终围绕着“在内存中用最合适的数据结构做最高效的操作”展开。在实际系统开发中，恰当的数据类型选型不仅能极大简化诸如排行榜、分布式锁等复杂业务逻辑的代码量，更是保障微服务高并发性能的关键；而时刻关注时间复杂度和规避大键（BigKey），则是从“会用”走向“用好”的必经之路。

# 在Spring中的使用

Spring Data Redis概述

**Spring Data Redis** 是Spring大家族中的一个子项目，主要用于Spring程序和Redis的交互。它基于的Redis Java客户端（[Jedis](https://github.com/redis/jedis)和[Lettuce](https://lettuce.io/)）做了抽象，提供了一个统一的编程模型，使得Spring程序与Redis的交互变得十分简单。

**Spring Data Redis** 中有一个十分重要的类——`RedisTemplate`，它封装了与Redis进行的交互的各种方法，我们主要用使用它与Redis进行交互。

1. **创建SpringBoot项目**
2. **引入Maven依赖**
  Spring Boot提供了对Spring Data Redis的支持，在Spring Boot项目中可以直接引入`spring-boot-starter-data-redis`来完成Spring Data Redis的自动配置，具体依赖如下
3. **配置application.yml文件**
  在`application.yml`文件中增加如下参数
4. **RedisTemplate使用**
  由于`spring-boot-starter-data-redis`中提供了`RedisTemplate`的自动配置，所以我们可以将`RedisTemplate`注入自己的类中，如下边的案例所示
   根据Redis的数据类型，RedisTemplate对各种交互方法做了分组，以下是常用的几个分组

  | 分组                            | 说明            |
  | ----------------------------- | ------------- |
  | `redisTemplate.opsForValue()` | 操作string类型的方法 |
  | `redisTemplate.opsForList()`  | 操作list类型的方法   |
  | `redisTemplate.opsForSet()`   | 操作set类型的方法    |
  | `redisTemplate.opsForHash()`  | 操作hash类型的方法   |
  | `redisTemplate.opsForZSet()`  | 操作zset类型的方法   |
  | `redisTemplate`               | 通用方法          |

   下面简单测试几个简单的方法
5. **序列化问题**
  - **问题演示**
    - **问题一**
      使用RedisTemplate向Redis中增加一个键值对
      ```java
      redisTemplate.opsForValue().set("key2","value2");
      ```
      使用RedisTemplate查询key2所对应的value，有结果
      ```java
      redisTemplate.opsForValue().get("key2");
      ```
      使用命令行客户端查询key2所对应的value，无结果
      ```
      get key2
      ```
    - **问题二**
      在图形化客户端或者命令行客户端观察key2，显示异常
      RedisInsight中的key2显示如下
      ![](images/RedisInsight-Key显示异常.png)
      命令行客户端中的key2显示如下
      ![](images/CLI-Key显示异常.png)
  - **问题说明**
    上述问题的根本原因是，Redis中的key和value均是以二进制的形式存储的，因此客户端输入的key和value都会经过序列化之后才发往Redis服务端。而RedisTemplate所使用序列化方式和命令行客户端采用序列化方式不相同，进而导致序列化之后的二进制数据不同，所以才会导致上述的现象。
    ![](images/Redis序列化问题.drawio.png)
6. **StringRedisTemplate使用**
  为解决上述问题，可使用`StringRedisTemplate`代替`RedisTemplate`，因为`StringRedisTemplate`使用的序列化器和命令行所使用的序列化器是相同的。
   `spring-boot-starter-data-redis`同样提供了`StringRedisTemplate`的自动配置，因此我们也可以直接将其注入到自己的类中。实例代码如下

&nbsp;