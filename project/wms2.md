# 主要功能

## 1.增

点击添加按钮编辑表单实现用户增加

## 2.删

删除用户：根据可视化页面删除对应用户

### 改进：

要不要实现根据用户其他信息删除的功能？

答：没必要，只要实现筛选功能即可，但是可以实现**多选删除等批量操作**

## 3.查询

### 4.改

### 5.登录功能

- [x] 注册
- [ ] 检验账号唯一性

登录路由实现登录页面的跳转与保护

登录页面的表单提交，若登录成功则使用localStorage对象储存用户及其信息并跳转到首页，登录失败则返回登录失败

并在退出登录时删除登录状态

#### 改进1：我想使登录界面单独一个界面显示

使用子路由，将原本的App.vue清空,并布置一个舞台

```
<template>
  <router-view></router-view>
</template>
```

根据原本的路由跳转,一定会跳到登录界面.登录后在默认跳转到设置好的主页面,此时就需要设置子路由,否则路由跳转就会以App.vue的主路由为舞台,跳转后不会显示侧边栏

```
const routes = [
  {
    path: '/login', // 登录页还在总舞台，不受影响
    name: 'Login',
    component: Login
  },
  {
    path: '/',
    name: 'Layout',
    component: Layout, // 访问主界面时，先加载带有侧边栏的套房
    redirect: '/dashboard', // 一进来默认显示仪表盘
    // 重点！children 里面的页面，都会被塞进 Layout.vue 的小舞台里
    children: [
      {
        path: 'dashboard', 
        name: 'Dashboard',
        component: Dashboard
      },
      {
        path: 'users',
        name: 'Users',
        component: Users
      }
    ]
  }
]
```

### 6.注册

使用与新增与更新数据相同的对话框<el-dialog与表单el-form,大体相同,使用后端的SaveorModuser()api接口

- [ ] ++用户与管理员界面是否不应该有新增选项++

## 7.找回密码、验证码的发送与校验、重置密码

- [ ] 输入框输入后可以进行去除空格的处理
- [x] 取消按钮绑定重置按钮的loading,取消的同时会停止重置进程与重置对话框

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/41466210-8bb2-444d-9f12-e30db72c272e.png)

使用el-steps,创建一个有可视化进度条的表单对话框,获取用户名及手机号或邮箱,在**后端判断符合后发送验证码**,点击”发送验证码”后会进行倒计时,结束前无法再次点击,最后再重置密码(在前端实现密码的二次输入一致判断)

倒计时:

```
// 开启倒计时
  countdown.value = 60
  const timer = setInterval(() => {
    countdown.value--
    if (countdown.value <= 0) {
      clearInterval(timer)
    }
  }, 1000)
}
const timerId = setInterval(callback, delay, arg1, arg2, ...)
参数说明：
callback: 要执行的函数
delay: 每次执行的间隔时间（毫秒）
arg1, arg2, ...: 可选，传递给回调函数的参数
返回值: 定时器 ID，用于清除定时器
```

Redis需先下载对应操作系统的服务端然后再配置依赖dependency和项目配置application.properties.

由于Redis不支持window系统,所以安装方式有点麻烦,可以上github找或者按网上的文档安装

> # Redis 配置
>
> ```
> <dependency>
>     <groupId>org.springframework.boot</groupId>
>     <artifactId>spring-boot-starter-mail</artifactId>
> </dependency>
> <dependency>
>     <groupId>org.springframework.boot</groupId>
>     <artifactId>spring-boot-starter-data-redis</artifactId>
> </dependency>
> ```
>
> spring.data.redis.host=localhost
> spring.data.redis.port=6379
> spring.data.redis.password=
> spring.data.redis.database=0
> spring.data.redis.timeout=3000ms

**发送验证码:**

需要使用到Redis，业务逻辑是：

1. 检查发送频率，一段时间不能发，防止刷验证码
2. 随机生成6为随机数验证码
3. 存入Redis中，设置验证码有效期
4. 调用第三方平台发送（短信与邮箱（STMP）使用的协议不同，所以发送的方式也不同）

短信：

```

```

