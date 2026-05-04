# 大模型记忆存储踩坑实录：LangChain 的 ConversationBufferMemory 让我排查了 6 小时

> 本文配套源码。完整文章见 [DevOS Blog](https://github.com/baofugege)

周五下午 4 点 59 分，我正准备合上笔记本开溜，测试同事的钉钉头像闪了：“你来看看，客服机器人能记住我是张三，但一问他订单号，他非说是李四的。” 我打开日志一看，LangChain 的 `ConversationBufferMemory` 像得了阿尔茨海默症，Session A 里混进了 Session B 的历史消息。那一刻我就知道，不搞一套自动化测试把记忆存储的准确性和一致性兜住，下次翻车肯定在半夜。

## 问题拆解

大模型对话产品里，记忆（Memory）模块负责在多轮对话中记住上下文，实现“前面说过我住在北京，后面问天气时自动带上北京”。听起来简单，但落地到 LangChain 就复杂了：`ConversationBufferMemory` 把所有对话明文存起来，内存够用时还好，一换到 Redis 或数据库做持久化，序列化/反序列化、并发读写、历史消息裁剪等一系列问题全冒出来。

## 快速开始

```bash
git clone https://github.com/baofugege/大模型记忆存储踩坑实录langchain-的-conversationbuff.git
pip install -r requirements.txt  # 如果有依赖
python main.py
```

## 代码结构

- **这段代码把 fakeredis、mock LLM 和 Memory 实例化封装成 fixture，后面所有用例都基于它跑，需要解决的问题是：任何测试都不发网络请**
- **这段用例模拟两次对话输入，验证 `load_memory_variables` 返回的历史消息长度和内容完全一致，解决“明明存了两句，只读出一句”的诡异问题。**
- **这是线上血案的高发区。下面这个测试模拟两个用户同时对话，验证各自的记忆完全隔离，不会出现“A 的订单跑到 B 的会话里”。**
- **把下面的 fixture 塞进你项目的 `conftest.py`，执行 `pytest tests/` 就能立刻拥有记忆模块的测试底座：**

## License

MIT
