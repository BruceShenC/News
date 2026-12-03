# GitHub 整体与 AI 趋势｜2026-12-03

**今天优先看 Firecrawl Local 和 AutoClip。** 两者都出现了值得实测的新能力：前者把整站抓取带到本地，后者开始导出可接着编辑的剪辑工程，不只给最终视频。

口径：北京时间 12 月 3 日约 09:03 观察 [GitHub Trending 日榜](https://github.com/trending)。下文「日榜 +」是 GitHub 的 Stars today，不是自算的过去 24 小时净增。官方周榜及更新的独立日快照未能核实；周背景沿用明确标日的 [12 月 1 日 Trend 快照](https://trend.ondo.sh/github/2026-12-01/en.html)，仅覆盖该站跟踪项目，不能与当前总星直接相减。上榜不等于当天有发布。

## 整体开源项目

1. **[Ghost Downloader 3](https://github.com/XiaoYouChR/Ghost-Downloader-3)**｜日榜 23,499 总星、+771；12 月 1 日快照近七日 +5,432。面向多平台下载管理。[v4.6.3](https://github.com/XiaoYouChR/Ghost-Downloader-3/releases/tag/v4.6.3) 改进退出、断开重连与离线排队，修复 macOS 全屏标题栏和部分 Linux 启动问题。适合桌面用户；浏览器接管功能并非必开，先验默认行为。
2. **[AFFiNE](https://github.com/toeverything/AFFiNE)**｜日榜 81,737 总星、+466，整体项目中继续上榜；未核实新周增。文档、白板、表格共存，面向小团队知识整理。项目的[桌面和自托管发布包](https://github.com/toeverything/AFFiNE/releases/tag/v0.27.4)是不同交付路径；若考虑迁移，先用一个包含白板和附件的样例检查导出、备份及恢复，不只看编辑体验。

## AI 项目

3. **[Firecrawl](https://github.com/firecrawl/firecrawl)**｜日榜 215,382 总星、+842；12 月 1 日快照近七日 +5,629。面向知识库和 Agent 的网页取数。[12 月 2 日官方更新](https://www.firecrawl.dev/changelog)宣布 Firecrawl Local 支持整站 crawl，使用 Rust。公告性能是厂商测量，不代表动态页面覆盖、输出一致性或实际成本；本地更新也不等于主仓库的同名发行标签。
4. **[Stitch Skills](https://github.com/google-labs-code/stitch-skills)**｜日榜 15,690 总星、+399。为设计和前端 Agent 提供面向 Google Stitch 的工作流，兼容 Antigravity、Claude Code、Codex、Cursor 等宿主，仍需 Stitch MCP 与授权。便携的是 Skill 定义，不代表后端能力离线，也不代表同一项目在每个宿主的权限一样。
5. **[AutoClip](https://github.com/zhouxiaoka/autoclip)**｜日榜 20,957 总星、+793。[12 月 1 日 1.6.6 变更日志](https://github.com/zhouxiaoka/autoclip/blob/main/CHANGELOG.md)列出 Premiere／DaVinci、Final Cut Pro 和剪映等剪辑工程导出，并修复项目页只取首批切片。适合需要人工补剪的创作者；不能只验“成功导出”，要验剪辑软件能重开、素材能回链、时码和字幕正确。
6. **[Orca](https://github.com/stablyai/orca)**｜12 月 1 日快照近七日 +13,350，非本期日榜数。用于组织多编码 Agent 与并行工作区，适合开发效能团队。[12 月 2 日 v1.4.287](https://github.com/stablyai/orca/releases/tag/v1.4.287)恢复了默认关闭、须主动开启的 Antigravity 用量显示，并改进会话重开。显示用量不等于能判定套餐权益或最终账单。

**两点趋势：** 本地执行和可编辑产物值得分开评价，分别决定数据要不要出机器、结果能不能离开工具继续使用；技能兼容与账号／权限兼容也是两回事，换宿主时要复核后者。

**建议先试两件小事：** Firecrawl Local 只用可授权的测试站点，比抓到的有效页面、去重和正文完整性，再比耗时。AutoClip 用自有短片做两处切点和一段字幕，导入剪辑器检查素材路径和时码。均为建议，未安装运行；Stars 不证明成熟度或安全性。
