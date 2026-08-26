# 仓库管理系统

使用了前后端分离vue+ springboot

## SpringBoot

### 1.创建项目

选择组件Spring Web,Lombok,MySQL Driver

创建成功后，在包中创建一个controller包，用以编写Controller，先简单创建一个controller，编写一个方法@GetMapping ，然后访问localhost：8080

然后创建一个Git，点击管理远程仓库，把对应的SSH编码输入后完成关联。

### 2.添加mybatis-plus

```
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.16</version>
</dependency>
```

可以在官网中查看，添加完成后点击maven的刷新。

mybatis-plus继承并增强了maybatis的功能，它通过注释的方式实现实体映射，就不需要配置映射文件了

### 3.新建数据库

新建一个wms数据库

#### 新建usaer表

```
create table user
(
    id       int auto_increment comment '主键'
        primary key,
    no       varchar(20)            null comment '账号',
    name     varchar(100)           not null comment '名字',
    password varchar(20)            not null comment '密码',
    age      int                    null,
    sex      int                    null comment '性别',
    phone    varchar(20)            null comment '电话',
    role_id  int                    null comment '0超级管理员 1管理员 2普通用户',
    isValid  varchar(4) default 'Y' null comment 'Y有效,其他无效'
)
    charset = utf8;

```

#### 配置aplication.properties

配置端口

```
spring.application.name=wms_SpringBoot

server.port: 8090



spring.datasource.url=jdbc:mysql://localhost:3306/wms?characterEncoding=utf-8
spring.datasource.username=root（账户）
spring.datasource.password=zjp123456（密码）
```

**!!!注意: 括号记得删除,否则会出现不知名错误**

**如果你暂时不想用数据库可以使用如下代码,**在启动类上临时排除数据源自动配置

@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})

@MapperScan("org.wms.wms_springboot.mapper")

public class WmsSpringBootApplication { ... }

#### 4.编写基础测试

创建构架mapper,entity,controller,service

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/160d0f0c-5152-4a3f-a7d8-38eea8e0e3f5.png)

#### 编写实体类

> package org.wms.wms_springboot.entity;
>
> import com.baomidou.mybatisplus.annotation.IdType;
> import com.baomidou.mybatisplus.annotation.TableField;
> import com.baomidou.mybatisplus.annotation.TableId;
> import com.baomidou.mybatisplus.annotation.TableName;
> import java.io.Serializable;
>
> import lombok.Data;
> import lombok.Getter;
> import lombok.Setter;
>
> /**
>
> - &nbsp;
> - &nbsp;
> - &nbsp;
> - &nbsp;
> - @author wms
> - @since 2026-03-28
>  */
> @Data
> @TableName("user")
> public class User implements Serializable {
>    private static final long serialVersionUID = 1L;
>    /**
>   - 主键
>     */
>    @TableId(value = "id", type = IdType.AUTO)
>    private Integer id;
>    /**
>   - 账号
>     */
>    @TableField("no")
>    private String no;
>    /**
>   - 名字
>     */
>    @TableField("name")
>    private String name;
>    /**
>   - 密码
>     */
>    @TableField("password")
>    private String password;
>    @TableField("age")
>    private Integer age;
>    /**
>   - 性别
>     */
>    @TableField("sex")
>    private Integer sex;
>    /**
>   - 电话
>     */
>    @TableField("phone")
>    private String phone;
>    /**
>   - 0超级管理员 1管理员 2普通用户
>     */
>    @TableField("role_id")
>    private Integer roleId;
>    /**
>   - Y有效,其他无效
>     */
>    @TableField("isValid")
>    private String isValid;
>
> }

implements Serializable 表示 User 类实现了 Serializable 接口，使对象可以被序列化。这样对象就能转换为字节流，支持网络传输、会话持久化和缓存存储等操作

serialVersionUID 是序列化版本号标识，用于验证序列化对象与当前类的版本兼容性。设置为固定值 1L 可避免因编译器自动生成导致的版本不一致问题，确保反序列化成功

初始编写

```
@TableName("user")
@Data
public class User {
    private int id;
    private String no;
    private String name;
    private String password;
    private int age;
    private int sex;
    private int roleId;
    private String phone;
    @TableField("isValid")
    private String isValid;
}
```

```
@TableName("user") 表示实体类的User与数据库表名user的映射,不写也行,User在查找时会自动变为小写的.

@TableField("isValid") 此注解用来解决实体类属性与数据库表名的命名方式不同问题(实体类中的驼峰实际上在数据库中对应的是_v,实体类属性名如果带有下划线，MyBatis-Plus 默认不会自动把下划线转成驼峰，也不会自动去掉下划线。
查询后，实体对象的属性值仍然保持你定义的名称)
```

### @Data 注解的作用（Lombok 提供）

- @Getter + @Setter：生成所有字段的 get/set 方法
- @ToString：生成 toString 方法
- @EqualsAndHashCode：生成 equals 和 hashCode 方法
- @RequiredArgsConstructor：生成带 final 字段的构造方法
- 使用 @Data 后，你**不需要手动写** getter/setter，代码会非常简洁。

#### mapper层

```
package org.wms.wms_springboot.mapper;

import com.baomidou.mybatisplus.core.mapper.BaseMapper;
import org.apache.ibatis.annotations.Mapper;
import org.wms.wms_springboot.entity.User;

import java.util.List;
@Mapper
public interface UserMapper extends BaseMapper<User> {
     public List<User> selectAll();
}

```