@Service
public class SmsService {

```
@Autowired
private StringRedisTemplate redisTemplate; // 你的临时小账本

public boolean sendSmsCode(String phone) {
    String redisKey = "sms_code:" + phone;
    
    // 检查发送频率（防止被恶意刷短信费）
    Long expireTime = redisTemplate.getExpire(redisKey);
    if (expireTime != null && expireTime > 4 * 60) {
        throw new RuntimeException("操作过于频繁，请稍后再试");
    }

    // 生成6位随机验证码
    String code = String.valueOf((int)((Math.random() * 9 + 1) * 100000));

    // 存入小账本，设置5分钟有效期
    redisTemplate.opsForValue().set(redisKey, code, 5, TimeUnit.MINUTES);

    // 调用第三方平台发短信（伪代码，具体视云厂商SDK而定）
    boolean isSendSuccess = ThirdPartySmsUtil.send(phone, code);
    
    if (!isSendSuccess) {
        redisTemplate.delete(redisKey); // 发送失败则把账本记录擦除
        return false;
    }
    return true;
}
```

}

邮箱：

@Service
public class VerifyCodeService {

```
@Autowired
private StringRedisTemplate redisTemplate; // 小黑板

@Autowired
private JavaMailSender mailSender; // 快递员

// 发件人邮箱（通常配置在 application.yml 中）
@Value("${spring.mail.username}")
private String fromEmail;

public boolean sendEmailCode(String targetEmail) {
    // 1. 规则校验：防止恶意刷验证码 (例如检查 Redis 中是否刚发过)
    String redisKey = "verify_code:" + targetEmail;
    Long expireTime = redisTemplate.getExpire(redisKey);
    // 如果过期时间大于 4 分钟 (假设总共设置5分钟，说明1分钟内发过)
    if (expireTime != null && expireTime > 4 * 60) {
        throw new RuntimeException("发送太频繁，请稍后再试");
    }

    // 2. 生成随机的6位验证码
    String code = String.valueOf((int)((Math.random() * 9 + 1) * 100000));

    // 3. 安全存储：存入 Redis，并设置 5 分钟过期
    redisTemplate.opsForValue().set(redisKey, code, 5, TimeUnit.MINUTES);

    // 4. 执行发送邮件
    try {
        SimpleMailMessage message = new SimpleMailMessage();
        message.setFrom(fromEmail);
        message.setTo(targetEmail);
        message.setSubject("您的注册/登录验证码");
        message.setText("您的验证码为：" + code + "，请在5分钟内使用。打死也不要告诉别人哦！");
        
        mailSender.send(message);
        return true;
    } catch (Exception e) {
        // 如果邮件发送失败，为了防止用户无法再次获取，应该把刚才存的 Redis 删掉
        redisTemplate.delete(redisKey);
        e.printStackTrace();
        return false;
    }
}
```

}

**校验验证码：**

**从前端获取验证码及手机号，可以做一些逻辑判断,如判空,然后在Redis中翻找记录核对，验证成功后要把记录擦除，防止同一个验证码被多次使用**

```
@RestController
public class UserController {

    @Autowired
    private StringRedisTemplate redisTemplate;
    
    @Autowired
    private UserService userService;

    @PostMapping("/verifyAndSave")
    public boolean verifyAndSave(@RequestBody QueryPageParam query) {
        HashMap<String, Object> param = query.getParam();
        User user = query.getUser();
        
        // 从杂物箱(param)中拿到手机号和前端传来的验证码
        String phone = (String) param.get("phone");
        String inputCode = (String) param.get("code");

        if (phone == null || inputCode == null) {
            throw new RuntimeException("手机号或验证码不能为空");
        }

        // 翻开小账本找记录
        String redisKey = "sms_code:" + phone;
        String savedCode = redisTemplate.opsForValue().get(redisKey);

        // 核对口令
        if (savedCode == null || !savedCode.equals(inputCode)) {
            throw new RuntimeException("验证码错误或已过期");
        }

        // 验证成功！重要：立刻把账本上的记录擦除，防止同一个验证码被使用多次
        redisTemplate.delete(redisKey);

        // 执行正常的业务逻辑，比如保存用户数据
        return userService.saveOrUpdate(user);
    }
}
```

