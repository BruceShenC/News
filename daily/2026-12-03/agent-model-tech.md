# Agent 与大模型技术热点｜2026-12-03

观察窗口：北京时间 12 月 2 日 09:00 至 12 月 3 日 09:00，兼顾近 7 天。事件日期按一手来源标注；预印本和厂商结果均未独立复测。

## 头部 AI 公司重大变化

1. **Google DeepMind｜Gemini 4 Live 与 Live Translate 开始推送。** 12 月 2 日发布。Gemini 4 Live 已进入 Gemini App 和 Antigravity，两款模型均在 AI Studio 和 Live API 陆续推送；API 的主动视频能力仍是预览。Google 公布的首段音频耗时较 3.8 Live 缩短至约三分之一以下，高思考档 Tau Voice v2 从 65.1% 升到 79.6%。这是指定条件下的测评，不是端到端 SLA。对语音 Agent，应分开量「首段应答」和「工具任务完成」：提前说一句“我去查”不等于后台做得更快。[Google 发布与可用范围](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)

2. **Anthropic × AWS｜Claude Managed Agents 进入 Bedrock 预览。** AWS 12 月 1 日公告，14 个区域可用。区别于仅从 Bedrock 调用 Claude 模型，这次由 AWS 托管长任务执行，工具和代码在客户自己的 AWS 账号里运行，Agent 和会话权限由 IAM 管理，可借助 CloudTrail／CloudWatch 审计。预览不是正式可用性承诺；服务不额外收费不等于免费跑，仍付模型和资源费用。选型关键是先核对会话权限、工具凭据、网络出口和执行日志，再迁移长任务。[AWS 公告](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) · [预览限制](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html)

3. **AWS Context 正式可用：让不同 Agent 共用业务术语和指标定义。** 12 月 1 日 AWS 公告，北弗吉尼亚、俄勒冈和爱尔兰可用。它给业务口径和规则建上下文图，通过 MCP 查图、检索数据源或查询数据；纳入 Agent 反馈自动学习、部分连接器和本体能力仍是预览。对统一知识网关，真正要验证的是：同一问题经过两个 Agent 是否使用同一指标定义，能否回溯数据来源，以及无权限的数据是否仍不可见，而不只是 MCP 能否连通。[AWS 正式公告](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)

## 技术与研究

4. **微软 Freehand｜强模型和弱模型需要的执行框架厚度可能不同。** 12 月 1 日预印本。作者把更多规划、记忆和执行决策留给模型，但仍提供执行环境和预算计量。对三类前沿模型与五个任务领域，作者报告 11 个设置平均提高 5.1 分、成本低 49%；换低档模型，原厂框架反而有优势。不能据此删掉生产权限或验收约束。更好的比较是保持沙箱、预算和验收一致，只改谁决定何时规划、检索、恢复或停止，再看逐题结果。[论文](https://arxiv.org/abs/2612.02442) · [项目](https://github.com/microsoft/FreeHand)

5. **Lumine 2｜实时视觉 Agent 把操作反应与较早事件分开记。** 12 月 1 日预印本；论文描述近 24 秒的近期历史叠加多分钟情节历史，配合专用推理引擎，在作者的一张 RTX 5090 上与游戏同机运行。作者报告完整通关特定游戏主线，另有权重和代码公开。游戏成绩不是办公 GUI 的成功率；可借鉴的是把单动作反应延迟、跨阶段记忆与完整任务成功分别测量。[论文](https://arxiv.org/abs/2612.02332) · [公开仓库](https://github.com/LumineResearch/Lumine2)

6. **Youtu-VL 2.0｜让视觉和文本共享专家池，但分别约束路由。** 11 月 30 日预印本。模型用 token 模态标签控制共享专家分工与路由，分别维护文本和视觉的负载平衡；词法 N-gram 记忆只激活在文本位置。作者在 32B 总参数、4B 激活的基础模型上报告 256K 窗口评测。窗口长度不证明最早帧仍可可靠定位，也不能用混合平均分推断某一模态不退化。[论文](https://arxiv.org/abs/2611.40926)

**优先关注：** 实时 Agent 同时记录首段响应与后台任务完成时间；Agent 框架选型固定任务、预算和权限，对照同一模型使用轻／重两套框架时分别在哪些任务失手。
