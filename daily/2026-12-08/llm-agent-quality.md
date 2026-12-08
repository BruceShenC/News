# 大模型与 Agent 质量、测试与工程资讯｜2026-12-08

**今天优先补两道门禁：压测按实际处理的 token 算吞吐；评测先验证评分器能读懂等价答案。** 两个问题都是模型没换，报告数字却能大幅变化。观察截至北京时间 12 月 8 日 09:00；下列执行结果均来自公开作者或项目，未做独立复测。

## 推理、训练与接口质量

1. **SGLang｜压测发的是文件里的 prompt，吞吐却按命令行默认长度算。** 12 月 7 日，[#55994](https://github.com/sgl-project/sglang/issues/55994) 由 AI 辅助找出，作者用 CPU mock、固定 2 秒 prefill 和 2 秒 decode 复现。两个 50-token 请求实为 **50 prefill tok/s**，旧报告却写 **1,024 tok/s**；50/1,051 的混合输入实为 **550.5 tok/s**，旧报告仍写 1,024。[#55995](https://github.com/sgl-project/sglang/pull/55995) 改为按实际请求 token 求和，作者报告 6 个 CPU 测试通过，合入未确认。无需 GPU 就能回归：固定时钟，覆盖等长、异长和默认合成输入，按实际 token 重算，再和 JSONL 对账。
2. **vLLM｜打开批不变性，不保证热前缀和冷前缀逐位一致。** 12 月 7 日，[#72489](https://github.com/vllm-project/vllm/issues/72489) 的作者在 H100、DeepSeek-V2-Lite-Chat、`FLASH_ATTN_MLA`、主线 `a7b9358` 加 fork 测试中对照。同一 1,324-token 输入，热路径命中 1,024 token，和冷路径在报告所列 315 个 logprob 行全都不同，最大绝对差 **0.398**；该组开启 197-token 分块后逐位一致。根因线索是新处理 token 数影响实际内核选择。作者方案 A 在 fork 的 8 个对照用例通过，但 32k 冷 prefill 从 **723.1 ms → 1,285.6 ms**；这不是已合入修复或端到端 SLA。验收要分别跑冷、热与分块，记录真实后端和 long-prompt TTFT。
3. **TorchTitan｜算子提速与训练数值一致性要分开验。** 12 月 7 日[主线提交](https://github.com/pytorch/torchtitan/commit/b90e1b5)，[变更 #6552](https://github.com/pytorch/torchtitan/pull/6552) 把稀疏索引器 teacher 的 CUDA 乘法改为 BF16/FP16 输入、FP32 输出。作者报告 GB300、4k Kimi K3.1-Pro 形状下，算子 **33.22 → 12.49 ms**，相对 FP64 误差 **3.26e-7 → 9.21e-7**，不再逐位一致；批不变模式保留原路径。PR 记录 GPU 对照和双卡 DeepSeek-V4 debug loss/grad norm 检查。整步收益是按层外推，CP 和完整训练未验证。上线门禁宜分开看算子容差、短程 loss/梯度和长程收敛。
4. **Dynamo｜非流式 Responses 成功返回，不代表耗时字段可信。** 12 月 7 日，[#20236/#20237](https://github.com/ai-dynamo/dynamo/pull/20237) 记录旧非流式完成响应把 `created_at` 复制给 `completed_at`。作者在 macOS arm64、Rust 1.96.1、提交 `e007449` 做协议层测试：回退生产改动时新断言失败，修后 205 个 Responses 单元测试通过；未跑真实后端和 GPU 端到端，PR 未合入。建议让 mock 请求跨过时间戳粒度，再检查完成时间；不完整响应应为 null，用户侧延迟仍单独用单调时钟记录。
5. **SGLang｜同一原始输出，非流式 LFM2 丢了工具调用之间和之后的文字。** 12 月 7 日，[#55941](https://github.com/sgl-project/sglang/issues/55941) 在 macOS CPU、Python 3.12、`ea9480e` 用两个无副作用的样例工具和三段文字定位。两路都解析出两次调用，但非流式只剩第一段。[#55942](https://github.com/sgl-project/sglang/pull/55942) 尚未合入，作者报告修后复现脚本两路一致、工具解析单测 798 通过、6 个预期失败。建议把文字、调用次数与有序参数分别断言，不要只数有几个 tool call。

## 评测质量

6. **SGLang MMMU｜评分器把解释的首字母当成选项。** 12 月 7 日，[#56026](https://github.com/sgl-project/sglang/issues/56026) 先用真实题目的选项在 `a45533e` 本地重放，再把答案正确、只改表述的输出喂给评分器。用 “Choice” 引出正确字母时，**847 道中 620 道被判错**；无答案的拒答也可能被判成 B 或 C。这是评分器实验证据，不是模型真实准确率。[#56028](https://github.com/sgl-project/sglang/pull/56028) 增加用例，但作者未能在本地跑新单测。应用到自己的评测：让等价表述同分，让拒答和歧义单独计数，不要回退成猜第一个选项。

**建议先落两项：** 把输入 token 对账加到压测 JSONL；给评分器维护一份小型答案变体集，包括裸字母、带解释、选项原文和拒答。两项都能先在 CPU 上验证，不必等 GPU 环境。