重置密码：使用LambdaQueryWrapper查找姓名匹配对象再修改密码再更新

```
public boolean handleResetPassword(String no, String newPassword) {
    LambdaQueryWrapper<User> lambdaQueryWrapper = new LambdaQueryWrapper<>();
    lambdaQueryWrapper.eq(User::getNo, no);
    User user = this.getOne(lambdaQueryWrapper);

        user.setPassword(newPassword);
         this.updateById(user);
         return true;


}
```

#### 问题:

1.后端返回验证码时返回的是String,但到前端的data中就是int.

答:这可能是**JSON 解析的“脱壳”效应**：如果返回的数据格式未被严格约束为带有引号的字符串，纯数字会被自动识别为数值

**2.后端从Redis中取值返回空指针问题**

> java.lang.RuntimeException: 验证码已过期或尚未发送，请重新获取

存入与取出时使用的RedisTemplate类型不一致

> 你在 [UserServiceImpl.java](http://UserServiceImpl.java) 中注入的是 StringRedisTemplate，而在 [UserController.java](http://UserController.java) 中注入的是 RedisTemplate（未指定泛型）。

Redis Key 拼接不一致,   Redis配置/连接问题,验证码过期,如果用 RedisTemplate<Object, Object> 存储，默认会用 JDK 序列化，导致用 StringRedisTemplate 查找时查不到。

3.重置密码时显示400

答:这是一个Spring Boot后端参数缺失错误

**前端get请求参数是(URL,查询参数)**

**post(URL,data,查询参数)**

## 1.新增与更新数据

一般用同一个对话框，对话框用dialogVisible判断是否开启使用表单接收，会有一个isEdit标签判断是什么操作。表单对应字段名与字段类型一定要与后端表实体字段相对应

## 2.await调用api的返回值

是response响应体，返回的数据在其打他对象中，要.data

### 3.删除数据导致的id空洞

这是很正常的现象,ID 的连续性在逻辑上是不重要的，**重要的是它能够唯一且稳定地定位到那一行数据,强行解决会导致严重的性能与逻辑问题.**

**当然也可以设置一个标志位,这样就不需要删除id,只需要修改标志位即可**

## 4.ElMessageBox.confirm

这是 Element Plus 的确认对话框组件，用于删除前的二次确认：

提示信息：显示"确定要删除用户 xxx 吗？"，动态插入用户名

标题：显示"警告"

按钮配置：

确认按钮文字："确定"

取消按钮文字："取消"

图标类型：warning 显示警告图标（黄色）

功能：防止用户误删，必须点击"确定"才会继续执行删除操作

**返回一个 Promise，通过 .then() 和 .catch() 来区分用户的选择**

### !!!问题:fetchData函数在点击确认之前就执行了

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/616a92eb-bfae-42be-9f12-abd66cdc3d58.png)

> const handleDelete =  (row)=>{
>   ElMessageBox.confirm(
>       `确定要删除用户 "${row.name}" 吗？`,
>       '警告',
>       {
>         confirmButtonText: '确定',
>         cancelButtonText: '取消',
>         type: 'warning'
>       }
>   ).then(async () => {
>     let suc = (await delUser(row.name)).data
>
> ```
> if(!suc) ElMessage.error('删除失败')
> else ElMessage.success('删除成功')
> ```
>
>   }).catch(() => {
>     ElMessage.info('已取消删除')
>   })
>   fetchData()
> console.log('row:')
> }

这个问题其实是一个非常经典的 **“异步执行顺序”** 陷阱。

你的 `fetchData()` 并没有被跳过，而是**执行得太早了**。

### 为什么会这样？（执行流分析）

在 JavaScript 中，`ElMessageBox.confirm` 是一个**异步操作**（返回的是一个 Promise）。当你调用 `handleDelete` 时，代码的执行顺序如下：

1. **第一步**：弹出确认框（这一步是非阻塞的，JS 引擎不会等用户点按钮）。
2. **第二步**：**直接跳过** `.then` **块**，立即执行了最底部的 `fetchData()`。
3. **第三步**：此时用户才看到弹窗，思考了一下，点击了“确定”。
4. **第四步**：执行 `.then` 里的逻辑，发起 `delUser` 请求。

