# Agent 与大模型技术热点｜2026-12-20

北京时间 09:00 档。重点看过去 24 小时，补入近 7 日未报的重要发布；条目日期按来源标注。

## 头部 AI 公司重大变化

1. **12 月 18 日｜OpenAI：GPT‑Live‑1.2 上线。** 全双工从音频扩展到视频：模型说话时仍能接收画面和声音，API 可通过 `speech_eagerness` 调整接话时机。Plus、Pro、Business、Enterprise 的 ChatGPT 移动端可用实时视频和共享屏幕，API 也已开放；Free/Go 默认语音是 Quip，不等于获得同样的视频权限。适合实时带看和排障，但官方明确提示会漏掉快速动作、看错小字或误判步骤完成。[发布公告](https://openai.com/zh-Hans-CN/index/introducing-gpt-live-1-2/) · [API 文档](https://developers.openai.com/api/docs/guides/live)
2. **12 月 15 日｜Google DeepMind：Gemini Decision 2 可用。** 不是生成长回答，而是对预先定义的选项打分；支持文本、图片、音频、视频和 PDF。Google AI Studio 和 Gemini for business 已开放，官方列价 $0.10／百万输入 token，无输出 token 费。适合工单路由或多模态筛选；概率不能直接当成你业务上的正确率，仍需对“都不匹配”设兜底。[官方公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
3. **12 月 15 日｜NVIDIA：Nemotron 3.5 Decision 开放权重。** 同样把 Agent 的路由和分支判断做成独立的 8B 级决策模型，可自行部署和定制。NVIDIA 在单张 RTX PRO 6000 上报告的中位数约 18 ms 是其 Decision Index 测量，不是线上网络、排队和工具执行的总延迟。[技术公告](https://developer.nvidia.com/blog/?p=126405)

## 模型架构与训练

4. **12 月 18 日｜Liquid AI：ParaTTT（研究）。** 推理时把上下文写进一个小网络的权重，记忆大小不随上下文长度增长；原本逐 token 更新，ParaTTT 改为同时估计多个更新并迭代修正，收敛时恢复串行结果。它解决的是写入这类记忆的并行化，不代表现有 Transformer 可直接省掉 KV Cache，也不是商用延迟承诺。[论文作者技术说明](https://www.liquid.ai/blog/parattt)
5. **12 月 17 日｜Maincode：Matilda Quokka 1（开放权重）。** 用两个 Qwen 27B 模型的前后层拼接成约 40B 的稠密模型，用线性 Relay 接合后继续训练，最终可收图文、输出文本。公开了权重和训练说明，值得看已有底座怎么复用；节省幅度是作者对从头训练的估算，不是同预算实测。[研究说明](https://maincode.com/research/matilda-quokka) · [权重与模型卡](https://huggingface.co/Maincode/Matilda-Quokka-1-40B)

**最值得跟踪：把“选哪条路”从“生成答案”拆出来。** 在同一组路由样本上对比规则、专用 Decision 模型和通用 LLM，先看高代价误路由比例、回退率、端到端 P95，再比成本；不要把厂商单次模型延迟当整个 Agent 的收益。
