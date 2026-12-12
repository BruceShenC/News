# Agent 与大模型技术热点｜2026-12-12

**先看两件事：GPT‑6.3 Astra 能按需回看音视频片段，Copilot 能在一个模型回合里串联多个工具。** 观察以北京时间 12 月 11 日 09:00 至 12 日 09:00 为主，补充前一日未报更新。论文按 arXiv 公布批次，指标为厂商或作者报告，未独立复测。

## 头部 AI 公司重大变化

1. **OpenAI｜GPT‑6.3 Astra 分批推出，Responses API 加入长时推理 Beta。** 12 月 11 日，ChatGPT 和 Codex 向 Plus、Pro、Business、Edu、Enterprise 推出；各入口到达时间可能不同。用 ChatGPT 登录的 Codex CLI 需 0.177.1 或更新。API 每百万输入／缓存输入／输出价格为 **$8／$0.40／$40**，与 6.2 Astra 相同。Responses API 的 `video_read` 让模型选择片段回看；persistent reasoning Beta 单轮最多 24 小时，不等于已验证完成。OpenAI 称标准和快速模式的 API 服务速度提高 25%，并非端到端时延保证。[发布](https://openai.com/index/introducing-gpt-6-3-astra/) · [API 日志](https://developers.openai.com/api/docs/changelog) · [Work/Codex 可用性](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)
2. **GitHub｜Copilot 程序化调用工具公开预览。** 12 月 10 日更新。模型可在受限 JavaScript 环境串接依赖调用、遍历和过滤，再把结果交回模型。CLI、Copilot App、VS Code 和 SDK 支持，默认关闭；企业席位遵守组织策略，每个调用仍走原有权限、hooks 和沙箱。试用时同时看模型往返次数、工具总调用数和结果能否追溯。[GitHub 更新](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/)
3. **Google｜Gemini 4 Developer API 缓存写入拟于 2027 年 1 月 12 日收费。** 12 月 11 日公告，缓存写入按基础输入价 **1.25×**，默认最短有效期 5 分钟；命中读仍是 **0.05×**。可按请求停用新写入，Batch 暂不受此次影响。一次性长请求和高复用 Agent 循环不要用同一个平均命中率预算，分别量实际写入与命中 token。新费率未生效。[更新日志](https://aistudio.google.com/docs/changelog#12-11-2026) · [缓存计费](https://aistudio.google.com/docs/caching#gemini-4-caching-pricing-changes)

## Agent 与模型技术

4. **Typed Plans｜把工具计划写成带类型的结构，再按需复核。** 12 月 11 日 arXiv 批次。计划明确数据引用和返回类型，小验证器筛查，仅将疑难步骤升级。在 BFCL Non-Live，作者报告相关性得分 **91.2 对基线 91.8**，复核器调用约为基线的 1/9.5。概率检查不能取代权限规则或确认任务终态。[论文](https://arxiv.org/abs/2612.17231)
5. **Partial Replay｜长任务失败后先找最早偏离点，而非从头重跑。** 12 月 11 日 arXiv 批次。保留失败前轨迹，由独立 Agent 给一条反馈，再离线重跑后半段。τ-bench 航空任务中，作者报告同一所测小模型从无干预 **20% 到单次干预 32%**；这是离线干预，不证明能在线发现错误，也不应盲目重放有副作用的步骤。[论文](https://arxiv.org/abs/2612.17271)
6. **FM-Pochi-32B｜公开权重，也公开训练数据、代码和中间检查点。** 12 月 11 日 arXiv 批次。基于 Olmo-3.1-32B-Think；作者称评测所用权重在 IMO 2026 开赛前已经公开。结合证明搜索，六题经专家评分 **21/42**，高于当年铜牌线 **16/42**。是研究系统的等效成绩，不是正式获奖或裸模型单次生成的分数。[论文](https://arxiv.org/abs/2612.17241)

**值得跟进：** 长时推理和工具合并都改变了「一次调用」的成本口径。拿同一组多步任务对照时，同时记录可验证完成率、实际费用和最终产物，不只测 token 单价或工具速度。