问题

> 类型形参 'org.wms.wms_springboot.mapper.UserMapper' 不在其界限内；应扩展 'com.baomidou.mybatisplus.core.mapper.BaseMapper'

该问题为定义UserMapper时未正确继承BaseMapper或继承时泛型参数写错了

> userService in org.wms.wms_springboot.controller.HelloController required a bean of type 'org.wms.wms_springboot.mapper.UserMapper' that could not be found.

Spring 容器在注入 HelloController 中的 userService 时，发现需要一个类型为org.wms.wms_springboot.mapper.UserMapper 的 Bean，但没有找到。

根本原因：MyBatis-Plus 的 Mapper 接口（UserMapper）没有被 Spring 扫描并注册为 Bean。

解决方法:在启动类上添加MapperScan(包名)注解

```
@SpringBootApplication
@MapperScan("org.wms.wms_springboot.mapper")//解决mapper的bean未被发现问题
public class WmsSpringBootApplication {

    public static void main(String[] args) {
        SpringApplication.run(WmsSpringBootApplication.class, args);
    }

}

```

> Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.  
> Reason: Failed to determine a suitable driver class

Spring Boot（包括 Spring Boot 4）启动时会自动尝试配置 DataSource（数据库连接池）。  
因为你的项目中引入了 mybatis-plus-spring-boot4-starter（它依赖 MyBatis + 数据源自动配置），但 application.yml（或 .properties）中没有正确配置 spring.datasource.url，Spring Boot 找不到数据库连接信息

解决方法:使用properties风格的编码就行

#### service层

先定义一个接口再进行实现

```
public interface UserService extends IService<User> {
    public List<User> selectAll();

} 

UserServiceImpl

package org.wms.wms_springboot.service.Impl;

import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import jakarta.annotation.Resource;
import org.springframework.stereotype.Service;
import org.wms.wms_springboot.entity.User;
import org.wms.wms_springboot.mapper.UserMapper;
import org.wms.wms_springboot.service.UserService;

import java.util.List;

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {
    @Resource
    private UserMapper userMapper;
    @Override
    public List<User> selectAll() {
        return userMapper.selectAll();
    }
}


```

推荐在 Mapper 和 Service 层用 @Resource，Controller 层用 @Autowired 或 @Resource 均可


| 特性              | `@Autowired`    | `@Resource`        |
| --------------- | --------------- | ------------------ |
| 来源              | Spring 提供       | JDK 提供（Spring 支持）  |
| 注入方式            | 默认按 **类型** 注入   | 默认按 **名称** 注入      |
| 失败时行为           | 必须找到，否则报错       | 按名称找不到时，再按类型查找     |
| 支持 `@Qualifier` | 支持              | 不支持（可通过 name 属性指定） |
| 推荐场景            | 按类型注入（接口只有一个实现） | 按 Bean 名称注入        |


#### controller层

编写接口路径,注入服务层对象,方便调用服务层业务

```
@RestController
public class HelloController {
    @GetMapping
    public String hello() {
        return "Hello World";
    }
    @Autowired
    private UserService userService;
     @GetMapping("/list")
    public List<User> list() {
         return userService.list();
     }
}
```

编写完成后进行测试,别忘了你改了端口.

### 4.自定义SQL查询方法

在controller中提出,在service中声明并调用mapper对象实现,在mapper中声明并实现,实现的方法是创建一个新的xml配置文件,UserMapper.xml

先向文件中添加配置头

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="org.wms.wms_springboot.mapper.UserMapper">
    <!-- SQL 语句定义 -->
</mapper>
```


| **部分**                                        | **说明**                           |
| --------------------------------------------- | -------------------------------- |
| `<?xml version="1.0" encoding="UTF-8" ?>`     | XML 声明，指定版本和编码                   |
| `<!DOCTYPE mapper>`                           | 文档类型声明，表明这是 mapper 文件            |
| `PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"` | DTD 公共标识符                        |
| `http://mybatis.org/dtd/mybatis-3-mapper.dtd` | DTD 文件 URL（联网验证用）                |
| `<mapper namespace="">`                       | 根元素，namespace 必须对应 Mapper 接口全限定名 |


SQL的语句定义与mybatis的statement相同,<操作标签 id=  resultType=实体类全限定名>sql语句</>

### 4.使用代码生成器生成代码

## !!! 重点关注springboot,mybatis的版本与依赖配置问题,有的依赖在升级后改了名

> Boot 2 时代：
>
> javax + Swagger2 + MyBatis-Plus 3.4
>
> Boot 3 时代：
>
> jakarta + OpenAPI3 + MyBatis-Plus 3.5
>
> ==只有纯Spring才会使用如下依赖,一般都是web,在SpringBoot中使用会报错 version is missing==
>
> ```
> <dependency>
>     <groupId>org.springframework.boot</groupId>
>     <artifactId>spring-boot-starter-webmvc</artifactId>
> </dependency>
> ```

新版:

配置文件,主要关注SP与mybatis的版本,及openapi包的使用

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>org.wms</groupId>
    <artifactId>wms_SpringBoot</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>wms_SpringBoot</name>
    <description>wms_SpringBoot</description>
    <url/>
    <licenses>
        <license/>
    </licenses>
    <developers>
        <developer/>
    </developers>
    <scm>
        <connection/>
        <developerConnection/>
        <tag/>
        <url/>
    </scm>
    <properties>
        <java.version>17</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
            <version>3.5.16</version>
        </dependency>


        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>


        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-generator</artifactId>
            <version>3.5.5</version>
        </dependency>
        <dependency>
            <groupId>org.freemarker</groupId>
            <artifactId>freemarker</artifactId>
            <version>2.3.30</version>
        </dependency>
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.3.0</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>

