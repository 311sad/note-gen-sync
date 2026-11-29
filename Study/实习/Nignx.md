Nignx使用

先上[Nignx官网](https://nginx.org/en/download.html) 下载Nignx稳定版压缩包，再解压至指定文件夹，创建log与temp文件夹，进入nginx.conf修改其中的配置

> - listen 80;：浏览器直接访问默认网页端口
> - proxy_pass [http://127.0.0.1:5173;：转发到](http://127.0.0.1:5173;：转发到) Python 项目
> - client_max_body_size 200m;：和你的上传限制匹配，避免大文件被 Nginx 拦住

然后启动目标项目后进入nginx文件夹的命令行，运行`.\nginx.exe -t` 测试运行，看到successful等字样就是运行成功。

后续再依次访问http：//127.0.0.1：8080（此处配置的端口是8080）与http：//本机IP地址：8080

**修改配置后怎么重载**

如果你改了 nginx.conf，不用重启电脑，执行：

`cd C:\nginx`  
`.\nginx.exe -s reload`  


如果想停止 Nginx：

`.\nginx.exe -s stop`

&nbsp;

若本机ip访问不到，则可能是防火墙未放行

> Windows 很常见会拦截外部访问。你需要放行 8080 端口。
>
> 最简单做法：
>
> 1. 打开“Windows Defender 防火墙”
> 2. 进入“高级设置”
> 3. 选择“入站规则”
> 4. 新建规则
> 5. 选择“端口”
> 6. 选择 TCP
> 7. 填 8080
> 8. 选择“允许连接”
> 9. 三个网络类型都勾上
>
> 10. 名字写成 Nginx 8080
>
> 这样别人就能访问你的 Nginx。

&nbsp;