   maven是由阿帕奇(apache)公司创建的用于解决依赖管理与项目构建的工具。

  项目核心配置文件：pom.xml

```
maven的配置文件路径：安装目录/config/logging/setting.xml 
```

  localrepository标签：本地仓库位置，与html的注释相同，需要将标签复制出注释修改才能生效，默认在用户/.m2目录下

  mirror：镜像网站位置。其中还有 id  标识镜像   mirrorOf指定哪些仓库使用该镜像*表示所有  name  镜像名字  url  镜像地址

  profile：jdk版本配置

```
创建Maven项目的命令：
```

mvn archetype:generate -DgroupId=com.example -DartifactId=my-project -DarchetypeArtifactId=maven-archetype-quickstart   **=后面的字符都需要"“**

Maven 创建项目的基本命令是 mvn archetype:generate，常用参数包括：

-DgroupId: 指定项目的组 ID，通常使用反向域名格式（如 com.example）。

-DartifactId: 指定项目的 artifact ID，即项目名称。

-DarchetypeArtifactId：指定项目模板类型

-Dversion: 指定项目的初始版本号，默认为 1.0-SNAPSHOT。

-DinteractiveMode=false: 禁用交互模式，使命令行自动完成。

IDEA中的Maven指令

validate  验证项目是否准确，且所有必要信息都是可用的

deploy  上传至私服仓库

site 将必要信息生成一个静态网站

```
maven仓库的坐标：Maven仓库的坐标通常由三个部分组成：groupId、artifactId 和 version。它们共同标识一个依赖项的唯一位置。同时**这三个也能唯一表识一个jar包，用于在仓库中寻找jar包。mvnrepository网站提供jar包查找服务。**
```

   依赖管理：依赖范围，添加依赖(mvnrepoaitory)，依赖传递(写在pom里的是直接依赖，直接依赖再依赖其他jar包为间接依赖，如springframework还依赖其他的包，**只有compile会传递**)，依赖冲突(最短路径优先，先声明优先，exclusions标签排除，optional标签标记依赖可选)，依赖继承(父工程有的子工程都有，不管是不是compile)

    父子工程：创建一个parent结构的maven项目，将打包方式改为pom，再在该工程目录下正常创建子模块，pom多了个parent标签，若创建多个子模块则会有models标签表示子模块的聚合。可用dependencyManagement标签管理父工程要继承给子工程的依赖，需要时只要在子工程中定义dependency标签(只要写前两个ID即可)。可以使用properties标签定义公共常量属性，定义时用<spring.version>  <>使用时${spring.version}

   私服仓库：使用nexus配置，需要更改mirrors标签中的属性，sever中的属性作为不允许匿名访问时的账密

   快照上传与正式上传：配置与版本(是否有snapshot)，快照允许覆盖(测试中的团队研发，修改多)，正式不推荐覆盖

## 我来为您介绍Maven的 ，常用命令：

一、基础命令

 命令 	 说明 	
 `mvn -v` 	 查看Maven版本 	
 `mvn -h` 	 查看帮助信息 	

二、构建生命周期命令

 命令 	 说明 	
 `mvn clean` 	 清理target目录 	
 `mvn compile` 	 编译源代码 	编译后为target目录  
 `mvn test` 	 运行测试 	
 `mvn package` 	 打包项目（jar/war） 	
 `mvn install` 	 打包并安装到本地仓库 	
 `mvn deploy` 	 部署到远程仓库 	

三、组合命令

```bash
# 最常用的组合：清理并打包
mvn clean package

# 跳过测试打包
mvn clean package -DskipTests

# 清理、编译、测试、打包、安装
mvn clean install

# 强制更新依赖后打包
mvn clean package -U
```

四、依赖相关命令

 命令 	 说明 	
 `mvn dependency:tree` 	 查看依赖树 	
 `mvn dependency:list` 	 列出所有依赖 	
 `mvn dependency:analyze` 	 分析依赖（找出未使用/缺失的依赖） 	

