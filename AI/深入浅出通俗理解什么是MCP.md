# 深入浅出通俗理解什么是MCP



AI大模型致命缺陷

- 幻觉
- 缺乏专业知识
- 无法获取最新信息 （过时知识）
- 准确率低
- 不透明的推理过程



优化方向

- 增加训练的模型参数规模，提高模型智能化程度
- 引入其他解决方案弥补大模型短板：function calling、RAG (**检索增强生成**)、AI Agent (**AI智能体**)



## function calling (function tools)

**工作流程**

![image-20251015144206826](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251015144206826.png)



**存在的问题**

- 扩展性差

![image-20251015144302159](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251015144302159.png)









## MCP协议



### 题外话：LSP协议

语言服务协议，旨在实现编辑器与语言服务器间的标准化通信。

![image-20251015144546488](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251015144546488.png)



MCP（Model Context Protocol，模型上下文协议） ，2024年11月底，由 Anthropic 推出的一种开放标准，旨在统一大模型与外部数据源和工具之间的通信协议。MCP 的主要目的在于解决当前 AI 模型因数据孤岛限制而无法充分发挥潜力的难题，MCP 使得 AI 应用能够安全地访问和操作本地及远程数据，为 AI 应用提供了连接万物的接口。

> Function Calling是AI模型调用函数的机制，MCP是一个标准协议，使大模型与API无缝交互，而AI Agent是一个自主运行的智能系统，利用Function Calling和MCP来分析和执行任务，实现特定目标。

- MCP client 

- MCP server

  ![image-20251015144829341](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251015144829341.png)



### MCP潜力

MCP 可以直接在 AI 与数据（包括本地数据和互联网数据）之间架起一座桥梁，通过 MCP 服务器和 MCP 客户端，大家只要都遵循这套协议，就能实现“万物互联”。

有了MCP，可以和数据和文件系统、开发工具、Web 和浏览器自动化、生产力和通信、各种社区生态能力全部集成，实现强大的协作工作能力，它的价值远不可估量。

![img](https://picx.zhimg.com/v2-fa3cdcd616cd3dc22732fa3f529cc7f7_1440w.jpg)



### 执行流程

![image-20251015153838079](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251015153838079.png)

### 实践

#### 使用MCP实现一个天气查询的案例

- MCPInspector

![image-20251015154049682](C:\Users\79327\AppData\Roaming\Typora\typora-user-images\image-20251015154049682.png)





#### 集成mcp server

mcp server生态：

- https://mcp.so/
- https://github.com/modelcontextprotocol/servers

支持mcp client工具

- Cursor
- Claude Desktop
- Claude Code



# 其他

- [一文看懂：MCP(大模型上下文协议)](https://zhuanlan.zhihu.com/p/27327515233)