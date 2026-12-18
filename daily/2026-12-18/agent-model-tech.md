# Agent 与大模型技术热点｜2026-12-18

北京时间 09:00｜优先 12 月 17 日 09:00 至 18 日 09:00，补充近日未报的正式发布与研究。日期按来源发布口径；本期不把 Alpha 构建当正式推出。

## 头部 AI 公司重大变化

1. **Anthropic｜Claude Code v2.1.352：PR 评审触发有了补救路径（12 月 17 日，已发版本）。** 发布说明称，部分新 PR 在漏收打开事件后一直没有触发 Code Review；现在，随后发生的标签、评审人或编辑事件可触发评审。对依赖 AI 审查的团队，这改变了「漏触发后如何恢复」，不是全新 Claude Ship 上线，也不代表评审会覆盖每个 PR 或自动放行。只涉及已配置相应 Code Review 的仓库。[正式发布说明](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

2. **字节跳动｜Seed 2.2 Turbo、Coze 2.2 Turbo 上方舟，Seed‑World 走邀测（12 月 16 日大会与公告）。** Seed 2.2 Turbo 面向通用 Agent、办公和多模态理解；Coze 2.2 Turbo 明确面向企业 Coding 与 Agent。方舟公告同时写明两者的默认思考档位和图像 `detail` 规则有变化，已有客户端不宜只替换模型名就宣称兼容。Seed‑World 1.0 是另一类模型，API 仍须邀测，不与前两者视作同等开放。[火山引擎大会实录](https://docs.volcengine.com/docs/force/02-efficiency-growth-agent-foundation?lang=zh) · [方舟发布公告](https://docs.volcengine.com/docs/ark/model-release-announcement?lang=zh)

3. **Meta｜Muse Image 2 / Video 2：同一工作流可先定画面、再做带同步音频的镜头（12 月 15 日开发者公告，16 日消费端公告）。** Meta Model API 与 Muse Code 已提供模型接入；Video 2 的单段为 4–30 秒、720p，更长作品由多段拼接，不能把演示当成一次生成长片。官方视频 API 表对输入和输出视频秒均标 US$0.08，不能只按交付成片时长推算编辑成本。[开发者公告](https://dev.meta.ai/resources/blog/build-with-muse-image-2-and-muse-video-2) · [消费端公告](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/) · [模型及价格](https://dev.meta.ai/models/muse-video)

## Agent 研究与开放模型

4. **Hydra 1 Flash（Perplexity，12 月 16 日）：把异步协作训练进模型。** 321B 基座的开放权重配套独立运行框架；同权重的多个研究 Agent 可异步交换证据。外部 Vals 的法律研究榜显示该模型得分 **55.77%**，厂商说明这项验证是单 Agent 档，不能拿来证明多 Agent 协作的增益。值得看的是如何避免各 Agent 重复搜同一个证据；权重开放不等于部署轻量。[作者报告](https://www.perplexity.ai/en-GB/hub/blog/hydra-multi-agent-rl-for-research) · [权重](https://huggingface.co/perplexity-ai/hydra-1-flash) · [Vals 独立评测](https://www.vals.ai/models/perplexity_hydra-1-flash)

5. **SmolSwarm‑9B（Hugging Face，12 月 17 日）：少加成员，多训练如何配合。** 从同一基座成功的协作轨迹做自蒸馏，开放权重、数据和代码。作者在 AoPS Bench 报告：4 个训练后 Agent **76.0%**、每题平均约 **75,600 输出 tokens**；16 个基座 Agent **74.6%**、约 **360,000**。这是数学评测上的作者结果，输出 token 差异不是实测云账单，也不是研发任务成功率。[研究说明与资源](https://huggingface.co/blog/smolswarm)

6. **CertMem（12 月 15 日预印本）：长期记忆不必在冲突时硬选一个答案。** 它保存事实的来源、有效时间和依赖关系；只有在优先级规则允许的各种一致解释里答案都相同时才返回确定值，否则说明证据不足。作者覆盖 3 个基准、2 套 Agent 框架、3 个模型；结论依赖事实抽取和约束质量，不能据此信任任意记忆库。[论文与代码入口](https://arxiv.org/abs/2612.24625)

**值得继续看两条线：** 多 Agent 以相同预算和任务对比，先测减少了多少重复工作，再谈规模；长期记忆加入「有更晚记录，但未核实」和「上游事实已撤回」两类样本，验能否恰当地保留不确定性。
