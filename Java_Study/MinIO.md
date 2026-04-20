1.下载安装

&nbsp;

[MinIO下载和安装 | 用于创建高性能对象存储的代码和下载内容](https://www.minio.org.cn/download.shtml#/windows)

2.配置账号密码,创建放置数据与日志的文件夹

账号密码默认为**minioadmin**

`PS> setx MINIO_ROOT_USER admin`  
`PS> setx MINIO_ROOT_PASSWORD password`  
`PS> C:\minio.exe server F:\Data --console-address ":9001"`

以下为编写的自启动脚本:

```
@echo off
setx MINIO_ROOT_USER root
setx MINIO_ROOT_PASSWORD zjp123456
.\minio.exe  server D:\Study\java\Minio\data --console-address ":9001" > D:\Study\java\Minio\logs\minio.log 2>&1
```

#### `@echo off`

- 作用：关闭批处理脚本的命令回显功能。
  - `echo off`：表示执行后续命令时，不在控制台显示命令本身（只显示命令执行的输出）；
  - 开头的 `@`：让 `echo off` 这一行本身也不显示，避免脚本执行时打印出 `echo off` 这个命令。
  - 简单说：加上这行，运行脚本时控制台不会刷屏显示每一条执行的命令，让输出更干净。

#### **2.** `set MINIO_ROOT_USER=`root

- 作用：设置 MinIO 的管理员用户名环境变量。
  - `set`：Windows 批处理中设置环境变量的命令；
  - `MINIO_ROOT_USER`：MinIO 固定的环境变量名，用于指定管理员账号；
  - `minioadmin`：设置的管理员用户名（默认值，也可以改成自定义的）。

#### **3.** `set MINIO_ROOT_PASSWORD=`zjp123456

- 作用：设置 MinIO 的管理员密码环境变量。
  - `MINIO_ROOT_PASSWORD`：MinIO 固定的环境变量名，用于指定管理员密码；
  - `minioadmin`：设置的管理员密码（默认值，生产环境建议改成更复杂的密码）。
  - ⚠️ 注意：MinIO 要求密码长度至少 8 位，否则启动会失败。

#### **4.** `.\minio.exe  server D:\Study\java\Minio\data --console-address ":9001" > D:\Study\java\Minio\logs\minio.log 2>&1`


| 部分                                     | 含义                                                         |
| -------------------------------------- | ---------------------------------------------------------- |
| `minio.exe server`                     | 启动 MinIO 服务端的核心命令（`minio.exe` 是 MinIO 的 Windows 可执行文件）     |
| `D:\Study\java\Minio\data`             | 指定 MinIO 存储数据的目录（如果该目录不存在，MinIO 会自动创建）                     |
| `--console-address ":9001"`            | 指定 MinIO 控制台的访问端口为 9001（浏览器访问 `http://本机IP:9001` 即可登录控制台）  |
| `--address ":9000"`                    | 指定 MinIO 服务的 API 端口为 9000（程序调用 MinIO 接口时使用该端口）             |
| `> D:\Study\java\Minio\logs\minio.log` | 将命令的标准输出（正常日志）重定向到 `D:\Minio\logs\minio.log` 文件中（不再显示在控制台） |
| `2>&1`                                 | 将命令的错误输出（报错信息）也重定向到和标准输出相同的文件中（即 `minio.log`），确保所有日志都集中保存  |


![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/d03653d5-8c8d-4f1a-9c4f-dc4d3799b9cf.png)![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/cf7da6ed-015b-491c-80ca-61907e3e05ed.png)配置完成后访问[MinIO 控制台](http://127.0.0.1:9001/login)

[http://127.0.0.1:9001/login](http://127.0.0.1:9001/login) 端口看用户配置

成功则有如下画面

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/5bfdb15e-83c2-4019-9044-554605306825.png)

&nbsp;