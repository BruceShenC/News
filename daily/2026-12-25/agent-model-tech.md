# Agent 与大模型技术热点｜2026-12-25

本期最值得看的是 **OpenAI 把 PR 评审和 CI 诊断做成可配置的 API Agent**；模型侧，**Hy4.1 flash 与 GLM‑5.4 的公开权重**值得推理团队分别核对部署门槛。以过去 24 小时为主，补近几日未覆盖的重要变化。

## 头部 AI 公司重大变化

1. **OpenAI｜12 月 23 日，Agents API Beta 增加三个预置 Agent。** 分别用于 PR 代码回归审查、GitHub Actions 失败诊断和安全回归审查。评审可绑定 merge base、base tip 与 head；CI 诊断用具体 run ID，能查日志并对照历史运行。默认不启沙箱，使用 Vault 中凭据访问 GitHub 只读服务。**它提供审查证据，不替你提交、合并或签字。** 已有 Agents API Beta 访问、且能授权合适 GitHub 只读凭据的团队可评估；不是 ChatGPT/Codex 普通订阅自动开通。[官方配置文档](https://developers.openai.com/api/docs/guides/agents-api/configuration) · [CI 诊断](https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/ci-diagnosis)
2. **腾讯混元｜12 月 24 日，Hy4.1 flash 公开权重及 INT4 版本。** 约 220B 总参数、每 token 约 12B 活跃，支持文字和图片输入、文本输出、最长 1M 上下文。模型还用 Engram 查取学习到的局部序列表示。选型别把 12B 活跃当作 12B 权重加载，也别把 1M 当作单卡可用上下文；核对实际文件、设备分片、KV 占用与许可证。[模型卡](https://huggingface.co/tencent/Hy4.1-flash) · [官方 INT4](https://huggingface.co/tencent/Hy4.1-flash-INT4)
3. **智谱｜12 月 23 日，GLM‑5.4 公开权重。** 模型本身 11 月 23 日已发布，此次变化是官方仓库可见模型分片，不是又发了一个新模型。Loop Transformer 多次经过共享计算块；推理成本不能只按静态参数量判断。自部署要按实际框架版本和并行配置核对，并看随权重发布的许可证，不默认视为 Apache/MIT。[官方权重](https://huggingface.co/zai-org/GLM-5.4/tree/main) · [原始架构公告](https://z.ai/blog/glm-5.4)

## Agent 与推理研究

4. **Nested‑MoE｜12 月 22 日预印本：用一套训练产物面向多个显存档。** 按显存预算保留完整专家的嵌套子集，再联合蒸馏；小模型某个答案已过校验时，限制大模型在重叠专家上的直接梯度，减少把小档已答对的样例练坏。作者覆盖 7 个 MoE 基座、9 个基准，部分比较相对按宽度裁切的方案高 10–36 个百分点；是论文内对照，不是生产吞吐或任意硬件保证。[论文](https://arxiv.org/abs/2612.37744)
5. **Imagining｜12 月 23 日预印本：让流式多模态 Agent 学何时不回答。** 训练把连续音视频的情境写成分段文本，加入回复或保持沉默的标注，缓解真实交互流难以标注的问题。重点是等到足够证据再答，以及需要时主动答；不是把离线模型改成流式就能得到这些行为，也不能用文本训练结果代替真实麦克风和摄像头延迟测试。[论文](https://arxiv.org/abs/2612.38500)

**我会先验证两件事**：CI 诊断是否始终引用这一次运行的证据；新 MoE 是否能在目标设备上，以固定请求组合达到可接受的 TTFT、吞吐和质量。公开权重或能连上 API 都只是起点。
