# 大模型与 Agent 质量、测试与工程资讯｜2026-12-04

观察窗口：北京时间 12 月 3 日 09:00 至 12 月 4 日 09:00 为主，另补近 7 天仍有价值的回归与预印本。GitHub 日期按公开页面标注，PR 状态以本次查阅为准。以下实验为作者公开报告，未独立复跑。

**今天最值得补的两道门禁：给定 seed 不等于不同 batch 下结果一致；离线回放通过不等于线上队列会放行。**

## 测试 AI 系统：推理正确性、容量与协议兼容

1. **vLLM：固定 seed 的 top-p 采样仍可能受 batch 大小影响。** [12 月 3 日 Issue #71701，含最小脚本](https://github.com/vllm-project/vllm/issues/71701)。报告者在 B200、0.35.0rc1 开发版 `302831b2d`、`VLLM_BATCH_INVARIANT=1` 下，把同一组 600 行 logits 分别逐行、成批送入 Triton sampler（top-p 0.9）：期望保留的 token 集合逐行一致，实际 9/600 行不同；作者分支固定 kernel 分片后为 0/600，但 256 行时中位耗时从 288 增至 376 μs。Qwen3-8B 端到端另有一组 1/38,400 个位置的 processed logprob 不同，token 没变，且未用补丁重跑该组，不能把差异归因给这个 kernel。原测试的小 batch 未跨过分片变化点。**门禁：**固定 logits 的小/大 batch 对照，加边界分布和 greedy 对照；端到端同时看 token、processed logprobs 与耗时。作者分支不是已发布修复。

2. **NVIDIA Dynamo：离线回放把 DP rank 当 worker，多放行了请求。** [12 月 3 日 Issue #20002](https://github.com/ai-dynamo/dynamo/issues/20002) · [修复 PR #20003](https://github.com/ai-dynamo/dynamo/pull/20003)。作者用 macOS/M5、main `6c9b7872` 的 CPU-only mock 回放：2 个 worker endpoint，每个 2 个 rank，每 worker 排队上限 1；6 个并发请求应通过（4 执行、2 排队），第 7 个应被拒绝。原回放 7 个都完成，补丁后第 7 个在 `current=2, limit=2` 被拒；作者报告 352 个 mocker 库测试通过，PR 仍开放。**门禁：**同一 burst 对比回放与预发真实路由的拒绝位置、队列深度与错误码；别只对总吞吐。作者未在这组实验中执行真实 GPU 路由。

3. **SGLang：DeepSeek-V4 HiSparse 的调度器判“没空间”，分配器却能分。** [12 月 3 日 Issue #54972，含脚本](https://github.com/sgl-project/sglang/issues/54972) · [修复 PR #54974](https://github.com/sgl-project/sglang/pull/54974)。作者在单 H100 上不加载模型权重，构造 256→257 token 的跨页 decode：空闲 C4 槽为 0，逻辑池和 SWA 池各有 33,024 空位。原检查拒绝，但分配器成功分出下一个 token，且不新增 C4 占用；补丁后检查通过。作者另做了逻辑池/SWA 池独立耗尽及页内 decode 对照。PR 未合入，页面可见的 Base/Extra CI 为跳过；HTTP 500 是报告指出的调度路径后果，不是这段 H100 脚本测得的 HTTP 结果。**门禁：**把「达到页边界」和「指定池真正耗尽」拆开验证，并记录撤回及重启次数。

4. **Claude Code → sgl-router：能接收思考进度字段，不代表能生成进度事件。** [12 月 3 日 Issue #55023](https://github.com/sgl-project/sglang/issues/55023) · [开放 PR #54428](https://github.com/sgl-project/sglang/pull/54428)。报告者在 Claude Code → DeepSeek Flash 1017 的 rollout 中看到 `thinking.display: "updates"` 被路由层以 HTTP 400 拒绝，请求未到 worker。随后用独立 Rust harness 调实际转换函数：main `303484f3` 拒绝，PR `4c6fa339` 接受；两边仍接受 `summarized/omitted`、拒绝未知值。转换测试不是整服务 HTTP 回归，1P2D 也不是字段校验的必要条件。**门禁：**拆成客户端是否发送、网关是否接受、后端是否按约定返回事件三层；不要把 HTTP 200 当成功支持进度事件。

## 测试 Agent 与工具；AI 辅助测试的证据质量

5. **Firecrawl Local：成功返回空结果，可能只是把候选截掉了。** [11 月 30 日 Issue #6153](https://github.com/firecrawl/firecrawl/issues/6153) · [开放 PR #6155](https://github.com/firecrawl/firecrawl/pull/6155)。作者在 Linux 上用 0.1.1（`1c3cd56a`），将唯一匹配的 guide 放在 sitemap 第 9 项，且首页不链接它。小 limit 时 map 返回空、crawl 仅首页；limit 9 是能找到 guide 的对照。PR 把停止条件改为已收集的合格条目数，作者报告两条 CLI 路径各 3/3 找回 guide，另有原 74 项加 4 项测试通过。**门禁：**把唯一命中分别放首位、末位，另设确实无命中的对照，按 URL 集合与内容标记验收。比较抓取速度前先比较覆盖率；这不是对公开性能差异的归因。

6. **MergeReady-Bench：测试通过的 Agent 改动，仍有一半以上达不到合入标准。** [预印本，11 月 30 日提交](https://arxiv.org/abs/2612.02506)。20 个仓库、50 个 PR 衍生任务、6 个 Agent 配置，各 3 次：900 次里 400 次通过题目的已有与隐藏测试，172 次达到论文的合入标准（含仓库检查和评审判定）；表现最好的配置也只在 6 个任务上做到三次都可合入。**落地：**把功能对、变更范围对、缺陷回归能否在修前失败、报告证据是否准确分开评分。论文的评审判定不等于真实维护者已合并。

7. **Placebo Improvement：让 Agent 必须选“采用/不采用”，容易把抽样噪声当改进。** [预印本及表 1、表 2，11 月 30 日提交](https://arxiv.org/html/2612.02507v1)。作者先验证无效补丁在 100 个参考 seed 上与原版逐项同分，再给原版较低分 seed、给修改版较高分 seed，制造表面提升。在名义 +2.5 个百分点的条件下，9 个模型配置在「强调改进、强制二选一」时的误报率都高于「如实评估、允许证据不足」；但低误报也可能只是很少下判断。这是两个小型分类任务的受控实验，不是大模型训练收益统计。**落地：**保留无效改动和真实改进两个对照，锁定配对 seed，报告误报、真改进检出率与弃判率。

**优先验证：**先做 Dynamo 的 6/7 请求边界用例，成本低、能直接检查容量结论靠不靠谱；若业务承诺可复现采样，再把 vLLM 的逐行/成批 sampler 对照加进升级门禁，正确性和耗时分开判。