五、其他实用命令

 命令 	 说明 	
 `mvn site` 	 生成项目站点文档 	
 `mvn help:effective-pom` 	 查看有效POM 	
 `mvn help:effective-settings` 	 查看有效settings 	
 `mvn archetype:generate` 	 创建Maven项目 	

六、常用参数

 参数 	 说明 	
 `-DskipTests` 	 跳过测试执行，但编译测试代码 	
 `-Dmaven.test.skip=true` 	 完全跳过测试（不编译不执行） 	
 `-U` 	 强制更新快照依赖 	
 `-o` 	 离线模式（不联网） 	
 `-q` 	 静默模式（只输出错误） 	
 `-X` 	 调试模式（详细输出） 	
 `-P <profile>` 	 激活指定profile 	

七、示例

```bash
# 创建Spring Boot项目
mvn archetype:generate -DgroupId=com.example -DartifactId=demo -DarchetypeArtifactId=maven-archetype-quickstart

# 指定JDK版本打包
mvn clean package -Dmaven.compiler.source=11 -Dmaven.compiler.target=11

# 使用生产环境profile打包
mvn clean package -P prod
```

## 简介

我来为您系统梳理Maven的核心知识点：

一、Maven概述

定义：Maven是Apache开源的项目管理工具，基于项目对象模型（POM）概念

核心功能：

• 项目构建（编译、测试、打包、部署）

• 依赖管理

• 项目信息管理

---

二、核心概念

1.POM（Project Object Model）

```xml
<project>
    <!-- 项目坐标（唯一标识） -->
    <groupId>com.company</groupId>      <!-- 组织/公司 -->
    <artifactId>my-project</artifactId> <!-- 项目名 -->
    <version>1.0.0</version>             <!-- 版本 -->
    <packaging>jar</packaging>           <!-- 打包方式：jar/war/pom -->
</project>
```

2.版本规范

 版本类型 	 示例 	 说明 	
 快照版本 	 `1.0.0-SNAPSHOT` 	 开发中，不稳定 	
 发布版本 	 `1.0.0` 	 稳定发布 	
 里程碑版 	 `1.0.0-M1` 	 Milestone 	
 预览版 	 `1.0.0-RC1` 	 Release Candidate 	

3.仓库体系

