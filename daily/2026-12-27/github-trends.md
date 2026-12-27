# GitHub 整体与 AI 趋势｜2026-12-27

北京时间约 09:03 核对 [GitHub Trending 总榜](https://github.com/trending)，「日增」指页面的 `stars today`，不是自建 24 小时净增。官方周榜直页未能读取，周背景另用 [YunhaoDou 周快照](https://github.com/YunhaoDou/github-weekly-trending)（12 月 26 日 05:06 UTC 更新）；两个窗口不混排。

## 整体开源

- **[OR-Tools](https://github.com/google/or-tools)｜总榜日增 207。** 运筹优化工具，含 CP-SAT，适合排班、资源调度和容量规划；可用小规模可手算的场景先核对硬约束，再比求解目标，别只看是否返回方案。
- **[Astryx](https://github.com/meta/astryx)｜总榜日增 183。** Meta 的可定制设计系统，面向前端和设计系统团队。借组件模板后，仍需单独验交互状态与键盘导航，不把统一外观当交互正确。
- **[Immich](https://github.com/immich-app/immich)｜周快照 +2,295。** 自托管照片和视频管理，适合家庭存储与自托管用户；项目明确建议另外做备份，先验证整库恢复，不把手机上传成功当可恢复。

## AI 项目

- **[Future AGI](https://github.com/future-agi/future-agi)｜总榜日增 906。** 可自托管的 Agent 跟踪、评测和模拟平台，Apache 2.0。适合 Agent QA；先查一个工具调用是否能从原始 trace 追到评测证据。
- **[MinerU](https://github.com/opendatalab/MinerU)｜总榜日增 71。** 把 PDF 和 Office 内容转成 Markdown/JSON，适合文档 RAG 与评测。可拿跨页表格及重复数字对照行列归属，不能只比 OCR 文本相似度。
- **[Basalt](https://github.com/jesdga95/basalt)｜周快照 +1,750。** 针对 NVIDIA Blackwell 的本地推理引擎，文档列出 OpenAI／Anthropic API；适合具备对应硬件的推理团队，接口名称相同并不代表异常、结束原因和用量语义等价。

**两个值得留意的方向：** AI 团队可以分别把语料入口（MinerU）和轨迹验收（Future AGI）做成可追溯检查；本地推理选项增多，但 API 兼容仍需逐项验。**优先看 Basalt 的接口文档**：拿同一个双工具调用和中断流，对照两套客户端实际收到的事件。未安装或实测；榜单热度不代表质量。