# Agent 与大模型技术热点｜2026-12-17

观察窗口：北京时间 12 月 16 日 09:00 至 12 月 17 日约 09:05；较早的研究另标日期。本期精选 4 条。

## 头部 AI 公司重大变化

1. **Google DeepMind｜12 月 16 日：两款实时音视频模型上线。** Gemini Live 1 面向生产级语音 Agent；Gemini Live Duplex 1 能在讲话时继续听、看并主动插话，把过去较明显的轮流说话改成双向并行。两款均可在 Google AI Studio 试用并经 Live Interactions API 开发；官方明确接入 Gemini 手机端的是 Live 1。Duplex 主要针对英语优化；如果做中文语音质检，应单独验证打断后恢复，不直接套用英语榜单。这里是相对本周 Gemini 4 Live 的新模型发布，不是重报前次上线。[Google 官方发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) · [Duplex 模型卡](https://deepmind.google/models/model-cards/gemini-live-duplex-1/)
2. **Anthropic × Arm × HHMI Janelia｜12 月 16 日：Model Hardware Standard 向联网设备扩展。** 共同开发的接口让授权 Agent 能发现并操作设备，同时保留设备自己的限制；Arm 的工作将范围从单机延伸到多设备网络，也面向资源受限的传感器。**研究预览，仍在与合作伙伴验证；开源是计划，不是今天已公开发布。** 值得关注的是设备权限、发现和操作边界能否跨厂商保持一致，而不是把接口接通当作设备可安全自治。[Anthropic 官方公告](https://www.anthropic.com/news/model-hardware-standard-arm)

## 研究与开源

3. **HiDream Video｜12 月 14 日预印本：从生成片段到检验状态变化。** O1-Video 联合生成文字条件下的音视频；HiDream-A1 则用可编程任务测干预前后状态是否一致，作者公开了对应的 API World 项目。亮点是将“像不像”与“动作后状态对不对”分开。它仍是研究结果，不等于已验证通用物理规律或开放了全部模型。[论文](https://arxiv.org/abs/2612.22396) · [API World 项目](https://github.com/HiDream-ai/API-World)
4. **NVIDIA Research Nanolize｜12 月 7 日预印本，近期受关注。** 让编码 Agent 从行为规格重写仓库；先冻结原实现的行为检查，再验证新实现。作者报告 9 个仓库的代码 token 平均少 45.3%，通过 715 项冻结检查。值得关注的是把“改写”和“证明保真”拆开，不是把减行数当 Clean Code。只证明所选行为和检查覆盖范围，无法替代兼容、性能及后续维护验证。[论文](https://arxiv.org/abs/2612.10354) · [项目](https://github.com/NVlabs/nanolize)

**优先看两个方向：**实时 Agent 从轮流说话走向并行交互，重点验证抢话、撤销和恢复；Agent 改写软件时，从检查新代码长什么样，转向先定义并冻结旧系统哪些行为不能变。
