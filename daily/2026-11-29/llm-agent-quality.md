# 11 月 29 日｜大模型与 Agent 质量、测试与工程资讯

观察窗口：北京时间过去 24 小时优先，结合近 7 日。以下为公开报告或作者测试，我未运行相关引擎；尚未验证的根因、修复版本和生产影响不作定论。

1. **SGLang：Gemma 4 视频帧的注意力掩码偏离参考实现（11 月 28 日，用户报告）。** 在主干 `2800baa297`、Triton prefill、视觉双向注意力配置下，作者用无权重 CPU 小例子检查同一视频帧的两个位置：预期较早位置能看到较晚位置，实际掩码为 False。在 RTX 3090 上，双帧合成输入的 BF16 输出与使用 Transformers 掩码的 FP32 参考最大差异约 0.44；这个差值不是整模效果指标。回归建议先逐元素比较掩码，再测纯视频、图像加视频以及跨帧边界，最后才看端到端效果；未核实正式修复。 [SGLang #53750](https://github.com/sgl-project/sglang/issues/53750)
2. **vLLM：DFlash2 概率式起草打开后，出现一次重复 token 的输出退化（11 月 28 日，用户报告）。** v0.34.0、单 RTX PRO 6000 Blackwell、Qwen3.8-27B、NVFP4 KV cache；作者捕获到推理中途出现数百个感叹号，切回 greedy drafting 作为缓解。只有一次捕获，没有确定性最小复现，非有限候选分数只是根因假设。建议在固定目标模型、请求集和版本下，对照关闭投机、greedy drafting、概率式 drafting，记录异常重复率和首次异常位置；不要把抽样模式的逐 token 不同直接判成缺陷。 [vLLM #70538](https://github.com/vllm-project/vllm/issues/70538)
3. **vLLM：Qwen3.8-Flash-Next BF16 报权重未初始化，不能只看加载进度（11 月 28 日，用户报告）。** 在 v0.34.0、4 张 RTX PRO 6000 Blackwell、TP=4、开启专家并行时，日志先报权重加载耗时，随后 Worker 启动失败。作者称换 nightly 后可运行，但未核实具体修复构建。建议固定 checkpoint revision、镜像和并行配置，以「所有 Worker 就绪＋首条成功请求」判定，而不是日志中出现加载完成。 [vLLM #70537](https://github.com/vllm-project/vllm/issues/70537)
4. **SGLang：长前缀压测的内存增长发生在客户端发包前（11 月 28 日，作者对照，PR 开放）。** 在共享 131,072 tokens 前缀、128 条纯前缀请求的样本中，作者用 `tracemalloc` 定位到每条请求重复复制前缀。Windows/CPython 离线对照中，客户端准备阶段私有内存增量中位数由 138.21 MiB 降到 10.75 MiB，均在第一条请求发送前测量。旧缓存还保留旧布局。回归可用纯前缀和带独立问题的对照，验证每条请求的 token 内容不变，再分别量冷生成、缓存重载和实际发压；不要把客户端增量归因给服务端 KV Cache。 [复现与量测 #53747](https://github.com/sgl-project/sglang/issues/53747) · [候选 PR #53726](https://github.com/sgl-project/sglang/pull/53726)

**优先做两项：** 多模态升级门禁加一条视频掩码差分；长上下文容量报告把客户端准备与服务端稳态拆开。前者能在跑模型前判定语义差异，后者可避免误判压测瓶颈。
