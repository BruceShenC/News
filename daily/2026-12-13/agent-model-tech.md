# Agent 与大模型技术热点｜2026-12-13

**本期最值得关注：检索做得更好，不等于跨源答案更准确；同一模型换了云，也不代表接口和能力相同。** 优先观察北京时间 12 月 12 日 09:00 至 13 日 09:00，补充近 7 天未报进展。厂商与论文结果未独立复测。

## 头部 AI 公司重大变化

1. **Google Cloud｜GPT-6.3 Astra 在 Model Garden 标为正式可用。** 12 月 13 日核对模型卡，项目需启用并接受条款；支持文本、图片输入和 Responses API，不支持音视频输入、Chat Completions 或 Batch。这个增量是云渠道与接口边界，不是重复上期模型发布。网关别只按模型 ID 放行，应按提供商、模型、接口分开记录。[Google Cloud 模型卡](https://docs.cloud.google.com/gemini/platform/models/partner-models/openai/gpt-6-3-astra) · [OpenAI 接入说明](https://developers.openai.com/api/docs/guides/google-cloud)
2. **阿里通义｜Qwen-SVG 用一份可编辑代码表示图像、动画、文字与声音。** 12 月 10 日前后公开报告和示例。矢量路径负责形状、时间参数负责动作，声音用系数表示并由 JavaScript 解码，不是 SVG 原生播放音频。可以改对象、时间轴而不用重新采样整段，但受 SVG 表达力限制；未核实公开权重、推理代码或 API。[官方项目](https://github.com/QwenLM/Qwen-SVG) · [技术报告](https://arxiv.org/abs/2612.15631)
3. **Anthropic｜自动化 AI 研发灾难性风险评估由「低」改成「不确定」。** 12 月 10 日更新称，个别改进已能由模型端到端完成并用于生产，不等于已全自动化研发；「不确定」不是「中」或「高」。计划把未来前沿模型的风险评估扩展至预训练前与对外部署前，是公司风险判断与流程安排，不是独立审计。[官方说明](https://www.anthropic.com/news/risk-report-updates)

## Agent 与模型技术

4. **Databricks｜用一个专用模型改写查询、跨三类来源重排。** 12 月 11 日，Instructed-Retriever-2 已用于 Genie Agents / Genie One 的有关搜索，包括表和看板、文档、企业应用。它结合并发搜索和依据首轮结果的追问；厂商环境中前者约加半秒，后者串行多一跳约加四秒。公开与内部测试衡量检索，不等于最终回答正确率。知识网关可分别验候选召回、引用完整度与分源延迟。[工程文章](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data)
5. **Grafana｜开放权重的可观测性专用模型。** 12 月 10 日发布 O11y-1 Flash，基于 Qwen3.8-27B 做 LoRA，公开 BF16 / FP8。厂商报告 BF16 在 64 个查询、看板、调查任务中有 52 个三次均通过，基座为 41 个；服务商不同，FP8 未跑完同榜，不能沿用 BF16 成绩。适合先拿真实指标命名与历史故障验证。[发布与实验](https://grafana.com/blog/introducing-grafana-o11y-1-flash/)
6. **RoMem｜多 Agent 记忆保留谁拿到证据、何时交给谁。** 12 月 11 日 arXiv 批次。原始记录保留角色归属，协作图记录交接、反馈和依赖；跨角色取限定视图而非整段聊天。作者在三个框架的九种实验设置中八项最好，是基准结果，未证企业级权限。可按同一案例验交接证据可追溯、无关角色不见原文。[论文](https://arxiv.org/abs/2612.17124)
7. **StackEvolve｜编码 Agent 找性能改进，不自己签发结果。** 12 月 11 日 arXiv 批次。作者通过同机交错 A/B、基于证据评审与失败回退评估优化；8 GPU 的 verl 训练案例中，配对运行整步加速 2.32×，按 token 归一约 2.18×。两种口径不同，不能拿来预估其他负载、机器或采样策略。[论文](https://arxiv.org/abs/2612.16914)

**值得跟进：** 企业检索先验在相同权限下能否拿到可定位且完整的证据；同名模型跨云迁移，先用接口级能力矩阵挡住不支持的输入。