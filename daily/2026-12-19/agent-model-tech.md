# Agent 与大模型技术热点｜2026-12-19

北京时间 09:00｜优先观察 12 月 18 日 09:00 至 19 日 09:00，补充近 7 日未报的变化。日期按一手来源；未实测接入、延迟或账单。

## 头部 AI 公司重大变化

1. **Google DeepMind｜Gemini Helium 开始推送（12 月 18 日）。** 面向高频工具调用、局部代码修改和并行子 Agent。官方列出 Gemini API、AI Studio 和 Antigravity，API 恢复了最低思考档；上下文 100 万 tokens，输入／输出每百万 tokens 为 **US$1.50／7.50**。Google 的内部编码试验估算，中等思考档比 Hydrogen 省 20%–30%；这不是实账，也不代表所有账号立刻可选。评估时把模型、思考档和子 Agent 并发数分开，否则分不清收益来自哪里。[Google 公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

2. **NVIDIA｜Dynamo 1.8.0 正式发布，Sidecar 不再是实验功能（12 月 18 日）。** vLLM、SGLang、TensorRT-LLM 可保留原生引擎启动方式，由 Sidecar 对接 Dynamo 路由；Router 也可考虑工作节点 CPU 内存中的前缀缓存。聊天模型默认提供 Anthropic Messages 端点，但端点开放不代表所有模型的工具与多模态语义都已对齐。Planner 的流量回放自动调参则仍是实验功能、默认关闭，不应和 Sidecar 的成熟度混为一谈。[版本说明](https://github.com/ai-dynamo/dynamo/releases/tag/v1.8.0) · [调参指南](https://docs.nvidia.com/dynamo/v1.8.0/kubernetes/auto-deployment/planner-live-retune)

3. **Mistral｜5 Nano / Flash 公开预览，API 和权重同时提供（12 月 17 日）。** Nano 是 95B 总参数、7B 激活；可和 Flash 分别试做批量任务、复杂编码。预览 API 每百万输入／输出 tokens：Nano **US$0.105／0.30**，Flash **US$0.21／0.60**。权重采用定制许可证，不是标准 MIT，企业自托管或转售前应核对条款。厂商在自家 200 个历史 PR 任务上报 Flash 解决率 77%；这不是其他代码库的预期通过率。[官方发布](https://mistral.ai/news/mistral-5/) · [预览说明](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)

## Agent 工具与研究

4. **Perplexity for Engineering｜一个会话可选执行机器与模型（12 月 17 日，上线）。** 从 Mac App 或 macOS/Linux CLI 发起，可在本机、已连接的远程机或 Perplexity 云端写代码、跑测试和准备 PR。需要含 Computer 的计划，消耗其用量。跟踪会话不等于迁移未提交文件、进程或本机凭证；选型时要确认实际执行位置，而不是只看在哪个设备发起。[发布公告](https://www.perplexity.ai/nb/hub/blog/introducing-perplexity-for-engineering) · [产品说明](https://www.perplexity.ai/help-center/en/articles/2026121702-what-is-perplexity-for-engineering)

5. **OpenAI｜研究人员能否说清 Agent 替自己做了什么决定？（12 月 18 日，内部研究）。** 94 名研究人员共收到并参与了 540 道理解题。对自己评为最高重要性的决定，研究人员在尝试作答的题里答对 **51%**，三选一随机基线为 33%。这是事后问卷，不是代码审查漏检率。可借鉴的是把 Agent 改了哪些关键前提、验证标准或实验口径单列出来，而不是让人只读最终总结。[研究原文](https://openai.com/index/human-oversight-of-ai-research/)

6. **LangChain｜raven-1 先按问题筛轨迹，再给结论和证据位置（12 月 16 日，上线）。** 同一条 Agent 轨迹里，「是否重跑验证」与「用户是否不满」需要看不同片段；raven-1 会保留相关片段的原始顺序，再把证据指回原记录。它已接入 LangSmith，可用于长轨迹筛查。成本和准确率来自作者团队的内部轨迹评估；被筛掉的证据不等于不存在，不适合单独作为放行依据。[产品公告](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories) · [架构与评估](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories)

**值得继续看：** 一是快模型做局部执行、强模型做规划时，在同一任务和预算下能否提高验收通过率，而不只是省 tokens。二是把关键决定和对应证据做成可独立核对的记录，让人能在关键状态改变之前介入。
