# GitHub 整体与 AI 趋势｜2026-12-05

**今天优先看 OpenUI 和 Chrome DevTools MCP。** 一个让生成的组件随模型流逐步渲染，一个让浏览器工具错误能在 CLI 退出码里体现，都能转成自动化测试。

口径：北京时间 12 月 5 日约 09:08 读取 [GitHub Trending 日榜](https://github.com/trending)。「日榜 +」是页面的 Stars today，不是自算 24 小时净增。官方周榜无法直接读取，补用 [GitStock 12 月 4 日周榜快照](https://gitstock.org/trending/weekly/2026-12-04) 和 [Trend 12 月 4 日截面](https://trend.ondo.sh/github/2026-12-04/en.html)作近周背景；不拿不同抓取时间的总星相减，不把首次出现在某快照当作新项目。

## 整体开源项目

1. **[Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)**｜日榜 3,074 总星、+135。给 Android／Linux 提供轻量 Linux 容器运行环境，适合移动 Linux 实验和平台开发。Android 上要核对 root 与内核能力，用备用测试设备先验启动、生命周期与清理；不把容器运行成功当成安全隔离保证。
2. **[Infisical](https://github.com/Infisical/infisical)**｜日榜 31,350 总星、+66。面向平台团队集中管理密钥、证书和访问权限。[v0.167.23](https://github.com/Infisical/infisical/releases/tag/v0.167.23)加入 Buildkite 密钥同步与 MCP 审计日志工具。接入前用无敏感值的测试项目验证同步范围、凭据轮换、日志可见性；安装了审计工具不等于所有项目都该可查。
3. **[Ciência da Computação](https://github.com/Universidade-Livre/ciencia-da-computacao)**｜日榜 21,310 总星、+59。葡萄牙语计算机科学自学路线，把离散数学、编程、系统与后续方向组织成分阶段学习，适合有语言基础、想补 CS 基础的人。用作选课与实践地图，不是正式学历，也应核对外链仍可访问。

## AI 项目

4. **[OpenUI](https://github.com/thesysdev/openui)**｜日榜 17,183 总星、+231。用自定义组件库限定模型可表达的 UI，让 React、Vue、Svelte 或 Angular 在流式输出期间逐步显示组件。适合 Agent 前端和 UI QA；项目的 token 节省来自其选定场景，不能直接外推。更值得测的是事件分片、未知组件及半截输出后的可恢复性。
5. **[OpenWorker](https://github.com/andrewyng/openworker)**｜日榜 20,409 总星、+297。桌面应用加 Rust Agent 运行时，并提供 Rust／TypeScript SDK，适合比较桌面壳与 Agent 执行层分离的设计。项目的 [Releases](https://github.com/andrewyng/openworker/releases) 也有仅更新 Skill 的版本，核查时要分开看桌面安装包、运行时和 Skill，别拿一个 tag 代表三者。
6. **[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)**｜日榜 60,597 总星、+158；12 月 4 日 GitStock 周榜 +933。[1.15.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.15.0)新增 Codex 插件清单和空闲关闭或断开，并让 CLI 在 MCP 工具返回 `isError` 时退出非零。适合前端和 GUI QA；隔离的测试浏览器优先，不用登录日常账户的会话跑自动化。

**两条趋势：** 生成 UI 正从「只产文本或整块 JSON」走向可以逐步渲染的组件协议；浏览器和桌面 Agent 的工程重心也在向会话生命周期、工具错误与交付物验收移动。

**建议先试：** OpenUI 用同一份组件输出做整段与分片对照，最终界面应一致；Chrome DevTools MCP 用一个成功和一个失败的只读调用，确认失败确实传到脚本退出码。这些是建议，未安装或运行。Stars 不代表成熟度或安全性。
