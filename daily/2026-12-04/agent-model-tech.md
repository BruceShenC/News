# Agent 与大模型技术热点｜2026-12-04

观察窗口：北京时间 12 月 3 日 09:00 至 12 月 4 日 09:00 为主，补充近 7 天内影响接入或选型的更新。产品公告按来源日期，论文标注 arXiv 提交日。

## 头部 AI 公司重大变化

1. **MiniMax M4 上线：API 和 MiniMax Code 可用，权重仍是预告。** 12 月 3 日 Vercel AI Gateway 公布接入，MiniMax 官方公告索引标注 12 月 4 日。M4 是原生多模态 MoE，2.74T 总参数、每 token 激活 66B、1M 上下文。API 百万 token 报价为输入 US$0.80、输出 US$3.10、缓存读取 US$0.05。架构上，MSA2 只关注选中的 KV 块，MFlashKV 把多数 KV 放在 SSD，HBM 留给热块与索引，并尝试用前一层计算覆盖读取延迟。长上下文值得测冷读和高并发的尾延迟，不能把厂商自测吞吐直接当成生产承诺。官方称待安全评估后开放权重，不能据此安排自托管。 [MiniMax 技术公告](https://www.minimax.io/blog/m4) · [官方价格](https://platform.minimax.io/docs/pricing/overview) · [Vercel 上线日志](https://vercel.com/changelog/minimax-m4-now-available-on-ai-gateway)

2. **Google：12 月 15 日起 Gemini Developer API 的 Argon 旧 ID 将转到 Carbon。** Google 在 12 月 1 日日志中确认：AI Studio 将下架 Argon 选项，API 旧 ID 自动路由 Carbon，按 Carbon 收费。两者标准档同为每百万输入 US$4、输出 US$20，但 Google 提醒 Carbon 在复杂任务上可能用更多 thinking tokens，单任务开支和延迟仍可能上升。依赖 Argon 的服务应显式测试 Carbon，重估输出预算和超时；Contributor Tier 资格不会随重定向自动转移。这是 Developer API，不是 Antigravity 的订阅权益变化。 [官方日志](https://aistudio.google.com/docs/changelog#12-01-2026) · [退役说明](https://aistudio.google.com/docs/deprecations#gemini-4-models)

3. **OpenAI：Dots 扩大覆盖，后台执行加入可见进度。** 12 月 2 日公告：受支持地区的成年 Plus 用户可用，欧洲经济区、英国、瑞士的成年 Pro 用户也纳入。Activity 视图逐步推出；用户可在对话跟看云电脑操作，并在支持的网站上批准使用已保存登录。重要变化不是多了一个聊天入口，而是后台任务、用户授权和可见结果开始分开呈现；具体入口仍取决于地区和灰度。 [ChatGPT 发布说明](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

## Agent 与模型技术

4. **ShellOrScreen：先知道用户电脑现在是什么状态，再决定走命令行还是界面。** 12 月 2 日预印本，207 项任务，必要情境不写在请求里。七模型对照中，给出关于情境的提醒和事实，平均成功率从 37.5% 到 67.9%；再明确用户真正意图后到 82.2%。仅添加两种现成的工具选择规则，效果仍接近无引导。工程上可先把任务相关状态整理给模型，而不是先写死 GUI/CLI 优先级；论文提供事实的收益不等于 Agent 能自行识别这些事实。 [论文与代码入口](https://arxiv.org/abs/2612.04217)

5. **ρ-bench：把“发现该做什么”和“收到命令后能做什么”分开测。** 12 月 2 日预印本，150 个任务族、三个业务领域、五种交互条件，分别改变信息量、目标显式度和行动权限。匹配对比中，领先模型组在自然开场的优势是 4.4 个百分点，给定明确目标则扩大到 11.0。不能拿执行榜单替代主动性评估；对实际工作流应另测是否发现机会、是否在授权边界停下、最终状态是否正确。论文是三个领域的基准，不是生产授权能力保证。 [论文与数据入口](https://arxiv.org/abs/2612.03181)

6. **Web-to-Table：只对证据不够的单元格追加检索。** 12 月 2 日预印本。三条管线共用实体匹配、按证据抽取和确定性融合，只换检索策略。作者在 1,200 个单元格上报告，自适应检索准确率 89.9%，逐格检索 85.1%、按实体检索 70.4%；自适应比逐格少约 41% 搜索、成本低约 26%。三种方法已填写单元格的精确率都约 95%，拉开差距的主要是填得全不全。适合做结构化调研或知识库汇总；上线时单独看证据覆盖、来源时效、冲突值和应留空的字段，不把这组公开网页实验外推到企业权限场景。 [论文](https://arxiv.org/abs/2612.03623)

**优先关注：**接入侧先排查 Argon 固定路由，旧 ID 不报错也会换模型；Agent 侧优先把“提供准确情境”做成可测的输入能力，再评估换模型或换执行工具能带来多少增益。
