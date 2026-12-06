# 大模型与 Agent 质量、测试与工程资讯｜2026-12-06

**今天最值得沉淀两条回归：推测解码要核对实际生效的验证宽度，离线 Beam Search 要同时断言生成长度与结束原因。** 一个是请求能跑但文本损坏，另一个是文本正常但终止契约不完整。

观察窗口：北京时间 12 月 6 日 09:00 前后，优先 12 月 5 日公开更新，补充近 7 日合入项与一个长期可用的 Agent 观测方法。以下实测均来自公开来源，未在本期另行运行。

## 测试 AI 系统：推理与训练

1. **vLLM DFlash：验证宽度配错，tok/s 更高也不算有效吞吐。** [12 月 5 日报告 #72100](https://github.com/vllm-project/vllm/issues/72100)从实际聊天里的异常标点入手。作者在 DGX Spark / GB10、vLLM `f247de72b` 的本地补丁版，固定 Qwen4-35B-A3B-NVFP4 和训练宽度为 8 的 DFlash2，通过同前缀对照观察到：`K<8` 的多组配置共 **19/44** 触发异常，K=8 **0/16**，关闭推测解码 **0/8**。这不是原版 vLLM 的复现，也不能据此规定 K 必须等于 8。讨论中的 CPU 检查区分了默认布局的 `K+1` 与 anchor-first 的 `K`；另一套带补丁的 SM80 环境中，K=7 实际宽度为 8，扫描 3,211 条已有响应未见该特定模式，但大多是重复提示。**建议：** 保存草稿检查点宽度、布局和实际 query 宽度，先做配置断言，再以关闭 spec 的输出作对照；先验输出，再报有效吞吐。异常根因、原版 GPU 复现和修复未证实。
2. **vLLM 离线 Beam Search：生成达到预算，结束原因却是空。** [报告 #72102](https://github.com/vllm-project/vllm/issues/72102)在 Tesla T4、vLLM 0.34.0、Qwen2.5-0.5B-Instruct FP16 eager 下实测。Beam width=2、`ignore_eos=true`、上下文上限 128，分别把新 token 预算设为 1、2、5；6 个 beam 的生成长度都对，`finish_reason` 却全为 `None`，预期为 `length`。普通生成、以及离线 Beam Search 到上下文上限，是作者报告的正对照。[开放 PR #72124](https://github.com/vllm-project/vllm/pull/72124)提出用 mock 每步返回非 EOS token，断言所有 beam 的长度和终止原因；该条是 PR 测试计划，不是已合入或 GPU 修后实测。**建议：** 把预算耗尽、上下文耗尽、EOS、主动中止拆成独立用例，不从文本或长度反推终止原因。
3. **SGLang：单实例启动通过，未覆盖同节点多实例加载。** [12 月 5 日 #55609](https://github.com/sgl-project/sglang/issues/55609)从两条启动日志定位到 checkpoint 读取前的页缓存处理，不是权重读取本身。DeepSeek-V4.1-Flash、CPU Engram、同节点并发启动且已有 checkpoint 页缓存，8×B300 / Linux 6.8 上，作者报告单 TP=8 约 **79 秒**，四个 TP=2 同启为 **5 分 04 秒至 19 分**；随后读取权重约 75 秒。[开放 PR #55610](https://github.com/sgl-project/sglang/pull/55610)提出按节点串行处理、跳过已无驻留页的文件，列出 CPU 单测与去掉锁、去掉跳过逻辑的对照；可见标准 CI 跳过，未见同拓扑修后耗时。**建议：** 按是否已有页缓存、单实例／多实例分组，分别记录页缓存阶段、权重读取和 readiness，而不是只看单 pod 启动。
4. **Dynamo 草案：给每段生成 token 标权重版本，而不是给整条响应贴一个版本。** [12 月 5 日 DEP #20130](https://github.com/ai-dynamo/dynamo/issues/20130)针对训练与 rollout 并行时，请求可能跨越一次权重更新。[开放前端 PR #19965](https://github.com/ai-dynamo/dynamo/pull/19965)作者报告协议单测覆盖交错 choice、空终止帧及重编号；关联后端适配仍需单独支持，不能视为上线。**建议：** 保留一条跨更新的请求，以两个已知权重版本做对照，断言每个 choice 的片段不漏不重、覆盖完整生成 token，终止帧无正文仍保留元数据；读回标签不等于验证张量，必要时另做检查点或输出对照。草案初期不覆盖推理解耦链路，不能直接当成 PD 方案。
5. **TorchTitan：单卡模拟分布式，checkpoint 要验恢复值和逻辑 rank。** [#6446](https://github.com/pytorch/torchtitan/pull/6446)与相关量化 FSDP 保存 [#6179](https://github.com/pytorch/torchtitan/pull/6179)均于 12 月 2 日合入。旧逻辑把 fake process group 当成真实多 rank，保存时等待不存在的 peer；#6446 为各逻辑 rank 独立保存。合入的回归用 fake world size=4、rank=2，保存 1–3 步，只留最后两步，再把值恢复到新模型；原生多 rank checkpoint 入口应明确拒绝，不能误读 rank 0。作者报告 CPU checkpoint 组件 133 项通过。**边界：** 此用例能提前挡住路径、保留策略与恢复值问题，不能替代真实多机重分片或故障恢复。

## Agent 工程 QA：把回执放进验收

6. **Claude Code 子代理：看到 `completed`，不等于直接父代理收到了报告。** [Hooks 文档](https://code.claude.com/docs/en/hooks#agent)区分前台结果和 `async_launched`；通过 [SubagentHandback](https://code.claude.com/docs/en/hooks#subagentstop) 上报时，正文在发送工具的输入，`last_assistant_message` 可以只是结束语。[历史开放问题 #108513](https://github.com/anthropics/claude-code/issues/108513)的作者在 Windows 11 / 2.1.319 报告三次，嵌套任务的中间状态显示完成，最终正文却到了主会话而非直接父代理；当前版本未复核。**可沉淀用例：** 用固定标记关联委派参数、子代理和预期接收者，分别验证同步返回、后台仅启动、报告和结束语不同、报告发错层级。以接收方记录为准，不以发送动作或共享 trace 为准。

**落地顺序：** 先把第 2 条变成便宜的契约测试，mock 负责覆盖原因分支，再用一张有代表性的 GPU 做小模型确认；只有在用到 DFlash 的部署上，再把第 1 条的实际布局与输出正确性放进吞吐门禁。
