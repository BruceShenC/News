# GitHub 整体与 AI 趋势｜2026-12-25

今天我会优先看 **gRPC‑Gateway 的协议适配边界**和 **sccache 的编译缓存**。一个能借来改 API 回归，另一个可能省 CI 重复计算，但两者都需要真值和对照。

北京时间 12 月 25 日约 09:01 核对[整体日榜](https://github.com/trending)、[Go 日榜](https://github.com/trending/go)和 [Rust 日榜](https://github.com/trending/rust)。日增用页面 Today 数字，不是总 Stars，也不推断持续涨势。官方周榜未能读取，周增单列[第三方快照](https://github.com/YunhaoDou/github-weekly-trending#top-100-overall)（北京时间 12 月 24 日 13:26），不与官方日榜混排。

## 整体开源项目趋势

1. **[gRPC‑Gateway](https://github.com/grpc-ecosystem/grpc-gateway)**｜Go 日榜 **+3**。从 protobuf 服务定义生成 HTTP/JSON 到 gRPC 的反向代理，适合同时维护两套入口的团队。契约测试别只对成功 JSON：同一请求还应校验字段省略、显式零值及错误状态映射。
2. **[sccache](https://github.com/mozilla/sccache)**｜Rust 日榜 **+11**。重用编译结果，适合 Rust/C/C++ 构建占 CI 大头的团队。看同一候选冷/热对照端到端时间；命中率高不等于测试可跳过，也不能视作候选版本的验收证据。
3. **[Polars](https://github.com/pola-rs/polars)**｜Rust 日榜 **+22**。用 Rust 数据引擎处理表数据，适合分析、基准统计和批处理。框架迁移先对齐空值、类型和排序结果，再比较内存和耗时，别拿不同语义的查询比峰值。

## AI 项目趋势

4. **[Monty](https://github.com/pydantic/monty)**｜整体日榜 **+118**。为 Agent 提供受控的 Python 子集和宿主函数调用，适合研究怎样把小段计算与主程序隔离。它不是完整 CPython；若做选型，先列必须支持的语法、依赖、资源限制和宿主能力。
5. **[Gemini DemoLab](https://github.com/google-gemini/demolab)**｜整体日榜 **+560**。公开 Gemini 团队用于研究与界面演示的多技能仓库，适合设计、前端和 QA 拆解演示如何被构造与验证。仓库中的偏好比较来自作者设置，不代表独立评审；榜单星数是整仓，不计给单项 Skill。
6. **[T3 Code](https://github.com/pingdotgg/t3code)**｜整体日榜 **+1,051**。为 Claude Code、Codex 等提供统一操作入口，适合并行看多个开发会话。是否能保住同一工作区、候选提交和实际会话，需要断开重连核对，不能用“窗口还在”代替。
7. **[Orca](https://github.com/stablyai/orca)**｜整体日榜 **+3,035**；第三方近周快照 **+19,541**。围绕多 Agent 会话组织工作，适合研究并行开发的统一工作台。热度有两个不同窗口的记录，但不意味着能自动解决跨 PR 的依赖冲突。

**两个观察**：多 Agent 前端解决的是“看得见和接得上”，不解决候选集成的正确性；基础工程组件虽然日增较小，仍能直接借鉴可重复的协议和构建验证。

**小试建议**：先用 gRPC‑Gateway 做一个手写的请求/响应真值表，跑直连与经网关两条路径；再用 sccache 对同一候选记冷/热构建时间与产物一致性。仅核对公开资料，未安装或运行。