```
本地仓库 → 私服(Nexus/Artifactory) → 中央仓库
  ↑___________________________________________|
```

 仓库类型 	 说明 	
 本地仓库 	 `~/.m2/repository`，默认存放下载的依赖 	～指的是用户目录  
 私服 	 公司内部仓库，代理+私有部署 	一般常用搭建私服工具nexus  
 中央仓库 	 Maven官方仓库 [https://repo.maven.apache.org](https://repo.maven.apache.org) 	

---

三、依赖管理

1.依赖声明

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <version>2.7.0</version>
        
        <!-- 依赖范围 -->
        <scope>compile</scope>
        
        <!-- 排除传递依赖 -->
        <exclusions>
            <exclusion>
                <groupId>commons-logging</groupId>
                <artifactId>commons-logging</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
</dependencies>
```

2.依赖范围（Scope）

 scope 	 编译 	 测试 	 运行 	 打包 	 典型场景 	
 compile 	 ✓ 	 ✓ 	 ✓ 	 ✓ 	 默认，如spring-core 	
 provided 	 ✓ 	 ✓ 	 ✗ 	 ✗ 	 容器提供，如servlet-api 	
 runtime 	 ✗ 	 ✓ 	 ✓ 	 ✓ 	 运行时需要，如JDBC驱动 	
 test 	 ✗ 	 ✓ 	 ✗ 	 ✗ 	 测试框架，如junit 	
 system 	 ✓ 	 ✓ 	 ✓ 	 ✓ 	 本地系统路径（不推荐） 	

3.依赖传递与冲突

```
A → B → C (v2.0)
A → D → C (v1.0)

结果：使用C的v2.0（最短路径优先）
```

解决冲突：

• 路径最近者优先

• 路径相同，先声明者优先

---

四、构建生命周期

三套独立生命周期

 生命周期 	 阶段（常用） 	 用途 	
 **clean** 	 pre-clean → **clean** → post-clean 	 清理项目 	
 **default** 	 validate → compile → test → **package** → verify → **install** → **deploy** 	 构建部署 	
 **site** 	 pre-site → **site** → post-site → site-deploy 	 生成站点 	

生命周期阶段调用

```bash
mvn package    # 执行package及之前所有阶段
mvn install    # 执行install及之前所有阶段
```

---

五、插件机制

插件与目标

```xml
<!-- 编译插件 -->
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.8.1</version>
            <configuration>
                <source>11</source>
                <target>11</target>
            </configuration>
        </plugin>
    </plugins>
</build>
```

 常用插件 	 目标 	 绑定阶段 	
 maven-compiler-plugin 	 compile 	 compile 	
 maven-surefire-plugin 	 test 	 test 	
 maven-jar-plugin 	 jar 	 package 	
 maven-install-plugin 	 install 	 install 	
 maven-deploy-plugin 	 deploy 	 deploy 	

---

六、聚合与继承

1.聚合（多模块项目）

```xml
<!-- 父POM：packaging必须为pom -->
<packaging>pom</packaging>

<modules>
    <module>module-a</module>
    <module>module-b</module>
</modules>
```

2.继承（parent）

```xml
<!-- 子模块继承父POM -->
<parent>
    <groupId>com.company</groupId>
    <artifactId>parent-project</artifactId>
    <version>1.0.0</version>
</parent>

<!-- 子模块只需声明artifactId，groupId和version继承 -->
<artifactId>child-module</artifactId>
```

3.依赖管理（统一管理版本）

```xml
<!-- 父POM中声明，子模块不指定version即可继承 -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
            <version>2.7.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

七、Profile多环境配置

```xml
<profiles>
    <!-- 开发环境 -->
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <env>dev</env>
            <db.url>jdbc:mysql://localhost:3306/dev</db.url>
        </properties>
    </profile>
    
    <!-- 生产环境 -->
    <profile>
        <id>prod</id>
        <properties>
            <env>prod</env>
            <db.url>jdbc:mysql://prod-server:3306/prod</db.url>
        </properties>
    </profile>
</profiles>
```

激活方式：

```bash
mvn clean package -P prod          # 命令行激活
mvn clean package -Denv=prod       # 属性激活
```

---

八、settings.xml配置

位置：`~/.m2/settings.xml`（用户级）或`${MAVEN_HOME}/conf/settings.xml`（全局）

```xml
<settings>
    <!-- 本地仓库路径 -->
    <localRepository>/path/to/repo</localRepository>
    
    <!-- 私服认证 -->
    <servers>
        <server>
            <id>nexus-releases</id>
            <username>admin</username>
            <password>xxx</password>
        </server>
    </servers>
    
    <!-- 镜像配置（阿里云加速） -->
    <mirrors>
        <mirror>
            <id>aliyun</id>
            <name>Aliyun Maven</name>
            <url>https://maven.aliyun.com/repository/public</url>
            <mirrorOf>central</mirrorOf>
        </mirror>
    </mirrors>
    
    <!-- 默认profile -->
    <profiles>...</profiles>
</settings>
```

---

九、最佳实践

 实践 	 说明 	
 版本锁定 	 使用`<dependencyManagement>`统一管理 	
 依赖分析 	 定期运行`mvn dependency:analyze`清理无用依赖 	
 私有仓库 	 搭建Nexus/Artifactory，不直接依赖中央仓库 	
 CI/CD集成 	 `mvn clean deploy`自动化部署 	
 版本规范 	 生产环境禁止依赖SNAPSHOT版本 	

---

十、与Gradle对比

 特性 	 Maven 	 Gradle 	
 配置方式 	 XML 	 Groovy/Kotlin DSL 	
 灵活性 	 约定优于配置 	 高度可定制 	
 构建速度 	 较慢 	 更快（增量构建） 	
 学习曲线 	 平缓 	 较陡 	
 社区生态 	 成熟广泛 	 现代活跃 	

需要深入了解哪个部分？例如插件开发、Nexus私服搭建、或具体的问题排查？