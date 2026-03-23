# Tomcat

概述：是一个可以部署在本地的运行Java程序的应用web服务器，本质是一个轻量级的web容器，用来存放用户的代码

特点：开源，免费，技术先进，稳定，轻量级

目录结构：

![536917737185472.png](https://cdn.jsdelivr.net/gh/311sad/1@main/5e2eb5b2-f2d2-4fa1-ac63-e5b552f48604.png)

需要被访问的web文件需要放在webapps文件夹下，否则无法被访问

！！！URL格式：[http://host(或IP):端口号（eg：8080）/请求资源的URI](http://host(或IP):端口号（eg：8080）/请求资源的URI)

# Servlet(后端技术，要懂)

含义：是Server与Applet的缩写，是服务端小程序，是一种**符合Serverlet标准的**，用于开发动态Web资源的Java类，但没有main()方法，就是编写了交给别人调用的**api库**，他的创建使用销毁都由**Sevlet容器**(如Tomcat)决定

![20757017737527302.png](https://cdn.jsdelivr.net/gh/311sad/1@main/13c2ae35-d6e5-42f6-b2fa-7360ff8187c9.png) 

## Servlet的实现

即在Tomcat服务器中创建项目并继承HttpServlet类，然后重写service（）以及使用@WebServlet注解使客户端能访问到对应Servlet类

在idea中创建web项目，配置服务器，修改项目路径(也叫站点名，是写在URL中的)

  创建Servlet类，要符合Sevlet规范即继承HttpSevlet类

![19497617737536282.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a8a57a69-51f6-4b31-87c9-917aaf395273.png)

sevice方法在Servlet被访问时自动调用，重写后的Service方法需要用@WebService修饰Servlet类，以方便浏览器通过项目路劲/修饰路劲找到web资源，与springboot的@GetMapping差不多

![120823717737611032.png](https://cdn.jsdelivr.net/gh/311sad/1@main/eb461585-db45-4539-9b39-9dd198296054.png)

原生的service()中有转入处理多种请求方法(doGet，doPost等)的判断重写后会覆盖掉，就是所以请求都能处理。

## Service的工作流程及生命周期

找主机，匹配路径，创建并初始化对象，调用service()函数，返回响应消息

1. 通过请求头找到主机
2. 通过请求行找到访问路径(项目路径+资源路径)
3. 通过资源路径在配置(服务器)中匹配到真实路径
4. 服务器创建一个servlet对象(如果是第一次访问，创建servlet对象实例时还会调用初始化函数init())
5. 调用service(request，response)方法来处理请求与响应操作
6. 调用完成后，服务器将response缓冲区的数据取出，以http的响应格式发送回客户端(浏览器)
  Servlet的生命周期

init()、service()和destroy()方法都会被容器自动调用(不是用户手动调用)，区别在于时机，与service方法可被调用多次而其他两个只在特定时期被调用一次

![22282317737620162.png](https://cdn.jsdelivr.net/gh/311sad/1@main/4dc7548e-eab0-4900-913f-9034298db5d2.png)

servlet对象是Tomcat服务器被启用时就会创立(前台员工)，每当客户端发送一个http情求过来时会建立一个httpservletrequest对象(请求表单)接收信息给servlet对象处理(请求消息存放在该对象中)，这时候会建立一个httpservletresponse对象(回执单，处理完后的)，处理结果存放在response的缓冲区，接下来由servlet调用该对象中相关方法生成响应消息，结束后由服务器以http格式发回。以上过程对应的是工作流程的第4步

！！**注意**：HttpServlrt是Servlet的子接口(其他同理)，这是为了更好地应对未来可能出现的其他协议，只要继承Servlet接口即可使用

![110652117737640832.png](https://cdn.jsdelivr.net/gh/311sad/1@main/2d97198f-0a2f-4048-b3ac-20e1d49657b8.png)

7.httpservlet调用httpservletresponse中的相关方法，生成响应数据

8.Servlet容器将Servlet对象的响应结果传回Web Client

## HttpServletRequest对象

作用：接收请求对象，在服务器接收到请求消息后创立

  常用方法：获取对象属性与请求参数

  乱码问题

Tomcat默认为ISO-8859-1编码，不支持中文

  请求转发

一次http请求传入服务器后，被再次作为参数转发。特点是访问URL不变，但可以访问多个服务器资源。

  Request作用域

在请求转发中使用，只在这一次转发中生效，实现数据共享。个人理解是在前端设置一个变量名，前端返回请求给服务器，服务器在原资源路径下打开一个资源文件(可以相同也可以不同)，在这个过程中可以设置变量的值，最后会同步到打开的页面。

![92389217738050132.png](https://cdn.jsdelivr.net/gh/311sad/1@main/3ce5697d-4295-4af9-83ea-9bc11467c51f.png)

## HttpServletResponse对象

概述：  req接收请求，resp接收响应信息向客户端输出数据，内置服务端发送到浏览器的函数，发送响应头，发送响应状态码信息。

响应数据：两个函数getWriter（）字符流与getOutputStream（）字节流，字符流只能传字符，字节流可以传一切数据（文件字符等）。二者不能同时使用。

```
字符流一定会出现乱码，因为resp对象与res一样（服务端默认使用）默认使用ISO编码，不支持中文；字节流可能会出现乱码，取决于服务端与客户端的编码格式相不相同。
```

字符输出流

```
PrintWriter writer = resp.getWriter();//先得到字符输出流对象，像调用I/O流一样，也像C＋＋的文件操作流
writer.writer("Hello");
字节输出流
ServletOutputStream outputstream（） =res.getOutputStream();
outputstream.write(“你好”.getBytes（“<编码格式>”）);不填为当前使用的编码格式 
```

解决字符流乱码：告知服务器使用一种编码格式，再指定客户端的解码格式

```
response.setCharacterEncoding("UTF-8");
response.setHeader("content-type","text/html;charset=UTF-8");
```

```
也可以使用一句代替response.setContentType("text/html;charset=UTF-8");
```

字节流同理

## 重定向

是跳转方式的一种，由服务端指导客户端的跳转（在服务端返回的responseHeader中的Location属性中提现，请求转发在转发后的页面的requeHeader中的refresh属性中体现 ），与请求转发的区别在于其URL（地址栏）是变化的，请求跳转只有一次http请求，重定向是服务器响应后指导客户端再向对应的URL发送请求。


|                       |                           |                                             |
| -------------------------- | ------------------------------ | ------------------------------------------------ |
| 区别                         | 重定向                            | 请求转发                                             |
| 跳转端                        | 客户端跳转                          | 服务端跳转                                            |
| 地址栏                        | 会改变                            | 不会改变                                             |
| 请求次数                       | 2次                             | 1次                                               |
| request数据(request作用域)能不能共享 | 不能                             | 能                                                |
| 调用方法                       | resp.setRedirect(“<URI资源文件名>“) | req.getRequestDispatcher(”<>“).forward(req,resp) |


请求转发只能跳转到当前站点下的资源，而重定向可以跳转到任何资源。

选择跳转方式：要不要请求数据？要不要跨域？

## Cookie

![560817738517442.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a2c7f000-969f-41bb-8d7a-97d6335687e8.png)

cookie对象的创建与发送，获取(request.getCookie)，setmaxage，setPath，中文处理方式

## session

 HttpSession没有父类，因为Session就是Http的特性。

获取(有则获取，无则创建)，标识符JSESSIONID，session作用域(请求转发与重定向id一般不会变，会变只有重定向时销毁session(作用域也失效)，重定向到别的项目(path不同)或域，浏览器关闭导致id消失)，session存活时间(默认30min，可自己设置与销毁)

### session的销毁

服务器关闭，浏览器关闭，不操作时间达默认不活动时间(Tomcat默认30min)，手动设置失效时间(session.setMaxInactiveInterval(int)，get为获取)，手动销毁(session.invalidate())。

  一个页面的jsessionid不会重复吗？

不会，cookie有domain，path与name属性，若重复了则会被覆盖。

session底层是依赖cookie的，所以浏览器关闭则session失效(找不到对应钥匙了，就打不开了)。

cookie只是存放于浏览器的用户账密，风格设置操作习惯设置等，session是存放于服务器的用户信息(登录状态，权限，验证码，购物车等)，是一个临时储物柜。比喻：你通过一个接线员打电话给其他人(其他人也是)，cookie就是这个接线员记得你的信息(声音，暗号之类的)，下次你再打电话给同一个人，接线员就会帮你告诉对面你是谁，但是接电话的人不知道，在你打电话过来并告知个人信息后，接电话人就会创建一个session(把电话号码保存在通讯录)，下次你再打电话过来他就知道是谁了。

```
凡是需要：浏览器关了再开、刷新页面、换页面，还想记住的东西，都用 Cookie。
```

记住： 

- Session：存在服务器，存重要信息（登录用户、权限）​

Cookie：存在浏览器，存标识、偏好、临时状态
 cookie记的是浏览器状态信息，session记的是用户状态信息，session要通过服务器发送给浏览器的特定cookie来定位。

## ServletContext对象

一般需要手动销毁,否则它会直到服务器销毁才销毁

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/340e4557-0076-4f45-b781-7dd2d52f2ea9.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/c29e7789-d0d8-4642-bcf6-29c834a0fc59.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/c114cde3-9383-414e-9ba7-33ac2b65fc41.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/7dc125c6-6f29-4a8d-9e84-e69e9e2be142.png)

## 文件上传与下载

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/cc359901-6c73-43c1-971a-eeb6b54ab726.png)action**指定表单数据要发送到的目标地址**（URL）,可以 是绝对地址,也可以是相对地址，/可有可无

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/78196175-cbb0-4d0b-adda-3689941d4e75.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/3d1d76f8-fa5a-4c34-a8d5-0b3cf059d283.png)注释了MultipartConfig的Servlet会将前端发送二进制(enctype=“multipart/form-data”)表单中的file输入框中的文件封装为Part,name没变,用户可通过req的getPart( )获得相应的Part.

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/30c68b66-15a4-4caa-8d55-35aa3112b047.png)默认的根目录为web文件夹,文件不能创建在WEB-INF中,否则无法被找到,我们可以使用getRealPath获得想存放的文件夹的真实路径

### 下载

#### 1.超链接下载

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/2f768f04-a688-4daa-b394-14e97ada80bc.png)获取资源的默认路径为根目录（web）

#### 2.后台下载

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/1ebef486-d046-4b69-9ffe-2c0a4f6bb2d9.png)后台实现下载实际上与超链接下载的规则相同，浏览器会直接打开可识别的文件。

```
// 1. 禁用缓存
response.setHeader("Cache-Control", "no-cache");
response.setHeader("Pragma", "no-cache");

// 2. 设置内容类型为二进制流，浏览器无法激活或处理
response.setContentType("application/octet-stream");

// 3. 告诉浏览器：下载，指定文件名
String fileName = URLEncoder.encode("测试文件.txt", "UTF-8");
response.setHeader("Content-Disposition", "attachment;filename=" + fileName);
//attachment为强制浏览器下载而不是打开，filename是下载时显示的文件名
// 4. 告诉大小（进度条）
response.setContentLength((int) file.length());

// 5. 输出流写文件内容
try (InputStream in = new FileInputStream(file);
     OutputStream out = response.getOutputStream()) {
    // IO 拷贝
}
```

## JSP与JSTL

### JSP

jsp现在一般用作显示数据，因为其耦合性非常高。Servlet用作后端控制器。其本质是一个Servlet,它在服务器会自动编译一个java与class文件,事实上就是使用Servlet类中的方法实现网页输出.

jsp文件在Tomcat服务器中先被转换为.java再被编译为.class运行

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/ed54ead4-7dc7-4fea-bf1e-5187449678bc.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/c30dd02c-e3f4-490e-8a5b-029b48b01c05.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/d424a43a-1ad8-4e01-95be-f31144cc2a6f.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/0f30264e-4983-4e86-a8bd-54a76176dfba.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/6febcb38-cdd2-41ab-a9a4-669877f2d5be.png)

