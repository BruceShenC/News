# 大模型与 Agent 质量、测试与工程资讯｜2026-12-05

观察窗口：北京时间 12 月 4 日 09:00 至 12 月 5 日 09:00 为主，补近 7 天仍有工程价值的案例。日期按公开来源，PR 状态以本次查阅为准。以下实测均为作者报告，未独立复跑。

**今天可直接转成回归用例的两个场景：流式结束字段不能把 null 序列化成缺字段；Embedding 截断不能把模型依赖的结尾标记裁掉。**

## 测试 AI 系统：协议、模型输入与推理正确性

1. **SGLang：HTTP 200、文本齐全，客户端仍可能在最后一个事件失败。** [12 月 4 日 Issue #55291，含复现入口](https://github.com/sgl-project/sglang/issues/55291)。作者在 0.5.17（`29481685`）、RTX A6000、Qwen2.5-0.5B-Instruct 上发 Anthropic Messages 流式请求，`max_tokens=1` 且不传 stop sequences。3/3 次收到文本和 `message_stop`，但末尾 `message_delta.delta` 只有 `stop_reason: "max_tokens"`，缺应显式为 null 的 `stop_sequence`。作者另在 main `8026581a` 做了转换函数回放，不是整服务重测。**用例：**分别测长度终止、命中 stop 字符串和自然终止；长度终止断言「键存在且为 null」，不可只用 `get` 判空；再检查客户端是否接受整个流。 [Anthropic 流式协议](https://platform.claude.com/docs/en/build-with-claude/streaming)

2. **Dynamo：前端 Embedding 截断改变了模型实际看到的最后一个 token。** [12 月 4 日 Issue #20064](https://github.com/ai-dynamo/dynamo/issues/20064) · [修复 PR #20065](https://github.com/ai-dynamo/dynamo/pull/20065)。作者读代码发现按长度切片会删掉 EOS／SEP，随后在 macOS CPU、main `5bc19e8` 的预处理测试中复现。限长 5 的双字符串批次，旧版末尾是文本 token，补丁后保留 EOS；作者报告 44 项预处理测试通过，PR 仍开放。另用 Qwen3-Embedding-0.6B ONNX int8 对两组输入取向量，截断长度 8／16／24 时余弦分别 0.70／0.40／0.32，不是生产检索召回率。**用例：**锁 tokenizer revision，分别测恰好等长、超长、关闭 special tokens、直接传 token IDs；先验 token，再验向量或检索结果。

3. **SGLang：Ascend 上 QSA 更新的位置状态，串进了主注意力。** [12 月 4 日 Issue #55387，含独立脚本](https://github.com/sgl-project/sglang/issues/55387) · [修复 PR #55388](https://github.com/sgl-project/sglang/pull/55388)。作者用 Ascend 环境中的 CPU 张量隔离共享对象：主注意力先缓存位置 17，索引器再旋转位置 0 的压缩键；预期主注意力值不变，实际 64 个 cosine 元素有 58 个变化。补丁隔离每层的位置属性，作者此前的红绿用例通过；新基线复跑 NPU 时遇到 SSH 超时，不能当成当前 PR 全量验证。此前 BF16 诊断中，5 个选例的工具调用进入决策由 4 个随 P/D 切点变化降为 0 个，不能当线上发生率。**用例：**先测状态是否互相污染，再在目标硬件对照 eager／graph 的 token 决策。

4. **vLLM：Qwen4 量化部署，能启动不代表配置切换后结果仍正确。** [12 月 4 日 Issue #71952，含配置](https://github.com/vllm-project/vllm/issues/71952)。作者在 `qwen4` 开发镜像（`f247de72b`）、两张 RTX 3090、TP2、RadixArk Qwen4-35B-A3B-NVFP4 上报告两类现象：QSA indexer 的 FP8 路径编译失败，BF16 路径避开；在可启动的基线中，单独开启 Mamba 共享前缀 checkpoint 或指定编译 mode 3，固定温度 0 的四项门禁都从 4/4 到 3/4，同一道数学题失败，撤回改动恢复。是单一量化权重、硬件和小样本观察，未证实根因或通用修复。**用例：**把硬件／dtype 能力探测与按开关做输出差分拆开，记录实际走到的 kernel 与配置。

## 测试 Agent 与 AI 辅助测试

5. **Langfuse：Skill 已安装、被实际读取、产物正确，分别验。** [12 月 3 日工程文章](https://langfuse.com/blog/2026-12-03-engineering-the-langfuse-skill) · [公开 Harbor 套件](https://github.com/langfuse/coding-agent-testing)。公开 Skill 套件 93 项、分四组，使用同一起始工作区比较无 Skill、生产版和候选版；注入内容摘要与轨迹关联，由独立 verifier 给分。版本在可用列表不证明已加载，且部分评分用 LLM 判分。**用例：**同一规格要求保存 17 后从本轮导出物读回 17；校验器独立持有预期值与 run ID。输出 12 判失败，旧轮次导出的 17 判来源不符，当前产物正确但缺加载证据只能证明结果对，不能归功于 Skill。这是可复用做法，不是作者公布的提升幅度。

6. **Green CI, Swallowed Errors：清除告警，不代表异常契约修对了。** [预印本，12 月 1 日提交](https://arxiv.org/abs/2612.02421)。作者构造了文档要求异常向上传播的案例，用隐藏测试区分「静态告警消失」和「异常真传播」。在合成研究里，普通 CI 放过了 85.8% 的这类错误修复；在真实函数研究中，加可执行契约检查降低了 5 个受测 Agent 中 4 个的这类错误。比例只适用于研究选定的异常形态。**用例：**给异常路径加明确断言，要求修前失败、修后通过，并保留成功路径作为对照。

**先落地两项：**网关回归加入末帧的「键存在且值为空」断言，成本低、覆盖严格 SDK；Embedding 网关若会改写 token 或限长，再加末尾 EOS／SEP 保留和短输入不变两个门禁。两者都比只检查 HTTP 200 更能发现问题。
