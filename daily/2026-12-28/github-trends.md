# GitHub 整体与 AI 趋势｜2026-12-28

北京时间约 08:56 核对 [GitHub Trending 总榜](https://github.com/trending)、[Go 日榜](https://github.com/trending/go)、[Rust 日榜](https://github.com/trending/rust)；日增是页面的 `stars today`，不是自建 24 小时净增。官方周榜直页未读到；周背景取 [YunhaoDou 周快照](https://github.com/YunhaoDou/github-weekly-trending)（12 月 27 日 04:55 UTC），不与日榜混排。

## 整体开源项目

- **[Dagu](https://github.com/dagucloud/dagu)｜Go 日榜 +25。** 自托管工作流编排，用 YAML 把已有脚本、容器和步骤串起来。适合把分散的定时验证统一起来的 DevOps、QA 团队；先核对中间步骤重试时，下游是否只跑一次。
- **[InfluxDB](https://github.com/influxdata/influxdb)｜Rust 日榜 +7。** 3 Core 用于时序和事件数据，支持本地磁盘或对象存储；适合监控、实验数据团队。比历史版本或替代方案时，固定事件到达顺序，单测迟到数据是否被统计窗口正确接纳。
- **[Rune](https://github.com/anomalyco/rune)｜第三方周快照 +2,262。** Rust 原生 GPU 渲染 UI 框架，适合探索跨平台桌面和移动界面。原型先选键盘焦点、输入法和缩放三项平台行为，不只验同一界面的截图。

## AI 项目

- **[Funes](https://github.com/huggingface/funes)｜Rust 日榜 +336。** 将 Claude Code、Codex 等历史会话汇成可搜索记忆；本地做 embedding 和重排。适合跨 Agent 交接；先用合成会话验来源、版本冲突和删除后的检索，别把真实会话推到外部仓库。
- **[Pi Web](https://github.com/agegr/pi-web)｜总榜日增 +196。** 给 pi 编码 Agent 提供本地浏览器界面，复用现有配置和会话文件。适合想换客户端但不换运行框架的开发者；试读同一会话从 CLI 到 Web 的恢复行为，不把浏览器界面当更强模型。
- **[3FS](https://github.com/deepseek-ai/3FS)｜第三方周快照 +2,021。** 面向训练和推理的 SSD/RDMA 共享文件系统，适合 AI 基础设施。要看检查点写入与模型加载混跑时的尾延迟，不能拿项目的集群总带宽外推小集群。
- **[NVIDIA Warp](https://github.com/NVIDIA/warp)｜总榜日增 +208。** Python 的 GPU 仿真与计算框架，适合机器人、仿真和 ML 工程；先用可手算的小场景做 CPU/GPU 结果对照。

**两个方向：** Agent 客户端和会话记忆开始可以分别替换；AI 基础设施的收益仍要在实际混合负载下看。**我会先看 Funes 与 Dagu**：一个可验证交接证据是否找得回来，一个可验证 QA 工具链的失败与恢复规则。未安装或实测，榜单不是成熟度证明。