java部分的代码用<%   %>标识.

## 过滤器与监听器

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/ad6e4e51-e432-48b0-83ff-b27d674cd76f.png)

### 过滤器

可用来写一些处理之前与之后的重复性代码,或条件判断

2.1.介绍

Filter即为过滤，用于在Servlet之外对Request或者Response进行修改。它主要用于对用户请求进行预处理，也可以对HttpServletResponse进行后处理。使用Filter的完整流程：Filter对用户请求进行预处理，接着将请求交给Servlet进行处理并生成响应，最后Filter再对服务器响应进行后处理。在一个web应用中，可以开发编写多个Filter，这些Filter组合起来称之为一个Filter链。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/d6ef5748-7f83-4413-9bd6-b4fd5d1e13da.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/717b796d-cc1a-4fee-bff5-a527a38172a5.png)在 HttpServletRequest 到达 Servlet 之前，拦截客户的 HttpServletRequest。根据需要检查HttpServletRequest,也可以修改HttpServletRequest头和数据。

在HttpServletResponse到达客户端以前拦截HttpServletResponse。根据需要检查 HttpServletResponse，也可以修改HttpServletResponse头和数据。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/e41efc1f-b8ab-4c1e-ab1f-8033a11bf43f.png)通过继承接口的方式实现过滤器,需要实现init(),doFilter(),destroy()三个方法还需要用WebFilter标注可拦截的资源目录,”/*”代表拦截所有请求

过滤器链的先后顺序由路径决定,路径越长越后

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/11a1e798-7fd8-492d-8c23-489fead3f6ff.png)程序员可以选择要不要调用doFilter方法,若调用请求必须经过该方法才能访问资源,否则禁止访问.

在doFilter方法中调用filterChain对象的doFilter方法前的代码是请求拦截,后 的代码是响应拦截

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/a235deff-f047-419d-b1cd-8f54aae9bea9.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/8821c14a-3fbb-4131-ad6c-4f5c03a16d95.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/1d9f2eb2-c3b1-47a2-a45c-10d8baf4f3b9.png)

逻辑是先判断Tomcat版本是不是小于8,再通过继承HttpServletRequest类的子类HttpServletRequestWapper类重写getParameter方法,在方法中转码

现在一般只要在doFilter中写以下代码就行

```
处理请求乱码
HttpServletRequest request = (HttpServletRequest) servletRequest;             HttpServletResponse response = (HttpServletResponse) servletResponse;
//类型转换：Filter 的 doFilter 方法入参是通用的 ServletRequest/ServletResponse，转换为 HttpServletRequest/HttpServletResponse 才能调用 HTTP 专属的编码设置方法。

request.setCharacterEncoding("UTF-8");
//放行资源
filterChain.doFilter(request,response);                        response.setCharacterEncoding("UTF-8");
response.setContentType("text/html;charset=UTF-8"); // 或 application/json;charset=UTF-8
```

过滤器处理乱码的作用就是简化操作,若没有过滤器,则需要在每一个项目 的service()中进行处理乱码

### 2.3.2.用户非法访问拦截

*非法访问拦截（当用户未登录时，拦截请求到登录页面）*  
*拦截的资源：*  
*拦截所有资源需要被放行的资源：*  
*/**  
不需要登录即可访问的资源  
1、放行指定页面，不需要登录可以访问的页面  
（例如：登录页面、注册页面等）  
2、放行静态资源（例如：css、js、image等资源）  
3、放行指定操作，不需要登录即可执行的操作（例如：登录操作、注册操作等）  
4、登录状态放行  
（如果存在指定session对象，则为登录状态）