```

代码生成器源码(FastAutoGenerator):

```
package org.wms.wms_springboot.common;

import com.baomidou.mybatisplus.generator.FastAutoGenerator;
import com.baomidou.mybatisplus.generator.config.OutputFile;
import com.baomidou.mybatisplus.generator.engine.FreemarkerTemplateEngine;

import java.util.Collections;

public class CodeGenerator {

    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/wms?useUnicode=true&characterEncoding=UTF-8&useSSL=false";
        String username = "root";
        String password = "zjp123456";

        FastAutoGenerator.create(url, username, password)
                // 全局配置
                .globalConfig(builder -> {
                    builder.author("wms") // 作者
                            .outputDir(System.getProperty("user.dir") + "/wms_SpringBoot/src/main/java") // 输出路径
                            .disableOpenDir(); // 不自动打开文件夹
                })

                // 包配置
                .packageConfig(builder -> {
                    builder.parent("org.wms.wms_springboot") // 父包名
                            .entity("entity")
                            .mapper("mapper")
                            .service("service")
                            .serviceImpl("service.Impl")
                            .controller("controller")
                            // mapper.xml 生成路径
                            .pathInfo(Collections.singletonMap(
                                    OutputFile.xml,
                                    System.getProperty("user.dir") + "/wms_SpringBoot/src/main/resources/mapper"
                            ));
                })

                // 策略配置
                .strategyConfig(builder -> {
                    builder
                            // 👉 改成你的表名（重点）
                            .addInclude("user")
                            // 实体配置
                            .entityBuilder()
                            .enableLombok()
                            .enableTableFieldAnnotation()
                            // Controller配置
                            .controllerBuilder()
                            .enableRestStyle()
                            // Mapper配置
                            .mapperBuilder()
                            .enableMapperAnnotation();
                })

                // 使用 freemarker 引擎
                .templateEngine(new FreemarkerTemplateEngine())

                .execute();
    }
}
```

旧版(舍弃):

代码生成器只生成一个模板,方法与接口还是要自己写,要记得在UserMapper中添加@Mapper

添加依赖generator,freemarker,Springdoc

**注意:springboot4不适应旧的代码生成器使用时generator需要用**3.5.5,不需要swagger

此处进行了降级,使用mybatis 3.4.1


| 版本    | 生成器写法                                 |
| ----- | ------------------------------------- |
| 3.4.x | AutoGenerator（旧）                      |
| 3.5.x | FastAutoGenerator（新）没有InjectionConfig |


```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <!-- ✅ 降级到稳定版本 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
    </parent>

    <groupId>org.wms</groupId>
    <artifactId>wms_SpringBoot</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>

        <!-- ✅ MyBatis-Plus（统一版本） -->
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-boot-starter</artifactId>
            <version>3.4.1</version>
        </dependency>

        <!-- ✅ 代码生成器（必须同版本） -->
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-generator</artifactId>
            <version>3.4.1</version>
        </dependency>

        <!-- 模板引擎 -->
        <dependency>
            <groupId>org.freemarker</groupId>
            <artifactId>freemarker</artifactId>
        </dependency>

        <!-- Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- MySQL -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Lombok -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- ✅ Springdoc -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.3.0</version>
        </dependency>

        <!-- test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <!-- 编译插件 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
            </plugin>

            <!-- Spring Boot -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>

        </plugins>
    </build>

</project>
```

获取代码生成器(在官网给出的实例代码上进行修改)

步骤是

### 详细配置说明（对应你代码中的关键部分）

1. **全局配置（GlobalConfig）**
  - 设置代码输出目录（使用 user.dir指的是项目根目录）
  - 设置作者、是否覆盖文件、是否打开目录、Swagger 等
2. **数据源配置（DataSourceConfig）**
  - 数据库连接 URL、驱动、用户名、密码
3. **包配置（PackageConfig）**
  - 设置父包名 + 各模块包名（entity、mapper、service 等）
4. **自定义配置（InjectionConfig + FileOutConfig）**
  - 自定义 Mapper XML 文件的输出路径
5. **模板配置（TemplateConfig）**
  - 控制使用哪些模板，禁用默认 XML（让自定义接管）
6. **策略配置（StrategyConfig）**
  - 命名策略、Lombok、RestController、表名前缀、要生成的表名等
7. **执行生成**
  - 设置模板引擎并调用 mpg.execute()

**一般只需要修改前三个即可**

```

