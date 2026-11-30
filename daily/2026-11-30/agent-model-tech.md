# Agent 与大模型技术热点｜2026-11-30

观察窗口：北京时间 11 月 29 日 09:00 至 11 月 30 日 09:00 优先，补充近 7 日未报的进展及当天生效事项。未见需要单列的重大新模型首发。

## 头部 AI 公司重大变化

1. **Google Antigravity：11 月 30 日计划移除五个推理模型选项。** 官方表列 Gemini 4 Argon、Gemini 3.8 Flash、GPT-OSS-120b，以及 Claude Sonnet 4.6 和 Opus 4.6，未给出具体切换时刻。Free／Plus 仍可用 Gemini 4 Hydrogen；Pro 的 Claude Sonnet／Opus 5.5 要求非试用订阅，符合条件的设备试用有额外 Gemini 权益，但不要据此推断也有 Claude。若团队用 Antigravity 做固定回归，应重查可选模型和默认模型。这里是 Antigravity 模型列表，不是独立 API 停用通知。[官方模型表](https://antigravity.google/docs/models#reasoning-model)
2. **微软 Foundry：可从生产轨迹提出新版 Skill，但不会自动上线。** 11 月 24 日 Ignite 公告，近 7 日补充。多轮评估和 Insights 已正式可用；用轨迹、已有 Skill 和人工反馈生成候选 Skill 属公开预览。可把反复出现的操作错误转成带版本、可回滚的指引，但修不了坏工具或缺失的数据权限。把评估跑在只读或隔离资源上：优化流程可能实际调用工具，即使没有发布候选版本。[微软公告](https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/#continuous-improvement)

## Agent 与模型研究

3. **HoMe：让评估驱动记忆系统改代码，不只改提示词。** 11 月 25 日 UTC 提交的预印本。用会话级记忆版本和执行轨迹定位共性失败，再先小样本筛选候选。作者以 ReMe 为基线，LongMemEval-S 得分 0.888→0.916，查询阶段 token 43.9K→17.9K；但跨会话问答分项退步，而且查询用量不包含搜索优化全部成本。评估记忆系统应把旧信息覆盖、跨会话证据拼接单独设门槛，不能只看总分。[论文与分项表](https://arxiv.org/html/2611.34624v1)
4. **Engram：把历史调参结果和当时的假设一起保存。** 11 月 24 日 UTC 更新的预印本。在会话开始、生成候选和实际试验前分阶段取证，检查旧结论是否适用于当前模型。作者在两个广告模型上报告，比无记忆组少 47% 的试验达到后者第 32 次的结果。试验次数不是训练算力或总成本，结论也不能推广到其他模型家族。可借鉴的是把基线、预算和失败条件随经验一同保存，而不只记“最佳参数”。[论文](https://arxiv.org/html/2611.28356v2)

**接下来值得看两件事：** 编码工具换默认模型后，固定任务是否仍能完整执行；Agent 学到的新经验能否在留出任务上带来收益，同时不增加错误通过。
