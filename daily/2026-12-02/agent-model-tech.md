# Agent 与大模型技术热点｜2026-12-02

观察窗口：北京时间 12 月 1 日 09:00 至 12 月 2 日 09:00，结合近 7 日。事件按一手来源日期标注；未独立复测厂商或论文结果。

## 头部 AI 公司重大变化

1. **Amazon Ergo 1.0 开放权重并上 Bedrock。** 12 月 1 日，面向编码和工具密集工作的 MoE 模型发布：总参数 1.1T、激活 55B、上下文 100 万 token。Bedrock 全球跨区档每百万输入／输出 token 为 **US$1／US$3**，缓存读 **US$0.03**、30 分钟缓存写 **US$1.25**；仅美国跨区档更贵。权重可下载，但采用 [Amazon 专用许可](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html)，55B 激活也不等于按 55B 模型准备部署资源。Amazon 报告 DeepSWE 74.2%，是厂商结果；Reuters 亦报道本次发布。选型时用同一编码框架、重试预算和验收规则比较。[模型卡](https://huggingface.co/Amazon-FMR/Ergo) · [定价](https://aws.amazon.com/products/ergo/pricing/) · [Reuters](https://www.reuters.com/business/retail-consumer/amazon-unveils-new-open-weight-ai-model-faster-chip-annual-conference-2026-12-01/)

2. **AWS 把 Agent 工具权限与成本拆开治理。** 12 月 1 日，Greenlight 开放预览：把业务约束写成策略，校验工具结构、回放调用、验证规则，再由 AgentCore Gateway 或 Strands Box 执行。它不替你覆盖所有旁路 HTTP 请求。同期 AgentCore 成本预览在三个美国区按会话、trace 和 span 展示估算成本，区分模型、工具、计算等项目；不是最终账单。对规模化部署，先验拒绝条件，再看每个验收通过任务的总成本。[Greenlight 技术文档](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html) · [AgentCore 公告](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)

3. **NVIDIA × AWS｜Rubin 已正式可用，但渠道与地区有限。** 12 月 1 日，72 卡单 NVLink 域的 P7-VeraRubin UltraServer 在北弗吉尼亚提供，8 卡 P7-Rubin 在俄勒冈提供，均通过 EC2 Capacity Blocks for ML。大互联域让超大 MoE 和长上下文部署多一种选择，但厂商公布的 GPU 算力、带宽倍数不是请求吞吐或成本倍数。对比集群时应控制模型、并行策略和输入长度，算满足延迟目标的吞吐。[AWS 正式公告](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/)

## 技术与研究

4. **工具调用｜给 Agent 看真实返回值，不只给工具定义。** 11 月 27 日预印本 Lightweight Tool Probing 先在隔离环境采样工具响应，任务中每步最多取三段历史样例，真实对象 ID 仍来自当次环境。作者在 BFCL 中报告 DeepSeek-V4-Flash 从 41.75% 到 49.75%，用量为原方案的 1.09 倍。样例帮助理解参数与返回结构，但不会自动覆盖权限变化和错误分支；实践只应使用无副作用、脱敏的样例。[论文](https://arxiv.org/abs/2611.36974)

5. **编码 Agent｜两个框架总分接近，做对的题却不一样。** 11 月 28 日预印本比较四款紧凑型模型和五套执行框架。在 411 道共同可判定题上，同一款 Qwen 在 DeepSeek harness 和 SWE-agent 分别解出 100、101 道，却只共同解出 63 道；在结果分歧的 75 道里，59 道两边都尝试过编辑。不能把差异简单归因于“是否肯写代码”。这是特定任务与配置的研究，不是所有框架排名；做选型应保留逐题结果和轨迹，别只比总分。[论文](https://arxiv.org/abs/2611.38385)

6. **视频模型｜视觉记忆容量可以独立于主干扩展。** 11 月 27 日预印本 MeT 用分层循环状态保留先前帧信息，输入变长时保留状态不随帧数线性增长。作者在视频分类／动作检测中报告收益，并在特定逐帧因果推理对照中报告约 3 倍速度；不是通用长视频问答或 LLM KV Cache 的结果。值得关注的是：主干与记忆可分别扩容，为流式视频提供额外的延迟、准确率权衡。[论文](https://arxiv.org/abs/2611.37432) · [项目主页](https://hustvl.github.io/MeT/)

**优先关注：** 编码和工具 Agent 评估，把「模型 × 执行框架」当成组合，逐题对照失败分布；Agent 工具网关则把能否调用、实际调用、账单归因分开验，不用一个成功状态代替三类证据。