```

```
package org.wms.wms_springboot.common;
import com.baomidou.mybatisplus.core.exceptions.MybatisPlusException;
import com.baomidou.mybatisplus.core.toolkit.StringPool;
import com.baomidou.mybatisplus.core.toolkit.StringUtils;
import com.baomidou.mybatisplus.generator.AutoGenerator;
import com.baomidou.mybatisplus.generator.InjectionConfig;
import com.baomidou.mybatisplus.generator.config.*;
import com.baomidou.mybatisplus.generator.config.po.TableInfo;
import com.baomidou.mybatisplus.generator.config.rules.NamingStrategy;
import com.baomidou.mybatisplus.generator.engine.FreemarkerTemplateEngine;
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;
public class CodeGenerator {
    /**
     * <p>
     * 
读取控制台内容
     * </p>
     */
    public static String scanner(String tip) {
        Scanner scanner = new Scanner(System.in);
        StringBuilder help = new StringBuilder();
        help.append("请输⼊" + tip + "：");
        System.out.println(help.toString());
        if (scanner.hasNext()) {
            String ipt = scanner.next();
            if (StringUtils.isNotBlank(ipt)) {
                return ipt;
            }
        }
        throw new MybatisPlusException("请输⼊正确的" + tip + "！");
    }
    /**
     * 
操作步骤：
     *  1.修改数据源包括地址密码信息，对应代码标记：⼀、 下同
     *  2.模块配置，可以修改包名
     *  3.修改模板（这步可忽略）
     * @param args
     */
    public static void main(String[] args) {
        //代码⽣成器
        AutoGenerator mpg = new AutoGenerator();
        //全局配置
        GlobalConfig gc = new GlobalConfig();
        String projectPath = System.getProperty("user.dir")+"/wms_SpringBoot";
        //代码生成位置，user.dir代表当前 Java 进程的启动目录（工作目录），一般为根目录或最顶层文件夹
        gc.setOutputDir(projectPath + "/src/main/java");
        gc.setAuthor("wms");
        gc.setOpen(false);
        gc.setSwagger2(true); //实体属性 Swagger2 注解
        gc.setBaseResultMap(true);// XML ResultMap
        gc.setBaseColumnList(true);// XML columList
        //去掉service接⼝⾸字⺟的I, 如DO为User则叫UserService
        gc.setServiceName("%sService");
        mpg.setGlobalConfig(gc);
        //数据源配置⼀、修改数据源
        DataSourceConfig dsc = new DataSourceConfig();
        // 
        dsc.setUrl("jdbc:mysql://localhost:3306/wms?useUnicode=true&characterEncoding=UTF-8&useSSL=false&serverTimezone=Asia/Shanghai");
        // dsc.setSchemaName("public");
        dsc.setDriverName("com.mysql.cj.jdbc.Driver");
        dsc.setUsername("root");
        dsc.setPassword("zjp123456");
        mpg.setDataSource(dsc);
        //包配置
        PackageConfig pc = new PackageConfig();
        //pc.setModuleName(scanner("模块名"));
        // ⼆、模块配置
        pc.setParent("org.wms.wms_springboot")//源根目录
            .setEntity("entity")
            .setMapper("mapper")
            .setService("service")
            .setServiceImpl("service.Impl")
            .setController("controller");
        mpg.setPackageInfo(pc);
        // ⾃定义配置
        InjectionConfig cfg = new InjectionConfig() {
            @Override
            public void initMap() {
                // to do nothing
            }
        };
        //如果模板引擎是 freemarker
        String templatePath = "templates/mapper.xml.ftl";
        //如果模板引擎是 velocity
        // String templatePath = "/templates/mapper.xml.vm";
        // ⾃定义输出配置
        List<FileOutConfig> focList = new ArrayList<>();
        // ⾃定义配置会被优先输出
        focList.add(new FileOutConfig(templatePath) {
            @Override
            public String outputFile(TableInfo tableInfo) {
                // ⾃定义输出⽂件名 ， 如果你 Entity 设置了前后缀、此处注意 xml 的名称会跟着发⽣变化！！
                return projectPath + "/src/main/resources/mapper/" + pc.getModuleName()
                        + "/" + tableInfo.getEntityName() + "Mapper" + 
StringPool.DOT_XML;
            }
        });
        /*
        cfg.setFileCreate(new IFileCreate() {
            @Override
            public boolean isCreate(ConfigBuilder configBuilder, FileType fileType, 
String filePath) {
                // 
判断⾃定义⽂件夹是否需要创建
                checkDir("调⽤默认⽅法创建的⽬录，⾃定义⽬录⽤");
                if (fileType == FileType.MAPPER) {
                    // 
已经⽣成 mapper ⽂件判断存在，不想重新⽣成返回 false
                    return !new File(filePath).exists();
                }
                // 
允许⽣成模板⽂件
                return true;
            }
        });
        */
        cfg.setFileOutConfigList(focList);
        mpg.setCfg(cfg);
        //配置模板
        TemplateConfig templateConfig = new TemplateConfig();
        //三、修改模板配置⾃定义输出模板
        //指定⾃定义模板路径，注意不要带上.ftl/.vm, 会根据使⽤的模板引擎⾃动识别
        // 
        /*templateConfig.setEntity("templates/entity2.java");
        templateConfig.setService("templates/service2.java");
        templateConfig.setController("templates/controller2.java");
        templateConfig.setMapper("templates/mapper2.java");
        templateConfig.setServiceImpl("templates/serviceimpl2.java");*/
        templateConfig.setXml(null);
        mpg.setTemplate(templateConfig);
        //策略配置
        StrategyConfig strategy = new StrategyConfig();
        strategy.setNaming(NamingStrategy.underline_to_camel);
        strategy.setColumnNaming(NamingStrategy.underline_to_camel);
        // strategy.setSuperEntityClass("你⾃⼰的⽗类实体,没有就不⽤设置!");
        //strategy.setSuperEntityClass("BaseEntity");
        strategy.setEntityLombokModel(true);
        strategy.setRestControllerStyle(true);
        //公共⽗类
        //strategy.setSuperControllerClass("BaseController");
        // strategy.setSuperControllerClass("你⾃⼰的⽗类控制器,没有就不⽤设置!");
        //写于⽗类中的公共字段
        // strategy.setSuperEntityColumns("id");
        strategy.setInclude(scanner("表名，多个英⽂逗号分割").split(","));
        strategy.setControllerMappingHyphenStyle(true);
        //strategy.setTablePrefix(pc.getModuleName() + "_");
        //忽略表前缀tb_,⽐如说tb_user,直接映射成user对象
        //四、注意是否要去掉表前缀
        //strategy.setTablePrefix("tb_");
        mpg.setStrategy(strategy);
        mpg.setTemplateEngine(new FreemarkerTemplateEngine());
        mpg.execute();
    }
}
```

配置完之后将原文件删除,运行生成器代码,根据生成器的指引输入相关信息,生成器会根据相关信息,套用模板生成各层代码

**!!!!问题**

**1.**

> Loading class com.mysql.jdbc.Driver'. This is deprecated. The new driver class is com.mysql.cj.jdbc.Driver'. The driver is automatically registered via the SPI and manual loading of the driver class is generally unnecessary.

### 问题原因

从 **MySQL Connector/J 8.0** 开始，官方将驱动类名从 com.mysql.jdbc.Driver **废弃**，改为了 com.mysql.cj.jdbc.Driver。  
旧的驱动类虽然还能用，但会一直打印这个警告信息。只要将其修改了就行

2.使用时会遇到springboot版本与mybatis版本问题

需要根据配置更改为使用较稳定的版本

> 3.Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.11.0:compile (default-compile) on project wms_SpringBoot: Resolution of annotationProcessorPath dependencies failed: version can neither be null, empty nor blank -> [Help 1]

这个错误表示 Maven 编译插件在解析 `annotationProcessorPath` 依赖时失败了，原因是某个依赖的 **version 为空、空字符串或空白**。只要如图类似操作即可,这一问题可能会导致前端报错500或者返回一个空json.

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.11.0</version>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>1.18.30</version>  <!-- 必须指定版本 -->
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

### 6.实现增删查改

初步

```
 @Autowired
    private UserService userService;
    // 新增
    @PostMapping("/save")
        public boolean save(@RequestBody User user) {
        return userService.save(user);
    }
    //修改
    @PostMapping("/mod")
    public boolean mod(@RequestBody User user){
        return userService.updateById(user);
    }
    //新增或修改
    @PostMapping("/SaveorMod")
    public boolean saveOrmod(@RequestBody User user){
        return userService.saveOrUpdate(user);
    }
    //删除
    @GetMapping("/delete")
    public boolean delete(Integer id){
        return userService.removeById(id);
    }

    //查询（模糊、匹配）
    @PostMapping("/ListP")
    public List<User> listP(@RequestBody User user){

        LambdaQueryWrapper<User> lambdaQueryWrapper = new LambdaQueryWrapper<>();
        lambdaQueryWrapper.like(User::getName,user.getName());

        return userService.list(lambdaQueryWrapper);
    }
