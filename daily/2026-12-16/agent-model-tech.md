# 12 月 16 日｜Agent 与大模型技术热点

观察窗口：北京时间 12 月 15 日 09:00 至 12 月 16 日 09:00；论文另标提交日期。发行范围、价格和研究结果以所附一手来源为准，未自行调用模型。

## 头部 AI 公司重大变化

1. **Google DeepMind | Lyria 4 开始推出（12 月 15 日）。** 先产出带时间戳的歌曲结构，再按段落、乐器轨或歌词修改，不必每次重生成整首；可生成 45 秒到 5 分钟。Flow Music 已开放，Gemini API / AI Studio 已提供生成和编辑入口，API 人声上传尚未上线；Gemini App 则是符合条件的 Ultra 用户早期预览，App 编辑功能还未跟上。重要的是可局部修改，不只是输出更长。[Google 发布说明](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)
2. **Anthropic | Claude Science 扩到符合条件的 Team / Enterprise（12 月 15 日更新）。** 研究能力从独立桌面应用移入 Claude，组织管理员需开启。原独立应用在 Pro、Max、Ultra、Team 的停用日期为 12 月 16 日，Enterprise 为 2027 年 1 月 8 日；历史项目不会自动迁移。如果已有研究成果留在旧应用，先核对实际迁移和权限，再以新入口接续。[Anthropic 公告](https://claude.com/resources/articles/claude-science-easier-to-use-and-share)

## Agent 技术与研究

3. **Sakana AI | 开放编码 Agent 的核心运行框架，默认模型仍走 API（12 月 15 日）。** Sakana Code 核心与 CLI 为 Apache 2.0，控制循环、工具、中间件和界面可换；Fugu Max v2 在服务端调度不同模型，通过 API 提供，官方每百万输入/输出/缓存 token 报价分别为 **US$1 / 4.50 / 0.10**。macOS 有桌面端，macOS/Linux 有 CLI。开源运行框架不等于开放默认权重或推理离线，成本和效果数据属厂商测量。[Sakana 原始发布](https://sakana.ai/sakana-code-release/)
4. **上海 AI Lab | Sage-Decision-1.5 五个尺寸进入官方仓库（12 月 15 日）。** 从 0.8B 到 27B 的图文决策模型系列，不是又一个单纯按文字生成能力排序的版本。值得关注小模型是否能接住固定格式的选择或判断任务；仓库上架不等于托管服务已可用，也不能推断业务数据上已校准。[InternLM 官方模型列表](https://huggingface.co/models?author=internlm&sort=created)
5. **AS1Bench | 把 Agent 的中间决策单独测（12 月 14 日 UTC 提交，预印本）。** 数据集有 15,696 个文本样本、8 个领域和 80 类任务，覆盖技能选择、记忆相关性、输出验证等，分别做多选、二元判断或等级评分。它能帮助判断什么环节适合交给小型决策模型；部分样本由前沿模型参与复核，局部得分不是任务端到端成功率。[论文原文](https://arxiv.org/abs/2612.22634)

**值得继续看：** 一是把模型调度和 Agent 运行框架分开换，在同一任务上量归因与成本；二是先用本地样本校准「检索结果是否该采纳」这类局部判断，再看实际任务完成率是否提升。
