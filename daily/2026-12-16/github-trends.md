# 12 月 16 日｜GitHub 整体与 AI 趋势

北京时间约 09:01–09:04 查看 [GitHub 整体日榜](https://github.com/trending)和 [Go 日榜](https://github.com/trending/go)。官方周榜参数页未能读取，周背景另查 [GitStock 12 月 15 日固定快照](https://gitstock.org/trending/weekly/2026-12-15)，不与日榜或定时净增合并。版本发布时间按 UTC 原日期；未安装或运行项目。

## 整体开源项目

1. **[rusty-teams](https://github.com/danieldaeschle/rusty-teams)**｜整体日榜。第三方原生 Teams 客户端。[12 月 15 日 v0.10.0](https://github.com/danieldaeschle/rusty-teams/releases/tag/v0.10.0) 增加访客组织原地切换和其他 Outlook/群组日历，适合桌面客户端开发者观察。不是微软官方客户端，企业账号先核查组织政策与登录方式。
2. **[iosbackup](https://github.com/razeencheng/iosbackup)**｜Go 日榜。把 iPhone/iPad 备份放到 NAS 或 Linux。[12 月 14 日 v1.6.0](https://github.com/razeencheng/iosbackup/releases/tag/v1.6.0) 增加实验性远端 USB 配对，以及快捷指令触发和状态查询；适合自托管用户。评估先做一轮小范围还原，再把「任务成功」当成功备份。
3. **[Gotify](https://github.com/gotify/server)**｜Go 日榜。轻量自托管消息推送，适合 CI、批任务和运维告警。[12 月 4 日 v3.2.0](https://github.com/gotify/server/releases/tag/v3.2.0) 已加入 MCP 发消息接口和客户端操作按钮，这是较早版本背景，不是今天新发布。接入前分别验告警触发、路由和客户端实际收到。

## AI 项目

4. **[Agent Substrate](https://github.com/agent-substrate/substrate)**｜Go 日榜。面向平台团队的隔离 Agent 执行底座。[12 月 15 日 v1.1.0](https://github.com/agent-substrate/substrate/releases/tag/v1.1.0) 增加 IPv6、WebSocket 出站及预览版外部卷/快照，收紧 worker 出站规则。现有自定义 DNS 或遥测出站可能要重新核对；别把预览卷快照当生产回滚保证。
5. **[Context Mode](https://github.com/mksglu/context-mode)**｜整体日榜页面标 **970 stars today**；独立的 GitStock 固定周榜标 **4,998 stars this week**。用本地索引检索长工具输出，不必把整段日志带进模型上下文。[12 月 13 日 v2.2.20](https://github.com/mksglu/context-mode/releases/tag/v2.2.20) 调整清理逻辑，保留仍在用的存储。适合常让 Claude Code 或 Codex 看 CI 长日志的人；命中关键证据比节省字节更重要。
6. **[deja-vu](https://github.com/vshulcz/deja-vu)**｜Go 日榜。和 Context Mode 的当前工具输出不同，它重点索引已有编码会话。 [12 月 12 日 v0.25.6](https://github.com/vshulcz/deja-vu/releases/tag/v0.25.6) 增加可用键盘浏览的静态导出，并在多个 MCP 读操作落实客户端及项目策略。适合需要翻查旧决策的研发；本地索引仍需核查项目权限、保留和删除边界。

**今天的两条线索：** 编码 Agent 的检索开始分成「这次运行的证据」和「以前会话的经验」；自托管工具则从能运行，转向能确认恢复、送达和运行边界。**优先看 Context Mode**：用合成日志让同一错误出现在不同 attempt，核对是否找回当前失败的原始行，而不只是返回一段相似文本。平台侧若考虑隔离底座，再读 Substrate 的升级说明，先审计旧出站依赖。