```

LambdaQueryWrapper 是 **MyBatis-Plus** 框架中的一个核心工具类。

简单来说，它的作用是：**让你用 Java 代码（Lambda 表达式）来编写 SQL 的查询条件，而不是写死 SQL 字符串。会自动帮你编写sql代码，你只需要传参数就行，返回的是一个用户列表，被调用的对象接收。**

```
  User::getName是其调用实体类的方法，用于确定查询字段，会被自动转换为对应的数据库表列名

   user.getName()是从前端传入的user对象中获得对应的值
```

**常用**

```
 **eq**: 等于 (=)        完全相同
```

- **ne**: 不等于 (<>)
- **gt**: 大于 (>)
- **ge**: 大于等于 (>=)
- **lt**: 小于 (<)
- **le**: 小于等于 (<=)
- **like**: 模糊查询 (LIKE '%val%')    只要有包含前端传入的字符就符合
- **between**: 范围查询 (BETWEEN ? AND ?)
- **isNull / isNotNull**: 判空

### 7.分页操作：**控制后端分页查询的范围**，避免一次性加载全部数据，提升查询和渲染性能。后端数据分页后返回指定页数据。两种方式

可以使用hashmap来接收，也可以自定义接受类，一般接收的是前端传回的分页参数pagesize，pagenum，以及其他参数。

与参数接收相同，主要的是@RequestBody与@Data注释，它可以让你的封装类从请求体中获得json对象，然后自动与对象中的属性名匹配。可以在json对象中，将其他参数封装为一个对象，然后使用HashMap对象或其他自定义对象匹配（是接收对象的一个参数，若是外部类则还要用@DAta修饰）

```
      使用方法1:使用已封装的类
```

具体使用：使用前需配置分页拦截器，但sp3在检测到有Page对象后会自动配置。

先用QueryPageParam接收分页信息，再用Page配置**分页信息**，后端调用LambdaQueryWrapper对象查询，将**查询信息**与分页信息 通过调用**service层封装**的page()返回IPage对象，生成**符合用户分页要求的指定查询数据**（一本书的第几页）。

```
@PostMapping("/ListPage")
    public List<User> listPage(@RequestBody QueryPageParam query){
        LambdaQueryWrapper<User> lambdaQueryWrapper = new LambdaQueryWrapper<>();
        lambdaQueryWrapper.like(User::getName,query.getParam().get("name"));
        System.out.println(String.valueOf(query));
        Page<User> page =new Page<>(query.getPageNum(),query.getPageSize());
        IPage result = userService.page(page,lambdaQueryWrapper);
        System.out.println( result.getTotal());
        return result.getRecords();
    }