**结论**：你的 `fetchData()` 在用户点击确定、删除请求发出**之前**就已经运行完了。所以你看不到数据更新，感觉就像它“退出”了或者没执行。

ElMessageBox.confirm的执行并没有使原函数停止

## 5.删除方法的实现

一般使用delete方法也可以使用post

先在控制层定义,在服务层调用自身的remove函数实现,还可以配合LambdaQueryWrapper实现复杂查询操作,本项目使用了RESTful的api,使用了@PathVariable注释从请求路径中获取参数,**前端的api路径一定要使用反引号``**

## 6.**CORS（跨向资源共享）** 跨域问题

> 后端配置（SpringBoot 推荐）
> 这是最彻底的解决方法。在 SpringBoot 中增加一个配置类，允许来自前端端口的请求。
>
> 新建配置类 CorsConfig.java：
>
> Java
> import org.springframework.context.annotation.Configuration;
> import org.springframework.web.servlet.config.annotation.CorsRegistry;
> import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
>
> @Configuration
> public class CorsConfig implements WebMvcConfigurer {
>     @Override
>     public void addCorsMappings(CorsRegistry registry) {
>         registry.addMapping("/**") // 允许所有路径
>                 .allowedOrigins("[http://localhost:5173](http://localhost:5173)") // 允许前端的地址
>                 .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS") // 允许删除方法
>                 .allowCredentials(true)
>                 .maxAge(3600);
>     }
> }
> 或者，如果你想快速测试，直接在 Controller 类上加注解：
>
> Java
> @CrossOrigin(origins = "[http://localhost:5173](http://localhost:5173)")
> @RestController
> @RequestMapping("/user")
> public class UserController { ... }
> 方案二：前端代理配置（Vite 推荐）
> 如果你不想改动后端代码，可以让 Vite 帮你做一个“转发”。前端请求 /api，Vite 插件在后台默默地转给 8090。
>
> 修改 vite.config.js：
>
> JavaScript
> export default defineConfig({
>   server: {
>     proxy: {
>       '/api': {
>         target: '[http://localhost:8090](http://localhost:8090)', // 后端地址
>         changeOrigin: true,
>         rewrite: (path) => path.replace(/^api/, '') // 将 /api 替换为空
>       }
>     }
>   }
> })
> 此时你的 Axios 请求应该改为：
>
> JavaScript
> // 注意：路径开头变成了 /api，且不需要写 [http://localhost:8090](http://localhost:8090)
> axios.delete(`/api/user/deleteByname/${name}`)

# 7.${}传参语法问题

要使用反引号``,不能使用单引号’ ’,在js中单引号表示普通字符串,传给后端的只会是${}原字符串.

### 8.el-radio-group与el-select

label：显示给用户的文字（"管理员"、"普通用户"）

value：实际绑定到 formData.roleId 的值（1 或 0）

v-model：双向绑定，用户选择后自动更新 formData.roleId

如果 value 是**字符串可以不加引号**，如果是数字或其他类型，建议加 **:value**（等价于 :value="1"，：value“ ‘  1 ’ ”是字符串1）,注意要有:,没有:它的值始终会被认定为字符串

```
<el-radio-group v-model="formData.sex">
  <el-radio label=1 value="1">男</el-radio>
  <el-radio label=0 value="0">女</el-radio>
</el-radio-group>                  
           
```

```
<el-select v-model="formData.roleId" placeholder="请选择角色">
            <el-option label="管理员" value="1" />
            <el-option label="普通用户" value="0" />
          </el-select>
```

### 9.localStorage

`localStorage` 是浏览器提供给网页的一个“本地存储空间”，用于长久保存数据。除非你手动清理，否则即便关闭浏览器或重启电脑，数据也不会消失。

前端实现**“保持登录状态”**最常用且最便捷的工具。

存的时候需要**JSON.stringfy()**转换成字符串,取的时候则需要**JSON.parse()**转换为json对象,移除使用removeItem()