```
 @WebFilter("/*")
public void doFilter(ServletRequest argo, ServletResponse argl,FilterChain chain) throwsIOException,ServletException {
//基于HTTP
HttpServletRequest request = （HttpServletRequest) arg0;               HttpServletResponse response = （HttpServletResponse) arg1;//得到请求的路径
String path = request.getRequestURI();//站点名/资源路径
//1、放行指定页面，不需要登录可以访问的页面（例如：登录页面、注册页面等）
if （path.contains("/login.jsp") ll path.contains("/register.jsp")){
chain.doFilter(request, response);                                                 return;
//2、放行静态资源（例如：css、js、image等资源）
if （path.contains（"/js"））{
	chain.doFilter(request, response);
	return;
//3、放行指定操作，不需要登录即可执行的操作（例如：登录操作、注册操作等）
if （path.contains("/loginServlet")) {
	chain.doFilter(request,response);
	return;
}
//4、登录状态放行//得到session域对象
（如果存在指定sessuin对象，则为登录状态）
String uname =（String) request.getSession().getAttribute("user");
//如果session域对象不为空，则为登录状态，放行资源
if（uname != null && !"".equals（uname.trim(）)){
	chain.doFilter(request, response);
	return;
}
 //若以上条件均不满足，拦截跳转到登录页面                                                response.sendRedirect("login.jsp");
return;
}
                                                                  
```

`getRequestURI()` 是「客户端请求的逻辑路径」，用于识别用户请求的资源,contains()用于判断请求资源路径中是否包含对应资源；`getRealPath()` 是「服务器本地的物理路径」，用于操作 Web 应用内的文件。例如[http://localhost:8080/myapp/user/list?name=张三](http://localhost:8080/myapp/user/list?name=张三) 前者返回/myapp/user/list,后者返回真实项目路径,即myapp所处的文件夹(一般为web).