```

```
         使用方法2:使用自己编写的mapper
```

流程相同,在mapper中编写pageC(),在映射配置文件中编写sql语句

```
<select id="pageC" resultType="org.wms.wms_springboot.entity.User">
        select * from user
    </select>
```

但不知道为什么pageC的返回类型为IPage,这里的结果类型为User

```
resultType="User" 是正确的，它指定单条记录的映射类型,在查询完后,结果会和分页信息一起被封装到IPage对象中.
```

结果:查询结果有两条,但却按分页要求只返回了一条数据

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/30cdc087-a342-4eca-b785-17359f3dfa3e.png)       使用wrapper(条件构造器)自定义SQL,主要是实现复杂查询,可以配合mapper使用

AbstractWrapper (抽象基类)

```
├── QueryWrapper (查询条件)

├── UpdateWrapper (更新条件)

└── AbstractLambdaWrapper (Lambda 抽象类)

        ├── LambdaQueryWrapper (Lambda 查询)

        └── LambdaUpdateWrapper (Lambda 更新)
```


| Wrapper 类型               | 适用场景          | 特点            |
| ------------------------ | ------------- | ------------- |
| `QueryWrapper`           | 简单查询          | 字段名用字符串，易出错   |
| `LambdaQueryWrapper`     | **推荐** - 所有查询 | 类型安全，IDE 自动提示 |
| `UpdateWrapper`          | 简单更新          | 字段名用字符串       |
| `LambdaUpdateWrapper`    | **推荐** - 所有更新 | 类型安全          |
| `Wrappers.lambdaQuery()` | 快速链式调用        | 代码最简洁         |


```
      使用mapper与wrapper实现自定义sql语句及**动态构建条件查询**
```

## **设计目的：解耦 Wrapper 条件与自定义 SQL**

方法与上文的方法列表大致相同

┌─────────────────────────────────────────────────────────────┐
│  Java 层：用 Wrapper 构建动态 WHERE 条件                      │
│  wrapper.eq("status", 1).like("name", "张")                  │
└─────────────────────────────────────────────────────────────┘
                              ↓
                    ${ew.customSqlSegment}
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  XML 层：编写固定 SQL 结构（SELECT/FROM/JOIN）                 │
│  SELECT * FROM user ${ew.customSqlSegment}                   │
│  → SELECT * FROM user WHERE status = 1 AND name LIKE '%张%'  │
└─────────────────────────────────────────────────────────────┘

MyBatis 处理多参数时，需要通过 `@Param` 注解指定参数名称，才能在 XML 中通过 `#{}` 或 `${}` 引用

虽然 MyBatis 单参数通常可省略 `@Param`，但 Wrapper 机制**必须显式指定** `@Param("ew")` 或 `@Param(Constants.WRAPPER)(二者都能用,但plugs强制用ew)`，因为 MyBatis-Plus 内部需要通过参数名 `ew` 来解析 `${ew.customSqlSegment}(返回字段有WHERE,属于QueryWrapper)与${ew.`getSqlSegment`}(没有Wher,属于所有 Wrapper)`,所以**@Param**不可省略.

### 总结:可以使用框架封装好的page,ipage,lambdaQueryWrapper对象与page方法实现分页与查询(==**无法满足开发时多样的需求**==),也可以使用mapper自定义sql查询(==条件查询实现难==)并实现分页,也可以使用wrapper实现查询与更新及条件限制与分页,也可以配合mapper自定义sql语句==动态构建条件查询语句.==

## 问题：

### 1.使用分页查询时，发现分页效果并没有实现，一次性将表的全部数据都加载了出来

原因：为配置分页拦截器，在调用IPage.gettotal()时值始终为0

```
package org.wms.wms_springboot.common;

import com.baomidou.mybatisplus.annotation.DbType;
import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.transaction.annotation.EnableTransactionManagement;

@EnableTransactionManagement
@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        return interceptor;
    }
}
```

可能会出现        无法解析符号 'PaginationInnerInterceptor'      这个问题是因为 **MyBatis-Plus 3.5.9 及以上版本**对模块结构进行了调整，`PaginationInnerInterceptor` 已从核心包中分离到独立的 `mybatis-plus-jsqlparser` 模块中

### 8.实现封装:封装结果返回给客户端,可以对数据进行包装,只展示一部分给前端.并添加额外信息(状态码,错误信息,数据总数等)

## 二、vue

### 1.创建项目

在idea中创建wms-web模块

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/e99662b9-812a-46e9-a0eb-73a132a3768a.png)

**Vite 是构建工具，Vue 是前端框架**，二者可以配合使用。现在普遍使用Vite+Vue

```
npm create vue@latest my-project
//创建 Vue 3 + Vite 项目（官方推荐）
npm create vite@latest my-project -- --template vue
//
# 或直接使用 Vite
cd my-project
npm install
npm run dev      # 注意：是 dev 不是 serve！
```

启动成功

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/b0e57170-d3a5-4ec1-9931-bd39a92d62b5.png)


