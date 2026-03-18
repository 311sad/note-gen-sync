Tomcat

概述：是一个可以部署在本地的运行Java程序的应用web服务器，本质是一个轻量级的web容器，用来存放用户的代码

特点：开源，免费，技术先进，稳定，轻量级

目录结构：

![1000024244](images/19aa527f-df27-4b1b-a567-eb33aae68dcd.1000024244)需要被访问的web文件需要放在webapps文件夹下，否则无法被访问

！！！URL格式：[http://host(或IP):端口号（eg：8080）/请求资源的URI](http://host(或IP):端口号（eg：8080）/请求资源的URI)

Servlet(后端技术，要懂)

含义：是Server与Applet的缩写，是服务端小程序，是一种符合Serverlet标准的，用于开发动态Web资源的Java类，但没有main()方法，就是编写了交给别人调用的api库，他的创建使用销毁都由Sevlet容器(如Tomcat)决定

![1000024247](images/22c4fdb9-e1e8-44ac-a2d4-1f76af3bbe62.1000024247)    Servlet的实现：即在Tomcat服务器中创建项目并继承HttpServlet类，然后重写service（）以及使用@WebServlet注解使客户端能访问到对应Servlet类

在idea中创建web项目，配置服务器，修改项目路径(也叫站点名，是写在URL中的)

  创建Servlet类，要符合Sevlet规范即继承HttpSevlet类

 ![1000024249](images/f3da769f-df26-4091-bf8f-e4c24358e65f.1000024249)sevice方法在Servlet被访问时自动调用，重写后的Service方法需要用@WebService修饰Servlet类，以方便浏览器通过项目路劲/修饰路劲找到web资源，与springboot的@GetMapping差不多

![1000024253](images/112959d7-13d2-4b69-bf1d-ec23da693a37.1000024253)原生的service()中有转入处理多种请求方法(doGet，doPost等)的判断重写后会覆盖掉，就是所以请求都能处理。

```
  Service的工作流程
```

找主机，匹配路径，创建并初始化对象，调用service()函数，返回响应消息

1. 通过请求头找到主机
2. 通过请求行找到访问路径(项目路径+资源路径)
3. 通过资源路径在配置(服务器)中匹配到真实路径
4. 服务器创建一个servlet对象(如果是第一次访问，创建servlet对象实例时还会调用初始化函数init())
5. 调用service(request，response)方法来处理请求与响应操作
6. 调用完成后，服务器将response缓冲区的数据取出，以http的响应格式发送回客户端(浏览器)
  Servlet的生命周期

init()、service()和destroy()方法都会被容器自动调用(不是用户手动调用)，区别在于时机，与service方法可被调用多次而其他两个只在特定时期被调用一次

![1000024257](images/65439abe-3147-468b-8acc-f2f0b2bc8461.1000024257)servlet对象是Tomcat服务器被启用时就会创立(前台员工)，每当客户端发送一个http情求过来时会建立一个httpservletrequest对象(请求表单)接收信息给servlet对象处理(请求消息存放在该对象中)，这时候会建立一个httpservletresponse对象(回执单，处理完后的)，处理结果存放在response的缓冲区，接下来由servlet调用该对象中相关方法生成响应消息，结束后由服务器以http格式发回。以上过程对应的是工作流程的第4步

！！**注意**：HttpServlrt是Servlet的子接口(其他同理)，这是为了更好地应对未来可能出现的其他协议，只要继承Servlet接口即可使用

![1000024259](images/f1d32ac0-f037-4bf2-a7c1-272d421ce9dc.1000024259)

7.httpservlet调用httpservletresponse中的相关方法，生成响应数据

8.Servlet容器将Servlet对象的响应结果传回Web Client

```
 HttpServletRequest对象
```

  作用：接收请求对象，在服务器接收到请求消息后创立

  常用方法：获取对象属性与请求参数

  乱码问题

Tomcat默认为ISO-8859-1编码，不支持中文

  请求转发

一次http请求传入服务器后，被再次作为参数转发。特点是访问URL不变，但可以访问多个服务器资源。

  Request作用域

在请求转发中使用，只在这一次转发中生效，实现数据共享。个人理解是在前端设置一个变量名，前端返回请求给服务器，服务器在原资源路径下打开一个资源文件(可以相同也可以不同)，在这个过程中可以设置变量的值，最后会同步到打开的页面。

![1000024269](images/fc736eef-86cd-4d09-beed-242cf111df56.1000024269)    HttpServletResponse对象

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

   重定向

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

   Cookie

![1000024279](images/e1448e42-3754-4fd3-8fb3-29372985f341.1000024279)Cookies存放在浏览器中是不安全的，且浏览器给Cookie的空间只有4KB。

Cookie在浏览器中的属性有name，value，domain（域名）与Path结合可判断是否为该网址的Cookie（你不能拿QQ的账号密码登微信），Max－age是最多存活时间（失效时间）（如：七天免登录），Size：占用的内存大小

获取所有Cookie：request.getCookies()    只提供了一种获取Cookie的方法 返回的是Cookie数组

一般的Cookie是根据浏览器存在的，关闭浏览器后Cooies会消失（max－age默认为－1，即关闭浏览器销毁），关闭服务器Cookies不会消失。Cookie是浏览器技术，与服务器无关，但他有存活时间，可用cookie.setMaxAge(<value>),value有三种取值，0表示删除cookie，负数表示浏览器关闭删除，正数表示指定秒数后删除，7天（7＊24＊60＊60）。

想要删除原有cookie可以重新设置一个name相同的cookie，修改maxage值为为什么后重新加入。