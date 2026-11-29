# 11 月 29 日｜GitHub 整体与 AI 趋势

**今天值得看的是两类研发工具：把 Agent 计划变成人能审的文档，以及让 CI 诊断的结论带上可复核证据。**

数据口径：北京时间约 09:01 读取 [GitHub 全语言日榜](https://github.com/trending)。官方周榜本次无法直接读取，使用 [公开镜像](https://githubtrending.today/weekly/) 标记为 11 月 28 日 15:00 的快照。下面明确标注「日榜」或「周榜镜像」，数字为该页面总 Stars 和区间增星字段，不是统一截止时间的滚动净增。未列周值不等于零，本期不把日榜排序当增速排序。

## 整体开源项目

- [NGINX](https://github.com/nginx/nginx)｜日榜 **33,764 / +135**。反向代理和流量接入，适合平台、SRE；本期是持续上榜信号，不视作新版本。选型仍应验证长连接、流式超时和重试语义。
- [Ghost Downloader 3](https://github.com/XiaoYouChR/Ghost-Downloader-3)｜日榜 **20,517 / +654**。跨平台下载器，适合需要管理多任务下载的人；重点是恢复下载后内容一致、失败任务不会误记为完成，非 AI 研发工具。
- [AFFiNE](https://github.com/toeverything/AFFiNE)｜日榜 **79,913 / +498**。文档、白板与知识工作空间，适合团队知识管理；本期是上榜信号，不是迁移可行性证明。试点前看导出和恢复。

## AI 项目

- [OpenSRE](https://github.com/Tracer-Cloud/opensre)｜日榜 **16,424 / +272**。通过 CLI 读取失败的 CI 运行，提供诊断和待审修复，自托管、可选模型，目前为 **Public Alpha**。适合研发效能和 QA；先用脱敏历史失败做只读评估，不直接开放推送权限。
- [Plannotator](https://github.com/backnotprop/plannotator)｜周榜镜像第 1，约 **15.5k / +1,596**。评审 Agent 计划、给代码写反馈；适合需要跨 PR 追踪验收条款的团队。已有 [v0.29.7 发布](https://github.com/backnotprop/plannotator/releases/tag/v0.29.7)，不是新项目。重点验证计划改版后反馈是否仍绑到正确版本。
- [Stitch Skills](https://github.com/google-labs-code/stitch-skills)｜日榜 **13,917 / +293**；较早的周榜镜像第 2，约 **13.7k / +2,616**。适合前端、设计团队通过 Stitch MCP 生成或迭代界面；这是多 Skill 仓库，不是一个单 Skill。设计稿能生成不等于布局、交互、无障碍均通过。
- [open-code-review](https://github.com/alibaba/open-code-review)｜周榜镜像第 5，约 **57k / +2,335**。确定性检查加模型审查，适合代码质量团队。先用同一批脱敏历史 PR 比较有效告警率和漏报，不把发布方描述当成本团队实测。

**观察：** 一是 Agent 的输出越来越多地进入可评审的计划、评论和诊断记录；二是 CI 自动化越靠近提交，越要把建议、批准和实际执行区分开。我会先看 **Plannotator** 能否把跨 PR 验收条款留在版本化评审里，再用 **OpenSRE** 做不写仓库的历史失败对照。项目均未安装或运行。
