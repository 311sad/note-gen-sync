好的！以下是一些常见的 Linux 使用问题解答，您可以根据需要查看：

&nbsp;

---

# 文件目录含义


| **目录** | **说明**                         | **作用**                                                     |
| ------ | ------------------------------ | ---------------------------------------------------------- |
| /      | 根目录                            | 根目录是整个文件系统的起点，所有其他目录和文件都位于根目录之下。                           |
| /home  | 家目录                            | 每个用户的个人目录都位于这个目录下，通常以用户名命名。例如，用户`john`的主目录路径为`/home/john`。 |
| /root  | root用户的家目录                     | 保存root用户的个人数据                                              |
| /boot  | 引导文件所在目录                       | 保存系统启动时所需的各种文件                                             |
| /usr   | User System Resources的简写，说法不唯一 | 存放用户可用的软件和程序文件，也包括了一些共享的数据和库文件。                            |
| /bin   | binary的简写                      | 存放系统的基本命令（如ls、cp等）和其余可执行文件。                                |
| /sbin  | system binary的简写               | 存放系统管理和维护方面的二进制文件。                                         |
| /etc   | etcetera的简写                    | 存放系统的配置文件，包括各种程序的配置文件和系统的全局配置文件。                           |
| /var   | variable的简写                    | 存放系统运行时产生的可变数据，如日志文件、数据库文件等。                               |
| /opt   | optional的简写                    | 存放一些可选的软件包，通常由用户自行安装。                                      |
| /tmp   | temporary的简写                   | 存放临时文件，系统会定期清理该目录                                          |


## 一、基础命令

### 1. 文件和目录操作


| 命令                    | 作用                         |
| --------------------- | -------------------------- |
| `ls -la`              | 列出当前目录所有文件（含隐藏文件）          |
| `cd /path`            | 切换目录                       |
| `pwd`                 | 显示当前路径                     |
| `mkdir [-p] [folder]` | 创建目录(-p多级目录)               |
| `rm -rf folder`       | 强制删除目录及内容（**慎用！**）         |
| `cp file1 file2`      | 复制文件(把1复制进2)[-r 递归复制整个文件夹] |
| `mv file1 file2`      | 移动/重命名文件                   |


### 2. 文件查看与编辑

```bash
cat filename      # 查看文件内容
less filename     # 分页查看（按 q 退出）
head -n 20 file   # 查看前20行
tail -f log.txt   # 实时查看日志文件
nano filename     # 简单文本编辑器
vim filename      # 高级编辑器（需学习）
```

- **Vim模式介绍**
  Vim文编辑器有不同的工作模式，在不同模式下，可执行不同的操作，主要模式有
  - **普通模式（Normal Mode）**：用于删除、复制、粘贴等基本操作。
  - **编辑模式（Insert Mode）**：用于编辑文本。
  - **命令行模式（Command Mode）**：用于执行命令，如保存、退出等。
  下图为各模式之间的切换方法
  <img src=“images/Vim模式介绍.drawio.svg” style=“zoom: 50%;” />

下面分别介绍各模式下的用法

- **编辑模式**
  编辑模式下，可进行正常的编辑操作，可在编辑模式下和其他模式下灵活切换，提高编辑效率。
- **一般模式**
  在这个模式中， 可以使用上下左右按键来移动光标，也开通过一些简单的操作来复制粘贴以及删除文本，具体操作如下
  - 光标操作

    | **快捷键**      | **操作** |
    | ------------ | ------ |
    | `shift+6(^)` | 移动到行头  |
    | `shift+4($)` | 移动到行尾  |
    | `shift+g`    | 移动到页尾  |
    | `gg`         | 移动到页头  |

  - 复制粘贴操作

    | **快捷键** | **操作**  |
    | ------- | ------- |
    | `yy`    | 复制光标当前行 |
    | `yw`    | 复制光标当前词 |
    | `p`     | 粘贴      |

  - 删除操作

    | **快捷键** | **操作**           |
    | ------- | ---------------- |
    | `dd`    | 删除光标当前行          |
    | `d n d` | 删除当前光标所处行及其以下共n行 |
    | `x`     | 删除当前光标处的一个字符     |

- **命令模式**
  命令模式下可通过一些命令实现存盘、退出、显示行号、搜索、批量替换等功能，具体命令如下

  | **命令**         | **操作**                       |
  | -------------- | ---------------------------- |
  | `:w`           | 保存                           |
  | `:q`           | 退出                           |
  | `:!`           | 强制执行                         |
  | `:set nu`      | 显示行号                         |
  | `:set nonu`    | 取消行号                         |
  | `/文本`          | 搜索文本，输入n：光标指向下一个，输入N：贯标指向上一个 |
  | `:nohl`        | 搜索文本后，匹配内容会高亮显示，该命令可取消高亮     |
  | `:s/old/new/g` | 在全局范围内使用new替换old内容           |




  


---

## 二、权限管理

### 文件权限解释

