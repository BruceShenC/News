# GitHub 整体与 AI 趋势｜2026-12-14

**今天值得先看的是两种“绿灯”：HyperFrames 把本地可渲染状态交给 CI 判断，llmfit 则提醒我们，算出“放得下”或“估计跑得快”仍不是实际推理达标。**

北京时间 12 月 14 日约 09:02 读取 [GitHub 全站日榜](https://github.com/trending)、[Go 日榜](https://github.com/trending/go)、[TypeScript 日榜](https://github.com/trending/typescript)。数字是读取时页面的「总 Stars / stars today」，不等同自行测得的 24 小时净增；官方周榜此次无法直接读取，补用 [GitStock 12 月 13 日冻结周榜](https://gitstock.org/trending/weekly/2026-12-13)，只写对应快照的周口径，不当作今天实时值。发布细节按项目原文，未安装或实跑。

## 整体开源项目

1. **[Pocket ID](https://github.com/pocket-id/pocket-id)**｜Go 日榜总 **10,903**，页面 **+41**。面向自托管应用的 passkey／OIDC 身份服务。[v3.1.0](https://github.com/pocket-id/pocket-id/releases/tag/v3.1.0)增加按客户端允许范围提供群组信息的 `client_groups` scope/claim，修正 macOS 上 Firefox 的 passkey 注册。身份平台应分别确认「用户能登录」和「应用只收到获准群组」；从 v2 迁移要按项目的破坏性变更指南。
2. **[D2](https://github.com/d2lang/d2)**｜Go 日榜总 **26,144**，页面 **+18**。用文本描述架构、时序或依赖图。[v0.11.0](https://github.com/d2lang/d2/releases/tag/v0.11.0)新增 HTTP 渲染服务与 SVG 可访问标题、描述，同时改变默认样式和布局。适合架构文档流水线；升级拿同一批图检查标签不重叠、箭头所指不变、无障碍元信息没丢，不只看导出成功。
3. **[Infisical](https://github.com/Infisical/infisical)**｜冻结周榜总 **34,010**，周 **+2,254**。给平台团队管理密钥、证书和访问。[v0.167.26](https://github.com/Infisical/infisical/releases/tag/v0.167.26)新增 ZeroSSL 外部 CA 与自动化 DNS CNAME 验证，审计日志导出过滤条件提供有上限的计数。可用两组非生产身份验证证书签发的状态可追溯、导出计数的上限明确；计数有上限不能当作日志全集。

## AI 相关项目

4. **[llmfit](https://github.com/AlexsJones/llmfit)**｜全站日榜总 **40,174**，页面 **+202**。按设备或集群资源估计模型能否装入及推理速度。[v1.1.24](https://github.com/AlexsJones/llmfit/releases/tag/v1.1.24)更新 Blackwell 的带宽估算，并把 Kubernetes 缺显存标签与其他运行环境的提示区分开；[原变更](https://github.com/AlexsJones/llmfit/pull/1366)报告核心与 CLI 冒烟测试。适合本地推理和容量预筛；对同一量化模型、上下文和并发，分开记录显存、TTFT 与输出 token/s，不能拿估算替代 SLA。
5. **[Hindsight](https://github.com/hindsightai/hindsight)**｜冻结周榜总 **72,550**，周 **+7,402**。面向 Agent 的长期记忆库。[v1.3.2](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2)为 Pydantic AI 2.x 提供集成，并改变追加旧会话时的分块处理。[作者复盘](https://github.com/hindsightai/hindsight/pull/7227)称旧逻辑在分块规则升级后一次追加重处理 49 块中的 37 块，并把其中事实日期改成追加时间。适合做记忆工程的团队：用同一历史会话跨版本追加一句，独立检查旧事实及原始日期，不只看新增内容可搜。
6. **[HyperFrames](https://github.com/heygen-com/hyperframes)**｜TypeScript 日榜总 **102,014**，页面 **+2,731**。基于网页组合视频，可接入 Agent 产片工作流。[v0.10.42](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.42)的 `doctor --json` 区分本地能否渲染，支持并行编码多 worker WebM 片段。适合自动化内容工具链；探测状态、最终成片与音画同步应各有一个断言。发布说明没有给可泛化的加速比例。

**今天的两个趋势：** 一是预检越来越可机器读取，但仍需真实产物验证；二是数据和权限要按操作前后的契约核对，登录、追加、导出成功都不是完整证明。优先看 **Hindsight** 的跨版本旧事实保留，或 **HyperFrames** 的「预检通过＋低成本样例真渲染」双门禁。热度不等于成熟度或安全性。
