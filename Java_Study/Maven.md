   maven是由阿帕奇(apache)公司创建的用于解决依赖管理与项目构建的工具。

  项目核心配置文件：pom.xml

```
maven的配置文件路径：安装目录/config/logging/setting.xml 
```

  localrepository标签：本地仓库位置，与html的注释相同，需要将标签复制出注释修改才能生效，默认在用户/.m2目录下

  mirror：镜像网站位置。其中还有 id  标识镜像   mirrorOf指定哪些仓库使用该镜像*表示所有  name  镜像名字  url  镜像地址

  profile：jdk版本配置

    创建Maven项目的命令：

mvn archetype:generate -DgroupId=com.example -DartifactId=my-project -DarchetypeArtifactId=maven-archetype-quickstart   **=后面的字符都需要"“**

Maven 创建项目的基本命令是 mvn archetype:generate，常用参数包括：

-DgroupId: 指定项目的组 ID，通常使用反向域名格式（如 com.example）。

-DartifactId: 指定项目的 artifact ID，即项目名称。

-DarchetypeArtifactId：指定项目模板类型

-Dversion: 指定项目的初始版本号，默认为 1.0-SNAPSHOT。

-DinteractiveMode=false: 禁用交互模式，使命令行自动完成。