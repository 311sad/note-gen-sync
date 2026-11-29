RAG是检索增强生成，是将二进制流文件（文本pdf等），先切片，再再使用模型供应商提供的向量化模型，将切片文本向量化后存储到内存或其他地方，在用户输入提示词后将提示词也向量化使用余弦近似值（【-1，1】）判断相关性，，根据一定策略（相似值大于多少，或前几）添加切片文本至提示词中，再交给大模型处理，该技术主要是为了使模型返回的回答更加准确

  使用Redis的向量数据库，需要显示指定使用Jedis驱动否则无法正常加载RAG。

  SpringAi中有两种RAG检索器，RetrievalAugmentationAdvisor 与QuestionAnswerAdvisor。

后者的特点是轻便易使用，只需要在使用时配置向量数据库，以及匹配策略

```
.advisors(QuestionAnswerAdvisor.builder(vectorStore)
        .searchRequest(SearchRequest.builder().topK(3).similarityThreshold(0.1).build())
        .promptTemplate(new PromptTemplate(customSystemPromptTemplate))
        .build())
```

前者是最新版本推荐使用的模块化检索器，将RAG完整的生命周期分为4个部分

查询拦截重写 $\rightarrow$ 多路并发召回 $\rightarrow$ 结果过滤重排 $\rightarrow$ 上下文组装 $\rightarrow$ LLM 回答

> 1. **Query Transformation（查询转换）**：在检索前重写或丰富用户的问题。
> 2. **Retrieval（文档检索）**：从向量数据库或其他数据源获取相关文档。
> 3. **Post-Retrieval（文档后处理）**：对检索到的文档进行过滤、重排（Re-rank）或压缩。
> 4. **Augmentation（提示词增强）**：控制检索到的上下文与原始提问是如何合并并拼装给大模型的。


|           |                                                                 |                                                                                           |
| --------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **维度**    | **QuestionAnswerAdvisor (传统方案)**                                | **RetrievalAugmentationAdvisor (模块化方案)**                                                  |
| **设计思想**  | **固定的单体流程（黑盒）**：检索与拼接逻辑在底层写死。                                   | **积木式流水线（白盒）**：各环节作为独立组件，可自由插拔。                                                           |
| **执行路径**  | 用户提问 $\rightarrow$ 查向量库 $\rightarrow$ 模板拼接 $\rightarrow$ LLM 回答 | 查询拦截重写 $\rightarrow$ 多路并发召回 $\rightarrow$ 结果过滤重排 $\rightarrow$ 上下文组装 $\rightarrow$ LLM 回答 |
| **可干预节点** | 极少。只能调整 `Top-K`、相似度阈值和最终的提示词模板。                                 | 极多。支持在“检索前”、“检索中”、“检索后”无缝插入自定义逻辑。                                                         |
| **数据源支持** | 单一。强绑定于单一的 `VectorStore`（向量数据库）。                                | 多元。支持配置多个 `DocumentRetriever`，可同时查询向量库、关系型数据库或外部 API。                                     |
| **适用场景**  | 简单的静态知识库，或项目前期的快速原型验证。                                          | 业务逻辑复杂、需要对口语化查询进行意图对齐的企业级核心系统。                                                            |


优点是支持更多数据源，操作节点更多样，高度解耦

缺点是使用起来麻烦，系统响应延迟高，

**多源异构数据的拼装错乱**

> **多源异构数据的拼装错乱**：当引入多个数据源时，关系型数据库查出来的 JSON 数据和向量库查出来的文本段落格式完全不同。在送给 LLM 之前，如果不加干预，直接暴力拼接会导致 Prompt 结构极其混乱。这就要求开发者在 `DocumentEnricher` 阶段编写良好的数据清洗策略，统一输出格式。

```
@Configuration
public class RAGConfig {
    @Bean
    public RetrievalAugmentationAdvisor retrievalAugmentationAdvisor(VectorStore vectorStore) {
        
        // 1. 定义“文档检索器 (DocumentRetriever)”：这里使用 Redis 向量库检索
        VectorStoreDocumentRetriever documentRetriever = VectorStoreDocumentRetriever.builder()
                .vectorStore(vectorStore)
                .topK(3)                                 // 检索出最相关的3个文档片段
                .similarityThreshold(0.70)               // 过滤低于0.70相似度的非相关片段
                .build();
        // 2. 定义“提示词增强器 (QueryAugmenter)”：负责将原始 Prompt 与查出的 context 融合
        ContextualQueryAugmenter queryAugmenter = ContextualQueryAugmenter.builder()
                // 默认的占位符依然是 {question_answer_context} 和 {query}
                // allowEmptyContext(true) 表示如果向量库没有召回任何数据，依然允许请求大模型
                .allowEmptyContext(true)
                .build();
        // 3. 构建并组装模块化的 RAG Advisor
        return RetrievalAugmentationAdvisor.builder()
                .documentRetriever(documentRetriever)  // 挂载检索器
                .queryAugmenter(queryAugmenter)        // 挂载增强器
                .build();
    }
}
```

```
@RestController
@RequestMapping("/ai")
public class ChatController {
    private final ChatClient chatClient;
    private final RetrievalAugmentationAdvisor retrievalAdvisor;
    public ChatController(ChatClient chatClient, RetrievalAugmentationAdvisor retrievalAdvisor) {
        this.chatClient = chatClient;
        this.retrievalAdvisor = retrievalAdvisor;
    }
    @GetMapping("/rag-chat")
    public String chat(@RequestParam String prompt) {
        return chatClient.prompt()
                .user(prompt)
                .advisors(retrievalAdvisor) // 直接应用模块化 RAG 顾问
                .call()
                .content();
    }
}
```

&nbsp;