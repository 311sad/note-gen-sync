要成为一名合格的 **Java 后端开发**（尤其是中级及以上），你对 **Maven** 的掌握程度应该分成三个梯度。下面按“实际工作中最常用 → 面试高频 → 进阶/生产优化”给你一个清晰的分层清单。  
  
大多数公司面试和日常开发中，**前两层** 占 80–90% 的考察和使用频率。  
  
### 第一层：必须熟练掌握（日常开发 90% 场景都在用）  
  



| 优先级   | 知识点                       | 为什么必须会？                                                                         | 建议掌握到什么程度                  |
| ----- | ------------------------- | ------------------------------------------------------------------------------- | -------------------------- |
| ★★★★★ | POM 文件基本结构                | groupId、artifactId、version、packaging                                            | 能手写最简 pom.xml              |
| ★★★★★ | 依赖声明（dependency）          | groupId/artifactId/version/scope                                                | 知道 6 种 scope 分别什么场景用       |
| ★★★★★ | 依赖范围（scope）               | compile / provided / runtime / test / system / import                           | 背下来 + 举 3–5 个真实例子          |
| ★★★★★ | 依赖传递与冲突                   | 依赖传递链、第一声明原则、路径最短原则                                                             | 能看 mvn dependency:tree 找问题 |
| ★★★★★ | 常用生命周期阶段与命令               | clean / compile / test / package / install / deploy                             | 每个命令实际敲 10 次以上             |
| ★★★★★ | 常用插件                      | maven-compiler-plugin、maven-surefire-plugin、maven-jar-plugin、maven-shade-plugin | 会配置 compiler 版本、跳过测试       |
| ★★★★★ | properties + 统一版本管理       | ${spring.version}、<dependencyManagement>                                        | 多模块项目必用                    |
| ★★★★☆ | IDEA / VS Code 中 Maven 操作 | 刷新、Reimport、生成依赖、查看 Effective POM                                               | 操作流畅，不卡顿                   |


  
  
**scope 必须记住的例子**（面试 + 实际最常问）：  
  
- compile（默认）：编译、测试、运行、打包都用得到 → 大部分第三方 jar  
- provided：编译、测试用得到，打包不带 → servlet-api、jsp-api、lombok  
- runtime：测试、运行用得到，编译不用 → jdbc 驱动、slf4j 实现（如 logback）  
- test：只在测试阶段用 → junit5、mockito、hamcrest  
  
### 第二层：中高级必会（面试 80% 会问 + 生产环境常见问题）  
  
|


| 知识点                                | 高频考察形式                                         | 掌握建议                                                                                                          |
| ---------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 依赖冲突的 4 种解决办法                      | “日志出现两个版本 spring-core，怎么办？”                    | 1. 排除（exclusions） 2. dependencyManagement 强制版本 3. <scope>改成 provided/test 4. mvn dependency:tree -Dverbose 排查 |
| 多模块项目结构与继承                         | parent pom + 子模块聚合                             | 能手写 parent + module + relativePath                                                                            |
| 私服（nexus / harbor / artifactory）配置 | settings.xml + pom.xml repository / mirror     | 会配置公司私服 + 快照/发布仓库                                                                                             |
| 版本统一管理最佳实践                         | spring-boot-starter-parent vs 自建 BOM           | 知道 spring-boot-dependencies 的作用                                                                               |
| archetype 生成项目骨架                   | mvn archetype:generate                         | 会用几个常用 archetype                                                                                              |
| 打包可执行 jar（fat jar）                 | spring-boot-maven-plugin vs maven-shade-plugin | 实际打过 spring boot 项目可执行 jar                                                                                    |
| profiles                           | 根据环境切换配置（dev/test/prod）                        | 会写 activation + properties                                                                                    |


  
  
### 第三层：生产优化 & 资深/架构层面（加分项，非必须但很有竞争力）  
  
- 依赖分析插件：dependency:analyze / dependency:analyze-only / dependency:tree  
- 构建加速：Maven 增量构建、并行构建（-T 4C）、本地缓存、私服预热  
- 插件自定义顺序与 phase 绑定  
- enforcer 插件强制规范（禁止 SNAPSHOT、版本规范等）  
- maven-release-plugin / flatten-maven-plugin / versions-maven-plugin 版本管理  
- 与 GitLab CI / Jenkins / GitHub Actions 集成  
- BOM（Bill of Materials） 的原理和自建 BOM  
  
### 快速自测清单（建议按这个顺序过一遍）  
  
1. 手写一个最简 pom.xml（带 junit5）  
2. 解释 compile/provided/runtime 的区别，并举例  
3. 依赖冲突了怎么排查？（命令 + 思路）  
4. 多模块项目中 parent 和 aggregator 的区别？  
5. spring-boot 如何打成可执行 jar？（两种主流方式）  
6. 公司用私服了，settings.xml 里要配置什么？  
7. 如何统一管理所有依赖版本？（两种主流做法）  
8. mvn clean install -U -Dmaven.test.skip=true 是什么意思？  
  
如果你目前是初级 → 中级过渡阶段，**优先把第一层 + 第二层的前 4 项** 彻底搞懂并能实战操作，基本就能应对 90% 的 Maven 相关问题了。  
  
你现在是哪个阶段？    
- 刚入门，还没怎么用过 Maven？    
- 已经能建项目，但依赖冲突/多模块搞不清楚？    
- 面试/工作中经常被问到 Maven？  
  
告诉我你的具体痛点，我可以给你更针对性的练习代码或场景题～