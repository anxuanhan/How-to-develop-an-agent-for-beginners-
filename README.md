# How-to-develop-an-agent-for-beginners-

for your reference: https://www.langchain.com.cn/

# 1.Install langchain package  
```pip install langchain```

下面是为了我们调用LLM进行的准备

1.安装相应的LLM对应的模块
### 安装 OpenAI 集成
pip install langchain-openai

### 安装 Anthropic 集成
pip install langchain-anthropic

### 安装其他可调用的模型方法比如tongyi
https://www.langchain.com.cn/docs/integrations/providers/ 其他LLM的调用方法集成
pip install langchain-community
pip Install dashscope

### 安装ollama本地模型
自己去官网下载ollama，然后下载相应的模型，再进行调用

2.prepare your own API key

3.调用大模型
from langchain_community.llms import Tongyi
os.environ["DASHSCOPE_API_KEY"] = DASHSCOPE_API_KEY
Tongyi().invoke("What NFL team won the Super Bowl in the year Justin Bieber was born?")
可能不同的模型的调用方法也有微小的差距，可以参考langchain官网进行实际的调用


# 2.prompt template
让用户的Input变得更加结构化更加全面，从而增加output的准确性和全面性

# 3.输出格式化
主要是为了方便后续储存为数据库中

# 链式调用
prompt | model | output

# 流式输出
逐字生成答案

# 记忆系统
记住上一次的对话
conversation buffer memory
conversation buffer window memory 按照轮数保存记忆
coversation token buffer memory  按照最大token数保存记忆
conversation Summary buffer memory 近期对话保存（根据token数），之前的信息总结保存关键记录并保存记忆，实现动态平衡

# 文本嵌入
把单子句子段落转换成向量

