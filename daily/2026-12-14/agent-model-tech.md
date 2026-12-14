# Agent 与大模型技术热点｜2026-12-14

截至北京时间 12 月 14 日 09:00，优先查最近 24 小时。头部公司的重要变化以下面已核实的版本、预览或公开资料为准；落在窗口外的内容注明原始发布日期，未把周末转载算成新发布。

## 头部 AI 公司重大变化

1. **阿里云百炼：`decision-model-preview` 今天按公告下线。** 11 月 28 日公告、12 月 14 日生效；迁至正式版 `decision-model`，不要假设旧 ID 会自动转发。两者都见于同一结构化决策接口文档，但不代表业务结果兼容。若用于工单分流或 Agent 路由，先核对字段、选项映射和阈值附近的误判，并用正式版重新校准原阈值。确切停服时刻和实际账户状态未验证。[阿里云公告](https://www.aliyun.com/notice/118907) · [接口文档](https://docs.bailian.console.aliyun.com/zh/model-studio/decision-model-api)
2. **GitHub Copilot：结构化决策模型开放公测。** 12 月 12 日官方更新。SDK 的 `decisions.ask` 在共享上下文里可一次回答最多 32 个判断、选项或评分问题，并返回各答案概率；CLI 支持在非交互脚本中调用。面向所有 Copilot 套餐，但不出现在交互式模型选择器。适合把意图路由、人工升级和质量分类从长对话中单独拆出；概率仍需用业务标注校准，不能直接当变更门禁。 [GitHub 更新日志](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/)
3. **OpenAI Codex：Persistent 模式进入 CLI 预发布交互。** 北京时间 12 月 13 日 01:32 的 0.178.0-alpha.4 包含 TUI 的 `/persistent`、运行状态与 Tab 介入，以及符合条件的新会话用 `/goal` 启用 Persistent；04:04 的 alpha.5 又收紧会话切换、恢复、分叉时对已确认权限和工作区根目录的继承。这是长期任务功能在客户端的进展，不是所有模型或稳定版已经默认采用；同日稳定版 0.177.4 不能视作包含这组 alpha 新能力。试点优先核对切换会话后的权限边界与停止后任务是否真正结束。 [alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.4) · [技术改动](https://github.com/openai/codex/pull/67315) · [alpha.5 对比](https://github.com/openai/codex/compare/rust-v0.178.0-alpha.4...rust-v0.178.0-alpha.5)

## 近一周补充

4. **Hugging Face：共享线索不一定优于投票，取决于信息怎样分布。** 12 月 11 日公开本地实验。四个 4-bit Qwen3-4B 实例用事实公告板；同预算、分散证据、较大生成上限下，60 题中比独立多数票多答对 10 题（+16.7 个百分点），但与独立 `pass@4` 同为 22/60。相同证据下也有提升，可能来自重新关注已有线索；不能仅凭这个小试点外推。比较协作时，除了总分，应固定生成预算，再拆分“有没有新增证据”和“投票阶段是否丢了正确答案”。 [作者实验和数据](https://huggingface.co/blog/training-swarms-part-2)
5. **FDABench2：数据 Agent 不只要记得，还要知道何时旧经验失效。** 12 月 10 日预印本，覆盖 15 个企业型数据空间、742 个查询。作者在 Full 版本报告复用流程让工具调用少 81%、成本少 60%；但数据空间变化后，少有 Agent 能同时答对变化前后的问题。结果只代表该基准。评测上把同流程复用、学习业务定义、规则或数据变化拆成三组，最后一组用独立真值比较变更前后，不能让过期答案算命中。 [论文](https://arxiv.org/abs/2612.16865)
6. **Ai2 预告下一代 Olmo：72.6B 总参数、每 token 约 4.1B 激活。** 12 月 10 日公开的早期结果，用 3,072 颗 TPU v4 对 14 万亿 token 预训练；每八层一层全注意力，其余采用 Kimi Delta Attention。作者报告初步结果与 Olmo 3 32B 相当或更好，训练计算量约少 70%，但后训练仍在进行，本次不是权重发布，也不代表推理成本同比例下降。关注的是公开训练配方与跨框架的损失曲线对齐。 [Ai2 原文](https://allenai.org/blog/google-cloud-neurips)
7. **Vercel 的生产样本：开放权重赢了量，不等于赢了全部预算。** 12 月 9 日报告，付费 AI Gateway 客户的开放权重文本 token 占比从 2025 年 12 月 7% 升至 2026 年 11 月 62%。同月自报身份的 Agent 约占支出三成，按长输入、缓存和高频调用推断的“Agent 型负载”才达到 89%；两者不是同一个指标。样本只代表 Vercel，支出按标价估算。模型选型时用实际缓存、重试和复核成本算“一个合格任务多少钱”。 [Vercel 数据和方法](https://vercel.com/blog/the-state-of-production-ai-in-2026)

**接下来值得跟踪：** 把高频结构化决策从长任务里拆出来单独评估；长任务则把暂停、重启、恢复、权限和历史状态分开验收。多 Agent 也不必先扩数量，先查有没有可交换的独立证据。
