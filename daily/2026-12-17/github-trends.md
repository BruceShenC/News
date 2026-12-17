# GitHub 整体与 AI 趋势｜2026-12-17

观察时间：北京时间 12 月 17 日约 09:00。[GitHub Trending 总日榜](https://github.com/trending)的日增 Stars 是榜单显示值，不是用两次总量相减。官方周榜未能读取，另列 [GitStock 12 月 15 日周榜快照](https://gitstock.org/trending/weekly/2026-12-15)；两处时间和口径不同，不拼成同一排名。

## 整体开源项目

- **[Passenger](https://github.com/Zaneris/passenger)｜日增 523。** 基于 Avalonia 的跨平台 .NET IDE，打包 Roslyn 编辑器、调试器、Hot Reload、性能分析和面向 coding agent 的 MCP 接口。适合 C# / XAML 团队；README 链接了 0.5.7 的更新说明。试用时优先检查自家项目的调试和 Hot Reload，而不是只看能否打开项目。
- **[Trivy](https://github.com/aquasecurity/trivy)｜日增 48。** 同一个扫描器可检查镜像、文件系统或仓库中的依赖风险与配置问题。适合平台与 CI 团队。落地时固定扫描器与规则来源，用已知干净和已知有问题的构建产物验证门禁，别把扫描器成功退出当作产物安全。
- **[Fiber](https://github.com/gofiber/fiber)｜日增 33。** 基于 fasthttp 的 Go Web 框架，适合做轻量 API 服务。已有 Go 网关要评估迁移时，先验证现有 `net/http` 中间件、请求取消、流式响应与背压；不能拿框架跑分替代自身负载实验。

## AI 项目

- **[OpenAI Plugins](https://github.com/openai/plugins)｜日增 620。** Codex 插件样例与市场配置。仓库展示了插件清单、Skills、MCP 配置和 hooks 怎样分开组织；标准市场和 API key 登录用的清单也分开。适合平台团队参考目录规范；上榜不代表某插件适用于所有账号、环境或权限设置。
- **[vLLM Ascend](https://github.com/vllm-project/vllm-ascend)｜日增 6。** 面向华为昇腾的 vLLM 硬件插件，Apache-2.0。此次是上榜观察，不是高增长信号。适合多硬件推理平台；先对照 [官方 Ascend 文档](https://docs.vllm.ai/projects/ascend/)核查版本，再分别验证模型正确性、SSE/工具调用和性能。
- **[Production Agentic RAG Course](https://github.com/jamwithai/production-agentic-rag-course)｜日增 173。** Agentic RAG 工程课程仓库，适合用来学习和搭本地实验；课程示例不是线上质量证明，练习应单独检查召回、引用对应及零召回行为。
- **[LangBot](https://github.com/langbot-app/LangBot)｜周快照增 5,089。** 将模型、工作流和知识库接到多种聊天渠道。适合做企业机器人接入；渠道数量不等于能力一致，跨渠道至少要核对身份映射、线程、消息格式和失败回执。此数来自 12 月 15 日第三方周快照，非今日增量。

## 值得留意

1. **开发工具开始把可观测能力开放给 Agent。** IDE 调试接口和插件清单解决的是接入方式，仍需人确定访问边界和验证证据。
2. **多后端、多渠道的难点在兼容行为，而不只是能连通。** 尤其是流式结束、错误、身份和实际执行路径。

**优先看 vLLM Ascend 和 OpenAI Plugins。** 前者适合抽一组固定请求做跨硬件对照；后者先只读插件清单，做一个「插件声明的能力／实际授权／失败如何报告」检查表。没有安装或执行项目。