```
-rwxr-xr-x  user group  file
│││││││││
││││││└┴┴ 其他用户权限
││││└┴┴── 所属组权限
││└┴┴──── 文件所有者权限
└───────── 文件类型（-文件，d目录，l链接）
```

### 常用权限命令

```bash
chmod 755 file       # 设置权限 rwxr-xr-x
chmod +x script.sh   # 添加执行权限
chown user:group file # 修改所有者和组
sudo command         # 以 root 权限执行
```

---

## 三、系统管理

### 进程管理

```bash
ps aux | grep nginx    # 查找进程
top / htop             # 实时查看系统资源
kill -9 PID            # 强制结束进程
systemctl status sshd  # 查看服务状态
systemctl restart nginx # 重启服务
```

### 磁盘和内存

```bash
df -h              # 查看磁盘使用情况
du -sh folder      # 查看目录大小
free -h            # 查看内存使用
```

## **压缩归档相关**

1. **zip/unzip**
  `zip/unzip`可用于压缩和解压缩zip文件，使用方式如下
  - **基本语法**
    `zip [选项] XXX.zip 文件或路径` `unzip [选项] XXX.zip`
  - **选项说明**

    | **zip选项** | **功能** |
    | --------- | ------ |
    | -r        | 压缩目录   |


    | **unzip选项** | **功能**       |
    | ----------- | ------------ |
    | -d 目录       | 指定解压后文件的存放目录 |

  - **案例实操**
    - 压缩文件
      创建两个文件`file1.txt`和`file2.txt`，并将其压缩为`first.zip`
      ```
      [root@localhost ~]# vim file1.txt
      [root@localhost ~]# vim file2.txt

      [root@localhost ~]# zip first.zip file1.txt file2.txt

      ```
    - 压缩目录
      ```
      [root@lcoalhost ~]# zip -r hello.zip hello

      ```
    - 解压
      创建一个`zip`目录，并将`first.zip`中的内容解压到`zip`目录
      ```
      [root@lcoalhost ~]# mkdir zip
      [root@lcoalhost ~]# unzip first.zip -d zip/

      ```
2. **tar**
  `tar`可用于对文件进行归档（打包）和压缩，使用方式如下
  - **基本语法**
    打包：`tar [选项] -c -f 包名 文件1 文件2 文件3 ...`
    解包：`tar [选项] -x -f 包名 -C 指定目录`
  - **选项说明**

    | **选项** | **功能**               | &nbsp; |
    | ------ | -------------------- | ------ |
    | -c     | 打包                   | &nbsp; |
    | -x     | 解包                   | &nbsp; |
    | -z     | 打包的同时进行压缩（解包的时候进行解压） | &nbsp; |
    | -v     | 打包或解包时显示正在处理的文件信息    | &nbsp; |
    | -f 包名  | 指定打包后的文件名后者要解包的文件名   | &nbsp; |
    | -C 目录  | 解包到指定目录              | &nbsp; |

  - **案例实操**
    - 打包`file1.txt`和`file2.txt`到`first.tar`
      ```
      [root@lcoalhost ~]# tar -cvf first.tar file1.txt file2.txt

      ```
    - 打包并压缩`file1.txt`和`file2.txt`到`first.tar.gz`
      ```
      [root@lcoalhost ~]# tar -zcvf first.tar.gz file1.txt file2.txt

      ```
    - 解包并解压`first.tar.gz`到`tar`目录
      ```
      [root@lcoalhost ~]# mkdir tar
      [root@lcoalhost ~]# tar -zxvf first.tar.gz -C ./tar

      ```

## **5.7 安装应用相关**

---

## 四、网络相关

```bash
ip addr / ifconfig        # 查看 IP 地址
ping google.com           # 测试网络连通
netstat -tlnp / ss -tlnp  # 查看端口监听
curl -I http://example.com # 测试 HTTP 请求
wget url                  # 下载文件
```

---

## 五、软件包管理


| 系统                | 安装软件                                     | 更新系统                                  | 搜索软件               |
| ----------------- | ---------------------------------------- | ------------------------------------- | ------------------ |
| **Ubuntu/Debian** | `sudo apt install nginx`                 | `sudo apt update && sudo apt upgrade` | `apt search nginx` |
| **CentOS/RHEL**   | `sudo yum install nginx` / `dnf install` | `sudo yum update`                     | `yum search nginx` |
| **Arch**          | `sudo pacman -S nginx`                   | `sudo pacman -Syu`                    | `pacman -Ss nginx` |


---

## 六、常见问题排查

### 1. 命令找不到（command not found）

```bash
which command          # 查看命令路径
echo $PATH             # 查看环境变量
export PATH=$PATH:/new/path  # 临时添加路径
```

### 2. 磁盘空间满

```bash
df -h                  # 查看哪个分区满了
du -h / | sort -rh | head -20  # 找出大文件
# 清理建议：/var/log/ 日志、/tmp/ 临时文件、包缓存
```

### 3. 端口被占用

```bash
sudo lsof -i :8080     # 查看占用 8080 端口的进程
sudo kill -9 PID       # 结束进程
```

---

&nbsp;