| 操作   | Vue CLI          | Vite                    |
| ---- | ---------------- | ----------------------- |
| 创建项目 | `vue create xxx` | `npm create vue@latest` |
| 安装依赖 | `npm install`    | `npm install`           |
| 开发启动 | `npm run serve`  | `npm run dev` ⭐         |
| 生产构建 | `npm run build`  | `npm run build`         |
| 预览生产 | -                | `npm run preview`       |


配置vue运行配置

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/5d14ac57-447e-44dc-81a9-d46c1998373b.png)安装element-plus

```
npm install element-plus --save
```

然后在main.js中引入import 

```
import './assets/main.css'
import ElementPlus from 'element-plus';
// Deleted:import ElementPlus from 'element-plus'; app.use(ElementPlus);

import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)
app.use(ElementPlus)
// Deleted:createApp(App).mount('#app')
app.mount('#app')
```

### 2.项目结构介绍

main.js是程序的入口

有关router的js文件是项目的导航

App.vue是项目的主干骨架,也就是首页点击特定区域后按路由跳转

### 3.代码

> - `<el-container>`: 最外层的大容器，用来进行区域划分。
> - `<el-aside>`: 左侧边栏区域。里面嵌套了 `<el-menu>`（菜单组件）。注意菜单标签里的 `router` 属性，它使得点击菜单项时，网址会自动跳转到 `index` 指定的路径（比如 `/goods`）。
> - `<el-header>`: 顶部导航区域，放置了折叠菜单的按钮和管理员头像。
> - `<el-main>` **和** `<router-view>` **(魔法发生的地方)**: `<el-main>` 是右下角的主内容区，而里面的 `<router-view>` 是一个**动态占位符**。当你点击左侧菜单切换路由时，被选中的页面（比如 `UserManage.vue`）就会被无缝“塞进”这个占位符里展示出来，这就是单页应用（SPA）页面不刷新就能切换内容的原理。
> - &nbsp; 是 Element Plus (或 Element UI) 中的。**对话框（弹窗）组件**
> - 打开 `src/views` 下的任何一个文件（如 `AdminManage.vue`），你会发现它们都严格遵循 Vue 的三段式结构：
>   #### 1. `<template>`：页面的长相 (HTML)
>   这里定义了用户看到的界面。一个标准的管理页面通常包含三个区块：
>   - **搜索区 (**`<el-form>`**)**：包含各种 `<el-input>`（输入框）和 `<el-select>`（下拉框），配合带有搜索图标的 `<el-button>` 供用户设定查询条件。
>   - **表格区 (**`<el-table>`**)**：用于展示数据。`<el-table-column>` 定义了表格的每一列绑定什么数据（通过 `prop` 属性）。底部的 `<el-pagination>` 是分页器。
>   - **弹窗区 (**`<el-dialog>`**)**：默认是隐藏的。当你点击“新增”或“编辑”按钮时弹出，里面通常会嵌套一个表单供用户修改数据。
>   #### 2. `<script setup>`：页面的大脑 (JavaScript 逻辑)
>   这里是代码运作的核心。在 Vue 3 中，响应式数据（数据变了，页面自动更新）是重中之重，主要依靠两个核心概念来实现：
>   - `ref`：主要用于定义**简单类型**的数据（数字、字符串、布尔值，或者整个数组）。
>     - *例如：* `const loading = ref(false)` 定义了表格是否处于加载状态。
>     - *例如：* `const tableData = ref([])` 定义了表格的数据列表。在 JS 代码中修改它时，必须使用 `.value`（如 `tableData.value = [...]`），页面上的表格就会自动刷新。
>   - `reactive`：主要用于定义**复杂对象**（如字典/集合），常用于表单数据。
>     - *例如：* `const searchForm = reactive({ name: '', gender: '' })` 定义了搜索框的数据源。
>     - *原理：* 在 `<template>` 中，通过 `v-model="searchForm.name"` 将输入框和这个变量“双向绑定”。你在网页上打字，代码里的变量就自动改变；代码里清空变量，网页上的字也就消失了。
>   #### 3. `<style scoped>`：页面的衣服 (CSS)
>   控制当前页面的排版和颜色。`scoped` 这个词非常重要，它保证了写在这里的 CSS 样式只对当前这个组件生效，不会因为不同页面里有同名的 `class` 而互相干扰。

vue文件的页面遵循三段式 这里定义了用户看到的界面,

`<`script setup>这里是代码运作的核心,`<style scoped>`控制当前页面的排版和颜色。

`v-slot`（或 `#`）主要分为两种极其重要的常见用法：**具名插槽** 和 **作用域插槽**。具名插槽主要用于一个特定的结构中,明确插入的位置如:

```
<el-card class="profile-card">
      <template #header>
        <div class="card-header">
          <span>个人中心</span>
        </div>
      </template>
```

**作用域插槽:是**填入代码，还能**顺手拿回**子组件内部循环产生的数据

```
<el-main class="app-main">
          <router-view v-slot="{ Component }">
//获取Component数据
            <transition name="fade-transform" mode="out-in">
              <component :is="Component" />
            </transition>//动画效果
          </router-view>
        </el-main>
```

- 原本 `<router-view>` 的工作是：“匹配到哪个页面的网址，我就直接把它显示出来”。
- 但是加了 `v-slot="{ Component }"` 后，它的工作变成了：“匹配到对应页面后，我**先不直接显示**，而是把这个页面的组件对象（也就是这里的 `Component` 变量）**交还给你**，让你自己决定怎么处理它”。
- Component是 Vue Router（路由插件）里的 `<router-view>` 组件在监听到页面变化自动生成的,正常情况下会直接显示

