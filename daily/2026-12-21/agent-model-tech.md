# Agent 与大模型技术热点｜2026-12-21

北京时间 09:00 档。优先近 24 小时，回补近 7 日未报的重要变化；日期按一手公告，不把周末转述当新发布。

## 头部 AI 公司重大变化

1. **12 月 18 日｜Meta 发布 Muse Glimmer 1.5 开放权重。** 30B 稠密多模态模型，面向本地编码和工具任务；官方提供全精度、量化权重及 DFlash‑2 草稿模型。GGUF 图文组件约 17.4 GB＋1.9 GB，是文件大小，不是运行所需内存；长上下文、并发和不同运行时的性能仍要分别看。[Meta 公告](https://research.meta.ai/blog/muse-glimmer-1-5) · [部署说明](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md)
2. **12 月 18 日｜Anthropic 预告下一代 Opus 的预训练研究限制。** 官方称届时将限制特定 LLM 预训练工作；应用内遇到限制时将自动回退到较早的 Claude，API 可选择启用回退。不是当前 Opus 已全面变更，也不是所有 RL 或内核任务都受限。做研究自动化时应把「请求的模型」和「实际完成任务的模型」分开记录。[官方政策说明](https://www.anthropic.com/news/expanding-safeguards-ai-research)
3. **12 月 18 日｜NVIDIA 发布 Nemotron‑Labs Cascade‑3。** 约 30B 总参数、3B 激活，混合 Mamba、MoE 和少量注意力层，权重可下载。值得对照同规模编码模型；3B 激活不等于只需加载 3B 权重，配置支持的 1M 上下文也不是延迟或有效召回保证。[NVIDIA 项目目录](https://research.nvidia.com/labs/nemotron/projects/) · [模型卡](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)

## Agent 与多模态

4. **12 月 18 日｜Prime Intellect 发布 INTELLECT‑4。** 在 DeepSeek‑V4‑Flash 底座上后训练的 284B／13B 激活模型，和递归 Agent 宿主一起设计：在持久 Python 内核里调用工具、分派子任务和压缩上下文。权重与技术报告已公开。官方评测使用为它设计的宿主，对手配置不完全一致，不宜据此把收益全归到模型。[公告](https://www.primeintellect.ai/blog/intellect-4) · [技术报告](https://www.primeintellect.ai/papers/intellect-4.pdf)
5. **12 月 17 日｜腾讯混元 Hy Image 3.5 正式版。** 面向多参考图编辑、透明图层和组图，公告列出的腾讯云 API 2K 价格为 **¥0.20／输出图**。正式端点和 Preview 的输入输出能力不完全相同，不能按同名互换；价格也不是整条创作流程的成本。[混元公告](https://hy.tencent.com/research/hy-image35) · [API 文档](https://indonesia.tencentcloud.com/zh/document/product/1300/83708)

**最值得跟踪：** 编码 Agent 的评测应同时记录「模型＋运行时／宿主」。对比时先固定任务、工具权限与预算，再分别换模型和宿主；否则很难判断收益来自模型能力、工具编排，还是为了跑完付出了更多调用。
