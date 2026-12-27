# Agent 与大模型技术热点｜2026-12-27

北京时间早间核对，优先最近 24 小时，补最近数日未报的技术进展。以下将产品变化与研究原型分开。

## 头部 AI 公司重大变化

1. **12 月 24 日｜Mistral 更新 Vibe 编码 Agent 的运行框架。** [官方公告](https://x.com/MistralAI/status/2136113685974421903)称更新的是 harness，未宣布更换权重。[Artificial Analysis 首发测评](https://artificialanalysis.ai/articles/mistral-5-flash-and-nano)与[当前榜单](https://artificialanalysis.ai/agents/coding-agents/comparisons/mistral-vibe-vs-opencode)显示，在 Vibe 的 max 档，Nano 31→42、Flash 43→47。这是 **模型＋Vibe＋推理档位** 的得分，不等于裸 API 或其他宿主也提升；官方发布，未核实每个客户端的生效版本和配额。
2. **12 月 25 日｜阿里云百炼北京节点新增快手 Kling 视频模型。** [官方变更日志](https://help.aliyun.com/en/model-studio/newly-released-models)列出 V4.5 Preview 与 V4 Flash 系列。V4.5 Preview 可由文本、首帧或首尾帧生成带音频的 3–45 秒视频，可直接生成 1080p 或先出 480p 草稿；Flash 的参考素材版本支持编辑并保留原音。是**新增分发入口**，不是快手首次发布，也不代表所有区域或账号已开放。

## Agent 与推理研究

3. **12 月 24 日｜TokenBox：视频推理不用在「全取 KV」和「全重算」之间二选一。** [论文](https://arxiv.org/html/2612.40534v1)在 vLLM 中联合管理更小、更易复用的视觉 token 与 KV；按请求选择取回哪段、从视觉 token 重算哪段。4 种视频负载下，作者报告平均首 token 延迟最多降 45.6%，达标吞吐为最佳基线的 **1.1–1.9 倍**。达标要求 90% 请求同时满足 TTFT 与 TPOT；收益随帧复用和瓶颈变化，并非通用容量倍数。
4. **12 月 24 日｜Agent 交接的风险不只是丢字，而是改了信息的地位。** [State in Plain Words](https://arxiv.org/abs/2612.40097)在来自 6 个公开语料的 360 个任务中，发现 16.8% 的单步交接出现无依据的状态变化，例如把要求写成建议。即使被问到的主题都能回找到，Agent 仍有 32.7% 的决策不同于读取原始记录时；这个数是决策变化率，不等于错误率。设计上可把「已验证／待验证／仍有效的约束」分栏，并保留原始记录链接。
5. **12 月 23 日｜SKIM：固定目标的机器人任务，选关键原始记录，而不是重写全历史。** [论文](https://arxiv.org/abs/2612.39037)分别筛选视觉观察、计划、动作反馈和经验，再按阶段调阈值。作者在长程仿真任务中报告输入 token 少 53%、延迟低 24.4%、平均成功率高 8.3 个百分点。对象是固定物理任务，不能外推到未来意图未知的通用助理。

**建议优先关注两件事：** 评编码 Agent 时把模型、harness 和预算分别锁定；评多模态缓存时用同样的视频帧做高／低复用两组，报告同时满足 TTFT 与 TPOT 的吞吐，而非只看命中率。