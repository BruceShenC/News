# 11 月 30 日｜GitHub 整体与 AI 趋势

口径：北京时间约 09:04 读取 [GitHub 全语言日榜](https://github.com/trending)。官方周榜无法直接读取，采用 [周榜镜像](https://githubtrending.today/weekly/) 11 月 29 日 14:58（北京时间）的快照。下列数字依次为该快照总 Stars／榜单增星；日榜和周榜截止不同，不是统一窗口的净增。

## 整体开源项目

- [NGINX](https://github.com/nginx/nginx)｜日榜 **33,862／+96**。反向代理与流量接入，适合平台和 SRE；再次上榜，不当成新版本。流式接口落地仍要用真实链路检查缓冲、超时和断连。
- [AFFiNE](https://github.com/toeverything/AFFiNE)｜日榜 **80,326／+461**。把文档和白板放在同一知识工作空间，适合做研发知识沉淀；持续上榜不代表迁移容易，先拿小空间试导出与恢复。
- [Univer](https://github.com/dream-num/univer)｜周榜镜像第 14，约 **32.1k／+1,163**。把表格编辑、公式计算和协作嵌入业务应用，适合做内部工作台。先用现有复杂表格对比导入导出、公式结果和协同冲突，不只看展示效果。

## AI 项目

- [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance-src)｜周榜镜像第 3，约 **11.7k／+1,866**。给编码 Agent 提供 Web 能力和最佳实践指南，适合前端团队；指南是编写建议，不替代目标浏览器和无障碍实测。
- [Nod](https://github.com/n8n-io/nod)｜周榜镜像第 4，约 **5k／+1,695**。n8n 团队的本地个人 Agent，可使用自己选择的模型，项目把操作批准写进工作流。适合想试浏览器事务自动化的人；先用隔离账号和模拟任务验证拒绝批准后没有写入。
- [app-store-compliance](https://github.com/mjmirza/app-store-compliance)｜日榜 **9,153／+717**。把常见 iOS／Android 商店拒审原因做成可扫描的发布前清单，适合移动 QA 和发布团队。工具无告警不代表审核通过，账号、商店资料和无法扫描的隐私声明仍需人工对照。
- [OpenVINO](https://github.com/openvinotoolkit/openvino)｜日榜 **13,153／+100**。优化和部署本地 AI 推理，适合边缘推理和 CPU／集显部署；上榜不等于发版，用目标模型、精度和设备分开量准确度与延迟。

**两点观察：** 开发规范开始以 Agent 可读指南和提交前检查的形式进入研发流程；越靠近浏览器事务和正式提审，越要区分工具建议、人工批准和真实结果。我会优先看 **app-store-compliance** 能否在脱敏旧版本上找回已知拒审原因，再选一条 **Modern Web Guidance** 建议与真实浏览器结果做对照。未安装或运行项目。
