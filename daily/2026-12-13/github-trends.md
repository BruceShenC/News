# GitHub 整体与 AI 趋势｜2026-12-13

**今天优先看 Alloy 和 Weave Router：一个要防升级后仪表盘静默少指标，一个把路由决策和实际调用拆开验证。**

口径：北京时间 12 月 13 日约 08:58 读取 [GitHub 全站日榜](https://github.com/trending)、[Go 日榜](https://github.com/trending/go)和 [Rust 日榜](https://github.com/trending/rust)。「日榜 +」是页面的 Stars today，不是自行计算的滚动 24 小时净增。官方周榜未能直读，使用 [GitStock 12 月 12 日 UTC 周榜快照](https://gitstock.org/trending/weekly/2026-12-12)的 Stars this week 作背景，不拿它和日榜总数相减。功能和版本以各仓库为准，未安装或运行。

## 整体开源项目

1. **[Grafana Alloy](https://github.com/grafana/alloy)**｜Go 日榜 3,759 总 Stars、+5。面向指标、日志和链路的 OpenTelemetry 采集发行版。12 月 10 日发出 [1.23.0-rc.0](https://github.com/grafana/alloy/releases/tag/v1.23.0-rc.0)；[关联变更表](https://github.com/grafana/alloy/pull/7709)提示 Remote Write 2.0 队列不再暴露数项旧 metadata 计数。适合 SRE 和可观测平台：升级验收要查告警和仪表盘所需序列是否还在，不只是采集进程是否存活。RC 不是稳定版。
2. **[Argus](https://github.com/Ray-lea/Argus)**｜Rust 日榜 15,976 总 Stars、+1,458。Windows 本机进程与性能诊断工具。[v0.8.0](https://github.com/Ray-lea/Argus/releases/tag/v0.8.0)新增默认关闭的只读 MCP，另加第二种更新签名，但本版安装更新仍以原签名为放行条件。适合 Windows 桌面和终端运维：验收时区分「签名被记录」与「签名能阻止安装」。
3. **[Libredesk](https://github.com/abhinavxd/libredesk)**｜Go 日榜 3,721 总 Stars、+220。自托管客服工单台；[v2.10.0](https://github.com/abhinavxd/libredesk/releases/tag/v2.10.0)支持失败 webhook 重试与离线坐席跳过，12 月 10 日主线还有[门户与附件提交修正](https://github.com/abhinavxd/libredesk/commit/7adc12b)。适合自托管客服团队：开启重试后验送达、去重及工单状态，别把主线提交当成稳定版已分发。

## AI 相关项目

4. **[OpenBot](https://github.com/CopilotKit/OpenBot)**｜全站日榜 15,527 总 Stars、+229。给自托管 Agent 提供聊天客户端与团队工作区。[v1.2.18](https://github.com/CopilotKit/OpenBot/releases/tag/v1.2.18)从 1.2.17 升级无新数据库迁移，从 1.2.16 则仍需上一版的迁移。适合做内部 Agent 入口的团队：桌面端和服务器制品分别核版本，升级留两个起始版本，对比会话和权限数据。
5. **[Weave Router](https://github.com/weave-os/router)**｜全站日榜 6,296 总 Stars、+293。为编码 Agent 按请求选择模型与提供方。[仓库说明](https://github.com/weave-os/router/blob/main/README.md)区分只返回决策与真正转发的入口，[语义文档](https://github.com/weave-os/router/blob/main/docs/SEMANTICS.md)按步骤而非整段会话路由。依据是日榜和公开设计，不是新发版。适合网关团队先对照预期选择，再分开验证实际完成率和成本。
6. **[OpenWorker](https://github.com/andrewyng/openworker)**｜周榜快照 23,334 总 Stars、+2,919。桌面 App 为公开 beta；[Agent harness SDK](https://github.com/andrewyng/openworker/blob/main/harness/README.md)提供工具调用、审批、流式输出和持久会话，适合在产品里嵌入 Agent 的团队。12 月 10 日 [#1025](https://github.com/andrewyng/openworker/pull/1025)只是文档命名澄清，不是新运行时。可先确认批准前未执行、重启后待批准动作仍可查。

**共同变化：** 一是工具开始把显示或决策状态和实际执行状态拆开；二是升级影响越来越取决于起始版本、协议及部署路径。建议先读 Alloy 的迁移说明，再看 Weave 的决策接口。热度不是成熟度或安全认证。