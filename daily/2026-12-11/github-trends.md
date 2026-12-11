# GitHub 整体与 AI 趋势｜2026-12-11

北京时间 12 月 11 日约 09:03 读取 [GitHub Trending 日榜](https://github.com/trending)；「日榜 +」是页面显示的 Stars today，不是自行计算的过去 24 小时净增。官方周榜未能直读，周背景用 [GitStock 12 月 10 日 UTC 周榜快照](https://gitstock.org/trending/weekly/2026-12-10)；「周榜 +」是该站保存的 Stars this week，不与今晨日榜总数相减。分语言线索来自 [Ageshio 12 月 10 日归档](https://ageshio.dev/archive/2026-12-10/)。

## 整体开源项目

1. **[GPUI](https://github.com/zed-industries/gpui)**｜日榜 **4,522** 总 Stars，**+948**。Zed 的 Rust GPU UI 框架于 12 月 9 日从编辑器仓库拆出，用 Apache-2.0 独立发布，Zed 和 Delta 改从新仓库依赖，已有新的 crates.io 发行。适合在意原生桌面交互的团队；仓库独立不代表所有平台兼容性已验证。[拆分说明](https://zed.dev/blog/gpui-own-repository)
2. **[Grafana Loki](https://github.com/grafana/loki)**｜12 月 10 日进入 Ageshio Go 榜；同日主线新增实验性 TSDB 并行 chunk 引用扫描，默认仍串行。作者开发环境报告吞吐 554→622 MiB/s，不外推生产 P99。适合日志平台和 SRE；用同一查询、索引和并发对比结果集合、尾延迟和内存。[主线提交](https://github.com/grafana/loki/commit/71afc983b06002b530e56de49895f02d0089acb2) · [作者测试](https://github.com/grafana/loki/pull/26945)
3. **[Laravel for Rust](https://github.com/laravel/rust)**｜周榜快照 **3,116** 总 Stars，**+987**。沿用 Laravel 式的路由、请求校验、ORM、迁移和后台任务；仓库是应用骨架，另有 [Rust 核心框架](https://github.com/laravel/rust-framework)。可作 Rust Web 原型对照；骨架仍为 0.x，不把和 PHP Laravel 功能同名当成行为兼容。

## AI 相关项目

4. **[Hermes Agent](https://github.com/NousResearch/hermes-agent)**｜日榜 **270,215** 总 Stars，**+384**。v1.0.1 稳定版说明统一了桌面与终端里的 MCP 状态、停用与移除，并有插件能力确认。发布覆盖多个渠道，但已安装 .exe/.dmg 桌面版不随此次更新。适合做 Agent 工具治理的团队；验收先记录实际客户端版本，再检查同一工具是否真正停用。[v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)
5. **[MiniMax Code](https://github.com/MiniMax-AI/minimax-code)**｜日榜 **2,986** 总 Stars，**+201**。12 月 7 日的 0.8.5 从公开源码提交产出可校验的 CLI 包；作者报告 Linux/macOS 离线 CLI 和自备密钥测试，未跑 Windows 和线上服务验收。适合关心 Agent 制品来源的团队；GitHub 包和官方 npm CLI 共用包名和用户数据，内置更新仍跟 npm 渠道。[v0.8.5](https://github.com/MiniMax-AI/minimax-code/releases/tag/v0.8.5)
6. **[Unsloth](https://github.com/unslothai/unsloth)**｜周榜快照 **83,177** 总 Stars，**+2,189**。12 月 10 日 v0.1.932-beta 调整 Qwen4 推测解码和长提示处理，Qwen4 MTP 自动草稿宽度按上下文长度分档。适合本地模型与推理平台；速度数字是项目方报告。建议固定后端、模型和输入，分开看首 token、解码速度与输出一致性。[beta 发布说明](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta)

**值得先读 Loki 和 MiniMax Code。** 一个看优化究竟改善哪个读路径，一个看源码提交、实际制品和更新渠道能否对上。热度不是稳定性或安全证明，本期未安装或运行项目。
