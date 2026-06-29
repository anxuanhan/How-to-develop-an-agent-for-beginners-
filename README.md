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