### 10.el-step

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/b3578e21-4cec-442b-9c10-f2ab11c139d1.png)

```
<el-steps :active="activeStep" finish-status="success" align-center style="margin-bottom: 30px;">
        <el-step title="验证身份" description="证明这是你的账号" />
        <el-step title="重置密码" description="设置你的新钥匙" />
      </el-steps>
```

这是 Element Plus 的步骤条组件，展示找回密码的两个步骤：

:active="activeStep"：动态绑定当前激活的步骤

finish-status="success"：已完成的步骤显示成功状态

两个步骤分别为"验证身份"和"重置密码"，居中对齐，底部间距30px

```
<template #append>  
<el-button @click="sendCode" :disabled="countdown > 0" style="width: 110px;">   
 {{ countdown > 0 ? `${countdown}s 后重试` : '获取验证码' }}
  </el-button></template>
```

++#append：将按钮放置在输入框右侧内部++

#footer 是 v-slot:footer 的缩写，用于自定义对话框底部区域的内容，通常放置"取消"、"确认"等操作按钮，替代默认的底部布局.

:disabled用于botton内属性,表示按钮无法被点击(ture时),防止用户在验证码发送期间重复点击

## 11.后端接收前端未定义实体的数据

后端定义一个接收类

```
@Data
public class QueryPageParam {

    private static int PAGE_SIZE = 20;
    private static int PAGE_NUM = 1;
    private int pageSize ;
    private int pageNum ;
        private User user;//用来接受前端传来的对象，直接封装为一个json对象
    private HashMap param;//用来接受其他参数，把其他参数直接封装为一个json对象

}
```

此时前端发送来的数据**必须要经过包装处理**:为需要接收的数据分类,==user为已定义实体类分不分都行==

```
let formDataCopy = {
  user: {
    no: formData.no,
    password: formData.password,
    name: formData.name,
    age: formData.age,
    sex: formData.sex,
    roleId: formData.roleId,
    phone: formData.phone,
  },
  params: {
    email: formData.email
  }
}
```

这样后端才能按正常接收email

```
@PostMapping("/SaveorMod")
public boolean saveOrmod(@RequestBody QueryPageParam query){
    User user=query.getUser();
    HashMap param = query.getParams();
    Object email = param.get("email");

    System.out.println(email);
    System.out.println(email.toString());
    System.out.println(user);
    return userService.saveOrUpdate(user);
}
```

### 12.后端接收参数的注释类型

@RequestParam：接收 URL 查询参数

@RequestBody：接收请求体中的 JSON 数据

@PathVariable：接收 URL 路径参数

### 13.请求拦截器

在实例axios时顺便配置,配置格式如下：

```
service.interceptors.request.use((config) => {
       return config
})
```

项目中的配置是，每次请求前都获取用户信息，前文登陆时会将用户信息存储到localStorage中，再将自定义的字符串X-User-Id 和 X-User-Name添加至请求头headers中，后端要时需显式调用@RequestHeader("X-User-Id") String userId,
@RequestHeader("X-User-Name") String userName

```
service.interceptors.request.use((config) => {
    const rawUser = localStorage.getItem('user')
    if (!rawUser) {
        return config
    }

    try {
        const parsedUser = JSON.parse(rawUser)
        const currentUser = parsedUser?.data
        if (currentUser?.id) {
            config.headers['X-User-Id'] = currentUser.id
        }
        if (currentUser?.name) {
            config.headers['X-User-Name'] = encodeURIComponent(currentUser.name)
        }
    } catch (error) {
        console.error('parse user info failed', error)
    }

    return config
})
```

在存储 name 时使用 encodeURIComponent，主要是为了确保用户名在作为 HTTP 请求头（X-User-Name）传递时不会因为包含**特殊字符**而导致请求异常或数据丢失。

原因如下：

HTTP 请求头的值只能包含 ASCII 字符。如果用户名中有中文、空格、特殊符号等非 ASCII 字符，直接放到请求头里可能会被截断、乱码，甚至导致请求失败。

encodeURIComponent 会把这些特殊字符转换为安全的编码格式（如 %E4%B8%AD%E6%96%87），保证数据完整传递到后端