# 大模型训练与推理质量保障简报｜2026-12-12

**今天优先补两道门禁：续训验第一笔实际权重更新；P/D 分离验 KV 和量化元数据齐全。** 观察窗口为北京时间 12 月 11 日 09:00 至 12 日 09:00：5 项窗口内合入，1 项近七日追踪。以下实测来自项目贡献者，CI 另标。本期未独立运行训练、推理或回归；合入不等于已发稳定版。

## 训练与恢复

1. **TorchTitan｜容灾读取不能打断健康副本正在使用的权重。** 12 月 12 日 [#6690](https://github.com/pytorch/torchtitan/pull/6690) 合入。异步恢复线程读取状态时会触发 FSDP2 保存钩子，可能提前重新分片正在使用的参数，恢复端也可能收到完整形状而非预期分片。修复在训练线程开始当轮 quorum 前生成状态字典，后台改读此状态；不是每步深拷贝全部权重。作者在 CPU/Gloo 双进程 FSDP2 的新增回归中观察到旧实现两 rank 都扰动参数，修复后通过；另报 TorchFT 定向 35 项、checkpoint 133 项通过，未测 GPU 开销。**建议门禁：**让恢复读取发生在健康副本仍持有完整参数时，同时验健康副本当步、恢复端分片和重入后的首个更新。
2. **TorchTitan｜改配方续训，首步可能仍用旧学习率。** 12 月 8 日 [#6653](https://github.com/pytorch/torchtitan/issues/6653) 的作者在单 L40S、Llama3 debug 从 step 10 恢复：step 11 实际 LR **0.000500**，预期 **0.002500**；step 12 的 LR 才跟上，weight decay、betas、epsilon 仍旧。相同配方的连续训练与切段恢复对照正常。[#6663](https://github.com/pytorch/torchtitan/pull/6663) 仍为草稿，拟保留 checkpoint 的 moments 和 step、采用新配置；optimizer-only 恢复的 LR 优先级也会改变。新增 [CPU 用例](https://github.com/pytorch/torchtitan/pull/6663/files) 验恢复后设置及张量状态，未单独改变 epsilon 或执行恢复后的那一步更新。**建议门禁：**同一 checkpoint、固定梯度，分别验旧状态、新配置以及前两步真实增量，加入只错首步、只错 epsilon 和清零 moments 的负例。

## 推理与压测

3. **SGLang｜FP4 KV 传到了，漏量化 scale 仍会算错。** 12 月 12 日 [#55381](https://github.com/sgl-project/sglang/pull/55381) 合入。仅解决 host pool 启动失败后，P/D 传输仍缺每 token 的 scale；完整补丁才补上传输、备份和校验。作者在单 H100、Qwen3-0.6B、Mooncake TCP 上，拿相同 FP4 配置的合并部署作对照：8 条固定提示从仅修启动的 **0/8** 匹配到完整补丁的 **8/8**。共享前缀双轮共 18 次传输，15 次从已缓存前缀之后开始，作者仍报 8/8 匹配。实机数据早于最终 rebase，基础 CI 跳过；未实测 NVFP4、NIXL、RDMA 或 GPU 回撤。**建议门禁：**分别断言 payload、scale、实际传输后缀和输出，不把启动或传输成功当数值正确。
4. **SGLang Router｜开了缓存路由，写入和查询可能仍用不同的块键。** 12 月 12 日 [#51906](https://github.com/sgl-project/sglang/pull/51906) 合入。部分混合 SSM 引擎开投机解码仍发单 token 键，路由此前按算法配置猜成相邻 token 对，可能查不到缓存后按负载分配。补丁以 worker 实际事件做校准；作者 Rust 回归从「猜相邻对、收到单 token」起跑，校准后在正确 rank 命中完整前缀，关闭校准即失败。作者本地报 1,717 项通过、跳过渲染矩阵，[基础 CI](https://github.com/sgl-project/sglang/actions/runs/48898271676) 标为成功。TPU 配套分支的命中率和 TTFT 收益不能外推 GPU；不同 worker 报告冲突仍只告警。**建议门禁：**同时对账实际块模式、路由落点、匹配深度和重算 token。
5. **vLLM｜投机解码的预算表示变了，别漏空闲 rank 恢复分支。** 12 月 12 日 [#73722](https://github.com/vllm-project/vllm/pull/73722) 合入。主线 [DP Basic CI](https://buildkite.com/vllm/ci/builds/110165) 的 idle-transition 开始返回 500：预算从字典迁到 NumPy 数组，一处补充 draft 预算的逻辑仍按字典读。作者报告同一 CPU 测试文件旧版 **3 失败／28 通过**，修复后 **31 通过**；双 GB200 的两组 DP 用例旧版均失败、修复后均通过。贡献者披露 Claude Code 参与诊断、修改与测试，不代表独立验收或效率收益。**建议门禁：**保留「部分 rank 空闲→恢复→继续服务」的端到端回归，断言请求均有确定终态。
6. **SGLang｜TTFT 变短，也可能只是计时起点变了。** 12 月 12 日 [#57172](https://github.com/sgl-project/sglang/pull/57172) 合入。基准工具将长 `input_ids` 的客户端 JSON 序列化移到开表前。作者用两个本地 HTTP 服务比较旧／新请求字节、Content-Type、单／双地址分批和索引；未跑真实推理基准，vLLM 后端及替换的 HTTP session 仍走原路径。**建议门禁：**同负载分别报序列化、发出到首个有效输出、全程完成；新旧计时口径不能直接做性能 A/B。

**建议优先固化：** 恢复用例里分开断言「读到了、状态对、第一步确实对」；P/D 用例把「已就绪、元数据全、实际命中、输出一致」拆成四个信号。它们分别能抓住只靠 loss 曲线和只靠启动成功容易漏掉的问题。