#### 1、表单的prop要与打他中的键名相同才能正常显示

### 4.axios实现前后端连接

首先在项目文件夹输入`npm install axios` 下载axios相关组件

在 中导入,并按照规范书写函数,并在声明周期中引用

一定要注意后端返回数据与前端接收数据的类型,api不要写错了,注意是http还是https

```
<script setup>
import { ref } from 'vue'
import axios from 'axios'

const userInfo = ref(null)

const fetchUser = async () => {
  try {
    // 这里的端口 8080 是 Spring Boot 的默认端口
    const res = await axios.get('http://localhost:8080/api/user/1')
    
    // 注意：axios 获取的数据在 res.data 中
    userInfo.value = res.data
  } catch (error) {
    console.error("后端接口连接失败:", error)
  }
}
</script>

<template>
  <button @click="fetchUser">获取后端数据</button>
  <div v-if="userInfo">
    用户：{{ userInfo.name }} —— 角色：{{ userInfo.role }}
  </div>
</template>
```

一般在开发中会先封装axios实例

```
import axios from 'axios';
```

```
const service = axios.create({
  baseURL: 'https://api.example.com', // 后端 API 的基准地址
  timeout: 5000 // 请求超时时间
});
```

```
// 请求拦截器：比如在 Header 中统一加入 Token
service.interceptors.request.use(
  config => {
    const token = localStorage.getItem('token');
    if (token) {
      config.headers['Authorization'] = Bearer ${token};
    }
    return config;
  },
  error => Promise.reject(error)
);
```

```
// 响应拦截器：统一处理错误状态码
service.interceptors.response.use(
  response => response.data, // 直接返回数据部分
  error => {
    console.error('API Error:', error.response?.data || error.message);
    return Promise.reject(error);
  }
);
```

```
export default service;
```

然后再进行api的编写，分为接口的定义与接口方法的编写两部分

定义：

```
import request from '@/utils/request';
```

```
// 获取用户信息
export function getUserInfo(id) {
  return request({
    url: /user/${id},
    method: 'get'
  });
}
```

```
// 提交表单数据
export function login(data) {
  return request({
    url: '/login',
    method: 'post',
    data
  });
}
```

使用并在onMounted（）中调用

&nbsp;

&nbsp;

```
<div v-if="loading">加载中...</div>

<div v-else-if="user">

  <h1>{{ [user.name](http://user.name) }}</h1>

  <p>Email: {{ [user.email](http://user.email) }}</p>

</div>
```

&nbsp;

&nbsp;

&nbsp;


```mermaid
graph TD
    A[axios实例] --> B[对应api的接口]
    B --> C[api的实现与挂载]
```


### 4.亮点

### 1.AdmidManage

 sex的转换与条件判断变色

> ```
> <el-table-column prop="sex" label="性别" width="80" align="center">
>           <template #default="{ row }">
>             <el-tag :type="row. sex === '1' ? 'primary' : 'success'" closeable="false">
>               {{  row.sex === 1 ? '男' : '女'}}
>             </el-tag><!--            根据性别显示不同颜色的标签-->
>
> ```

### 2.将分页栏固定在table-card的底部

```
 /* 1. 卡片设置相对定位，并给个高度 /
 .table-card {
   position: relative;
   height: 500px; / 或者固定高度，例如 600px */
 }
```

```
/* 2. 给卡片底部留出空白，防止表格数据多的时候被分页栏挡住 /
:deep(.el-card__body) {
  padding-bottom: 70px; / 给底部的分页器留出空间 */
}
```

```
/* 3. 将分页器绝对定位到右下角 /
.pagination-container {
  position: absolute;
  bottom: 20px; / 距离卡片底部 20px /
  right: 20px;  / 距离卡片右侧 20px */
}
```

### 3.表单接收对象与输入规则

blur：意思是**“失去焦点”**。也就是说，只有当用户的光标离开了这个手机号输入框（比如点了一下空白处，或者按 Tab 键跳到了下一个框）时，系统才会去校验手机号对不对。
(补充：另一个常用的值是 'change'，表示用户每敲一个字都会实时校验，但手机号一般用 'blur' 体验更好，免得还没输完就一直报错。)

> ```
> <el-form
>     ref="formRef"
> 有了它，你才能调用 Element Plus 表单内置的方法。 比如你上一段代码中用到的 （触发全表单校验），或者常用的 （重置表单数据并清空红色的校验报错提示）。formRef.value.validate()formRef.value.resetFields()
>     :model="formData"
> 数据绑定，后续会验证其中的prop
>     :rules="formRules"绑定表单的验证规则对象
>     label-width="80px"
> 设置表单每一项（）前面文字标签（）的固定宽度为 80 像素
> >
> ```

> ```
> const formRules = {
>   account: [{ required: true, message: '请输入账号', trigger: 'blur' }],
>   name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
>   age: [{ required: true, message: '请输入年龄', trigger: 'blur' }],
>   gender: [{ required: true, message: '请选择性别', trigger: 'change' }],
>   role: [{ required: true, message: '请选择角色', trigger: 'change' }],
>   phone: [
>     { required: true, message: '请输入电话', trigger: 'blur' },
>     { pattern: /^1[3-9]\d{9}$/, message: '手机号格式不正确', trigger: 'blur' }//以 1 开头，第二位是 3-9，后面跟着 9 个数字，总共 11 位的字符串
>   ]
> }
> ```

&nbsp;