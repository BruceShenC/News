# GitHub 整体与 AI 趋势｜2026-12-21

北京时间约 08:56 检查。[官方整体日榜](https://github.com/trending)、[Go 日榜](https://github.com/trending/go)和 [Rust 日榜](https://github.com/trending/rust)的数字是各自页面显示的日增 Stars，不是总 Stars，不跨榜排名。官方周榜本次未能读取；[第三方周快照](https://github.com/YunhaoDou/github-weekly-trending)最近更新于 12 月 20 日 12:11 北京时间，只作背景。

## 整体开源

- **[Dagu](https://github.com/dagucloud/dagu)**｜Go 日榜 **+8**。把脚本和容器任务写成声明式 YAML，用一个二进制运行，不必为小规模批任务先部署数据库。适合把散落的 Cron 收拢；先核对重跑、补跑时是否会重复产生业务结果。
- **[Silo Server](https://github.com/Silo-Server/silo-server)**｜Go 日榜 **+19**。自托管媒体服务，能直放时不转码，提供 Jellyfin 兼容 API。适合家庭媒体库；兼容 API 不代表现有客户端的播放、字幕与进度同步都等价。
- **[Bun](https://github.com/oven-sh/bun)**｜Rust 日榜 **+62**。把 JS 运行时、打包、测试和包管理放在一起。适合想缩短前端 CI 的团队；先用现有锁文件和原生依赖跑对照，不能把跑得快当成兼容。

## AI 开发与数据

- **[AG‑UI](https://github.com/ag-ui-protocol/ag-ui)**｜整体日榜 **+57**。给 Agent 到前端的消息、工具调用和状态更新定义类型化事件，适合同时接多个后端的 Agent 产品。它规范交互表示，不能替代后端状态的一致性验证。
- **[jcode](https://github.com/1jehuang/jcode)**｜整体日榜 **+180**。Rust 编码 Agent 宿主，让多会话共享后台进程。作者 12 月 20 日报告，10 个无界面会话跑五轮脚本共约 62 MiB；这是项目自己的小样本，不含真实仓库、模型服务和长任务的总占用。[原始说明](https://github.com/1jehuang/jcode#ram-per-additional-session)
- **[Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent)**｜Rust 日榜 **+44**。用持久 REPL 管理上下文，把工具或子 Agent 调用当作函数，适合研究长任务如何拆解。先用可回放的合成任务看中断后能否续跑，不把自主运行时间当成果。
- **[Cube Core](https://github.com/cube-js/cube)**｜Rust 日榜 **+61**。把指标、维度、关联和访问规则定义一次，再供 BI 和 Agent 使用。适合不想让同一指标在对话和报表里各算一遍的团队；先验证日期口径和访问限制是否在不同入口一致。

**两条观察：** 工作流工具在把运行过程从业务代码中拆出来；Agent 产品也在把交互协议和指标定义从模型生成中拆出来。**优先看 AG‑UI：** 用同一段合成事件分别一次发送和断开重连，检查最终 UI 状态相同、工具结果仍归属于原调用。只查了公开资料，未安装或实测。
