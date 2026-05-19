<div align="center">

# 🤖 Awesome AI Tools ZH

**中文 AI 工具与资源精选大全 | 持续更新**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![GitHub stars](https://img.shields.io/github/stars/EA-Studio-SHARK/awesome-ai-tools-zh?style=social)
![Last Updated](https://img.shields.io/badge/最后更新-2026--05-brightgreen)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

> 收录 **500+** 个精选 AI 工具、框架、教程与资源  
> 面向开发者 & 普通用户，特别聚焦 **AI Agent** 方向  
> 每周更新 · 欢迎 Star ⭐ 和 PR 贡献

**⭐ 如果觉得有用，请给个 Star！你的支持是持续更新的动力**

[🤖 Agent](#-ai-agent-框架与工具) · [💬 对话助手](#-对话与助手) · [💻 编程开发](#-编程开发) · [📝 写作创作](#-写作与内容创作) · [🎨 图像设计](#-图像与设计) · [🎬 视频音频](#-视频与音频) · [🔍 搜索研究](#-搜索与研究) · [🇨🇳 国产工具](#-国产模型与工具) · [📚 学习资源](#-学习资源)

**🔗 同系列项目：** [🔌 awesome-mcp-zh](https://github.com/EA-Studio-SHARK/awesome-mcp-zh) · [🏠 local-ai-china](https://github.com/EA-Studio-SHARK/local-ai-china)

</div>

---

## 目录

- [🤖 AI Agent 框架与工具](#-ai-agent-框架与工具)
  - [Agent 开发框架](#agent-开发框架)
  - [无代码 Agent 平台](#无代码-agent-平台)
  - [Agent 应用与产品](#agent-应用与产品)
  - [Multi-Agent 系统](#multi-agent-系统)
- [💬 对话与助手](#-对话与助手)
- [💻 编程开发](#-编程开发)
- [📝 写作与内容创作](#-写作与内容创作)
- [🎨 图像与设计](#-图像与设计)
- [🎬 视频与音频](#-视频与音频)
- [🔍 搜索与研究](#-搜索与研究)
- [📊 数据分析](#-数据分析)
- [🇨🇳 国产模型与工具](#-国产模型与工具)
- [🛠️ API 与开发者工具](#️-api-与开发者工具)
- [📚 学习资源](#-学习资源)
- [🤝 如何贡献](#-如何贡献)

---

## 🤖 AI Agent 框架与工具

> AI Agent = 能自主规划、调用工具、完成多步骤任务的 AI 系统。这是当前 AI 最热门的方向。

### Agent 开发框架

| 工具 | 语言 | Stars | 简介 |
|------|------|-------|------|
| [LangChain](https://github.com/langchain-ai/langchain) | Python/JS | 90k+ | 最流行的 LLM 应用开发框架，Agent 生态完整 |
| [LlamaIndex](https://github.com/run-llama/llama_index) | Python | 35k+ | 专注数据接入与 RAG，适合知识库 Agent |
| [AutoGen](https://github.com/microsoft/autogen) | Python | 30k+ | 微软出品，Multi-Agent 对话框架 |
| [CrewAI](https://github.com/joaomdmoura/crewAI) | Python | 20k+ | 角色扮演式 Multi-Agent，上手简单 |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Python | 6k+ | 基于图结构的 Agent 工作流，适合复杂任务 |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | C#/Python | 22k+ | 微软企业级 AI 编排框架 |
| [Haystack](https://github.com/deepset-ai/haystack) | Python | 15k+ | 生产级 LLM 应用框架，RAG 强项 |
| [Agno](https://github.com/agno-agi/agno) | Python | 8k+ | 轻量高性能 Agent 框架，原 Phidata |
| [PydanticAI](https://github.com/pydantic/pydantic-ai) | Python | 5k+ | 类型安全的 Agent 框架，Pydantic 团队出品 |
| [smolagents](https://github.com/huggingface/smolagents) | Python | 12k+ | HuggingFace 出品，极简 Agent 框架 |

### 无代码 Agent 平台

| 工具 | 类型 | 简介 |
|------|------|------|
| [Dify](https://github.com/langgenius/dify) | 开源/云端 | 🔥 最受欢迎的开源 LLM 应用平台，可视化编排 Agent，国内用户最多 |
| [Coze](https://www.coze.cn) | 云端 | 字节跳动出品，国内最易上手的 Bot/Agent 平台，支持插件市场 |
| [Flowise](https://github.com/FlowiseAI/Flowise) | 开源 | 拖拽式构建 LangChain Agent，开源免费部署 |
| [n8n](https://github.com/n8n-io/n8n) | 开源 | 强大的工作流自动化工具，深度集成 AI 节点 |
| [Langflow](https://github.com/langflow-ai/langflow) | 开源 | 可视化 LangChain 流程编辑器 |
| [FastGPT](https://github.com/labring/FastGPT) | 开源 | 国产知识库 + Agent 平台，对话流可视化 |
| [MaxKB](https://github.com/1Panel-dev/MaxKB) | 开源 | 基于 LLM 的知识库问答系统，开箱即用 |
| [Bisheng](https://github.com/dataelement/bisheng) | 开源 | 企业级 Agent 应用平台，支持复杂业务流 |

### Agent 应用与产品

| 工具 | 简介 |
|------|------|
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | 🔥 AI 软件工程师 Agent，能写代码、运行测试、提交 PR |
| [Devin](https://devin.ai) | 首个商业 AI 软件工程师，自主完成编程任务 |
| [Manus](https://manus.im) | 通用 AI Agent，可操作浏览器、写代码、处理文件 |
| [Browser Use](https://github.com/browser-use/browser-use) | 让 AI Agent 自动操作浏览器，自动化网页任务 |
| [Perplexica](https://github.com/ItzCrazyKns/Perplexica) | 开源 AI 搜索引擎，带引用来源 |
| [Tavily](https://tavily.com) | 专为 AI Agent 设计的搜索 API |
| [Composio](https://github.com/ComposioHQ/composio) | 给 Agent 提供 100+ 工具集成（GitHub、Gmail 等） |
| [AgentQL](https://github.com/tinyfish-io/agentql) | AI 驱动的网页数据提取，让 Agent 理解任意网页 |

### Multi-Agent 系统

| 工具 | 简介 |
|------|------|
| [AutoGen Studio](https://github.com/microsoft/autogen) | 图形界面构建 Multi-Agent 系统 |
| [MetaGPT](https://github.com/geekan/MetaGPT) | 🇨🇳 模拟软件公司的 Multi-Agent 框架，国产之光 |
| [ChatDev](https://github.com/OpenBMB/ChatDev) | 🇨🇳 清华出品，虚拟 AI 软件公司 |
| [AgentVerse](https://github.com/OpenBMB/AgentVerse) | 🇨🇳 多 Agent 模拟环境框架 |
| [CAMEL](https://github.com/camel-ai/camel) | 角色扮演 Agent 通信框架 |

---

## 💬 对话与助手

### 顶级 AI 模型

| 模型 | 厂商 | 特点 |
|------|------|------|
| [ChatGPT](https://chat.openai.com) | OpenAI | GPT-4o，最广泛使用 |
| [Claude](https://claude.ai) | Anthropic | Claude 3.7 Sonnet，长文本理解强 |
| [Gemini](https://gemini.google.com) | Google | 多模态强，深度集成 Google 服务 |
| [Grok](https://grok.com) | xAI | 马斯克旗下，实时联网，思维链强 |

### 开源聊天工具

| 工具 | 简介 |
|------|------|
| [Open WebUI](https://github.com/open-webui/open-webui) | 🔥 本地 LLM 最佳 UI，支持 Ollama，功能完整 |
| [LibreChat](https://github.com/danny-avila/LibreChat) | 支持多模型的开源 ChatGPT 替代品 |
| [ChatBox](https://github.com/Bin-Huang/chatbox) | 桌面端 AI 客户端，支持多模型，中文友好 |
| [LobeChat](https://github.com/lobehub/lobe-chat) | 🇨🇳 现代化 AI 助手框架，支持插件和 Agent |
| [NextChat](https://github.com/ChatGPTNextWeb/ChatGPT-Next-Web) | 🇨🇳 最流行的 ChatGPT 网页版，一键部署 |

---

## 💻 编程开发

### AI 编程助手

| 工具 | 类型 | 简介 |
|------|------|------|
| [GitHub Copilot](https://github.com/features/copilot) | 商业 | 最主流的 AI 编程助手，IDE 深度集成 |
| [Cursor](https://www.cursor.com) | 商业 | AI-first IDE，Agent 模式自动完成复杂任务 |
| [Windsurf](https://windsurf.com) | 商业 | Cascade AI 编程助手，多文件理解能力强 |
| [Cline](https://github.com/cline/cline) | 开源 | VS Code 插件，自主编程 Agent |
| [Aider](https://github.com/Aider-AI/aider) | 开源 | 终端 AI 编程助手，Git 深度集成 |
| [Continue](https://github.com/continuedev/continue) | 开源 | 开源 AI 编程助手，支持本地模型 |

### 代码相关工具

| 工具 | 简介 |
|------|------|
| [Bolt.new](https://bolt.new) | 浏览器内全栈 AI 开发，一句话生成应用 |
| [v0](https://v0.dev) | Vercel 出品，AI 生成 React 组件 |
| [Lovable](https://lovable.dev) | AI 全栈开发平台，生成完整 Web 应用 |
| [Replit Agent](https://replit.com) | 云端 AI 编程环境，自动部署 |

---

## 📝 写作与内容创作

| 工具 | 简介 |
|------|------|
| [Notion AI](https://notion.so) | 文档写作 AI，集成在 Notion 内 |
| [Jasper](https://jasper.ai) | 营销文案生成专家 |
| [Copy.ai](https://copy.ai) | 多种文案场景模板 |
| [秘塔写作猫](https://xiezuocat.com) | 🇨🇳 中文 AI 写作助手，润色改写强 |
| [MindOS](https://mindos.com) | 🇨🇳 AI 助手平台，创作工作流丰富 |
| [Monica](https://monica.im) | 全平台 AI 助手，写作+翻译+总结 |

---

## 🎨 图像与设计

| 工具 | 简介 |
|------|------|
| [Midjourney](https://midjourney.com) | 最高质量 AI 图像生成，艺术风格强 |
| [DALL-E 3](https://openai.com/dall-e-3) | OpenAI 出品，与 ChatGPT 集成 |
| [Stable Diffusion](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | 开源图像生成，本地运行，可完全自定义 |
| [Flux](https://github.com/black-forest-labs/flux) | 🔥 新一代开源图像模型，质量超 SD |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Stable Diffusion 最强工作流 UI |
| [即梦](https://jimeng.jianying.com) | 🇨🇳 字节出品，中文 AI 绘图，免费额度多 |
| [通义万象](https://tongyi.aliyun.com/wanxiang) | 🇨🇳 阿里出品，图像生成与编辑 |
| [Aurcue](https://www.aurcue.com) | AI 个人美学顾问，根据一张照片生成色彩、穿搭、发型、眼镜和四季风格建议 |

---

## 🎬 视频与音频

| 工具 | 简介 |
|------|------|
| [Sora](https://sora.com) | OpenAI 视频生成，高质量长视频 |
| [Runway](https://runwayml.com) | 专业 AI 视频生成与编辑 |
| [可灵](https://klingai.com) | 🇨🇳 快手出品，国内最强视频生成 |
| [即梦视频](https://jimeng.jianying.com) | 🇨🇳 字节出品，文生视频+图生视频 |
| [ElevenLabs](https://elevenlabs.io) | 最真实的 AI 语音克隆与生成 |
| [海螺 AI](https://hailuoai.com) | 🇨🇳 MiniMax 出品，视频+音乐生成 |
| [Suno](https://suno.com) | AI 音乐生成，完整歌曲含歌词和人声 |

---

## 🔍 搜索与研究

| 工具 | 简介 |
|------|------|
| [Perplexity](https://perplexity.ai) | AI 搜索引擎标杆，带引用来源 |
| [Grok](https://grok.com) | 实时联网，X 平台数据 |
| [Kimi](https://kimi.moonshot.cn) | 🇨🇳 超长上下文，支持上传文件搜索 |
| [天工 AI](https://tiangong.cn) | 🇨🇳 联网搜索 + 深度研究 |
| [Elicit](https://elicit.com) | AI 学术研究助手，文献综述神器 |
| [Consensus](https://consensus.app) | AI 搜索学术论文，提取研究结论 |

---

## 📊 数据分析

| 工具 | 简介 |
|------|------|
| [Julius AI](https://julius.ai) | 上传数据集，AI 自动分析和可视化 |
| [Pandas AI](https://github.com/Sinaptik-AI/pandas-ai) | 用自然语言查询 DataFrame |
| [ChatCSV](https://www.chatcsv.co) | 与 CSV 文件对话 |
| [Vanna](https://github.com/vanna-ai/vanna) | AI Text-to-SQL，自然语言查数据库 |

---

## 🇨🇳 国产模型与工具

### 大语言模型

| 模型 | 厂商 | 特点 |
|------|------|------|
| [DeepSeek](https://www.deepseek.com) | 深度求索 | 🔥 开源最强，性价比极高，推理能力媲美 o1 |
| [Qwen（通义千问）](https://tongyi.aliyun.com) | 阿里 | 开源系列完整，多模态能力强 |
| [Kimi](https://kimi.moonshot.cn) | 月之暗面 | 超长上下文（1M tokens），中文理解强 |
| [文心一言](https://yiyan.baidu.com) | 百度 | 与百度生态深度集成 |
| [混元](https://hunyuan.tencent.com) | 腾讯 | 与微信/腾讯生态集成 |
| [Doubao](https://www.doubao.com) | 字节跳动 | 用户量最大的国产 AI 助手 |
| [GLM](https://chatglm.cn) | 智谱 AI | 开源 GLM-4，工具调用能力强 |

### 国产 Agent 工具

| 工具 | 简介 |
|------|------|
| [Coze](https://www.coze.cn) | 字节出品，Bot + Agent 平台，插件丰富 |
| [Dify](https://dify.ai) | 开源 LLM 应用平台，国内社区最活跃 |
| [FastGPT](https://fastgpt.in) | 知识库 + Agent 工作流，中文文档完善 |
| [智谱 AutoGLM](https://autoglm.zhipuai.cn) | 手机端 AI Agent，自动操作 App |
| [百度 AppBuilder](https://appbuilder.baidu.com) | 企业级 Agent 开发平台 |

---

## 🛠️ API 与开发者工具

### LLM API 服务

| 服务 | 特点 |
|------|------|
| [OpenAI API](https://platform.openai.com) | GPT-4o、o1，最广泛支持 |
| [Anthropic API](https://console.anthropic.com) | Claude 系列，长文本强 |
| [DeepSeek API](https://platform.deepseek.com) | 🔥 性价比最高，价格仅为 OpenAI 1/10 |
| [硅基流动](https://siliconflow.cn) | 🇨🇳 国内最好用的模型 API 聚合，支持 DeepSeek/Qwen 等 |
| [阿里云百炼](https://bailian.console.aliyun.com) | 🇨🇳 国内合规，Qwen 全系列 API |
| [Groq](https://groq.com) | 极速推理，开源模型首选 |
| [Together AI](https://together.ai) | 开源模型托管，价格合理 |

### 开发工具与库

| 工具 | 简介 |
|------|------|
| [Ollama](https://ollama.ai) | 🔥 本地运行 LLM 最简单的方式 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 统一调用 100+ LLM API |
| [Instructor](https://github.com/jxnl/instructor) | LLM 结构化输出，基于 Pydantic |
| [Mirascope](https://github.com/Mirascope/mirascope) | 简洁的 LLM 调用库 |
| [Chroma](https://github.com/chroma-core/chroma) | 最流行的开源向量数据库 |
| [Qdrant](https://github.com/qdrant/qdrant) | 高性能向量数据库，Rust 实现 |
| [Weaviate](https://github.com/weaviate/weaviate) | 企业级向量数据库 |

---

## 📚 学习资源

### 入门教程

| 资源 | 简介 |
|------|------|
| [AI For Everyone](https://www.deeplearning.ai/courses/ai-for-everyone/) | 吴恩达出品，面向非技术人群的 AI 入门 |
| [LangChain 官方教程](https://python.langchain.com/docs/tutorials/) | 官方系统教程 |
| [动手学大模型](https://github.com/datawhalechina/llm-cookbook) | 🇨🇳 DataWhale 出品，中文大模型教程 |
| [LLM 应用开发实战](https://github.com/datawhalechina/llm-universe) | 🇨🇳 RAG + Agent 中文实战教程 |

### 提示词工程

| 资源 | 简介 |
|------|------|
| [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 最全提示词工程指南（有中文版） |
| [awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts) | 精选 ChatGPT Prompt 合集 |
| [LangGPT](https://github.com/langgptai/LangGPT) | 🇨🇳 结构化 Prompt 设计框架 |

### 论文与前沿

| 资源 | 简介 |
|------|------|
| [Arxiv](https://arxiv.org/list/cs.AI/recent) | AI 最新论文 |
| [Papers With Code](https://paperswithcode.com) | 论文 + 代码，SOTA 追踪 |
| [AI News](https://buttondown.com/ainews) | 每日 AI 资讯摘要 |

---

## 🤝 如何贡献

欢迎提交 PR 来添加优质工具！请遵循以下格式：

```markdown
| [工具名](链接) | 简介（一句话，中文） |
```

**贡献规范：**
- 工具必须与 AI 相关且真实可用
- 简介保持简洁，突出核心价值
- 按照现有分类放置，或提议新分类
- 开源项目请注明 GitHub Stars 数量

---

## � 相关项目

- **[open-assistant-cn](https://github.com/EA-Studio-SHARK/open-assistant-cn)** — 开源个人 AI 超级助手（中文优先）
- **[ai-morning-brief](https://github.com/EA-Studio-SHARK/ai-morning-brief)** — Claude Code 中文 AI 早报 Skill
- **[awesome-mcp-zh](https://github.com/EA-Studio-SHARK/awesome-mcp-zh)** — MCP 中文资源大全
- **[ai-agent-guide](https://github.com/EA-Studio-SHARK/ai-agent-guide)** — 从零学 AI Agent
- **[local-ai-china](https://github.com/EA-Studio-SHARK/local-ai-china)** — 本地 AI 部署指南
- **[china-hot-mcp](https://github.com/EA-Studio-SHARK/china-hot-mcp)** — 中国热点 MCP 服务器

---

## �📬 联系与合作

> 如果这个列表对你有帮助，欢迎 **Star ⭐** 支持！

- 💼 **AI 开发合作**：如需定制 Agent、AI 工具开发，欢迎联系
- 📖 **AI 教程课程**：持续输出 Agent 开发实战内容
- � **Telegram**：[@ExploreAllStudio](https://t.me/ExploreAllStudio)

---

<div align="center">

**⭐ 如果觉得有用，请给个 Star！你的支持是持续更新的动力**

[![Star History Chart](https://api.star-history.com/svg?repos=EA-Studio-SHARK/awesome-ai-tools-zh,EA-Studio-SHARK/awesome-mcp-zh,EA-Studio-SHARK/local-ai-china&type=Date)](https://star-history.com/#EA-Studio-SHARK/awesome-ai-tools-zh&EA-Studio-SHARK/awesome-mcp-zh&EA-Studio-SHARK/local-ai-china&Date)

</div>
