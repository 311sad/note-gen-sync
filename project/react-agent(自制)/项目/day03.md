  昨天我简单地看了一眼项目，发现基本上都是配置与实例的关系，功能方面基本都是使用tool完成。

  在run.py中,先是初始化各种配置,如provides、workspace、skills、dbs等，最后再使用LangGraph创建带审批的图，详见state和graph。以及自定义messages。我不清楚为什么不直接使用LangChain的create_agent或者create_act_agent函数接口?  也许是使用LangGraph的`build_act_graph` 函数才能构建带节点的act_agent.

  随后就是由传统代码编写的命令行字符判定,它会在用户输入的提示词后再添加级联规则,最后再去调用invoke().使用的似乎还是看起来有点low的自行判定模型回传信息,没有使用官方的接口判定,也许是因为这样子自由度高?

  这agent魔了,不知道从哪里看的代码规范,硬是说我的代码写错了,说humanMessage重复添加了,实际上与它认为的逻辑不同,这是项目进行过程中更换agent的弊端吗?

---

### 项目通过构建StateGraph代替使用act_agent构建  

好吧,它似乎有使用到LangChain的创建聊天智能体函数ChatOpenAI.



&nbsp;