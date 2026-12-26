# GitHub 整体与 AI 趋势｜2026-12-26

今天优先看 **HAMi 的 GPU 共享**和 **OpenUI 的流式组件**：前者要回答共享之后 SLA 是否还守得住，后者要验证输出未结束时客户端究竟展示了什么。

北京时间 12 月 26 日 09:00 后核对[整体日榜](https://github.com/trending)、[Go 日榜](https://github.com/trending/go)、[Rust 日榜](https://github.com/trending/rust)。日增取各页 Today 数字，不是总 Stars。官方周榜未能读取；[第三方周榜](https://github.com/YunhaoDou/github-weekly-trending#top-100-overall)更新于北京时间 12 月 25 日 13:08，周增单独标示，不与日增混排。

## 整体开源项目趋势

1. **[Wails](https://github.com/wailsapp/wails)**｜Go 日榜 **+22**。用 Go 后端和 Web 前端构建桌面应用，适合做团队内部工具。发行验收重点看不同系统 WebView 下的交互、安装与升级，不要只在浏览器测页面。
2. **[Hugo](https://github.com/gohugoio/hugo)**｜Go 日榜 **+20**。从内容与模板生成静态站，适合文档及日报归档。迁移时先对比旧 URL、分页和链接，再谈构建速度。
3. **[uutils coreutils](https://github.com/uutils/coreutils)**｜Rust 日榜 **+7**。用 Rust 重写常见命令，适合维护跨平台构建脚本的人。最实际的是逐条对照退出码、空输入、locale 和输出格式，不由命令同名推断兼容。
4. **[Argus](https://github.com/Ray-lea/Argus)**｜第三方周增 **+11,887**。Windows 任务管理器项目，适合关注桌面诊断体验的开发者。这是周榜记录，不代表已替代系统工具或今日仍处相同涨速。

## AI 项目趋势

5. **[HAMi](https://github.com/Project-HAMi/HAMi)**｜Go 日榜 **+63**。面向 Kubernetes 的异构 GPU 共享与资源调度，适合推理平台做单卡多负载评估。先在同卡混跑一组短请求和一组重负载，分开看隔离、抢占或失败情况，以及每类请求的 P99；平均利用率不足以证明可上线。
6. **[OpenUI](https://github.com/thesysdev/openui)**｜整体日榜 **+354**。模型输出结构化语言后可流式渲染受控组件，适合做生成式界面的前端和 QA。建议对照完整流、半截组件和流中断，验客户端有明确的未完成状态，不能把半个表单当可提交。
7. **[LoopForge](https://github.com/Tencent/LoopForge)**｜Go 日榜 **+44**。把重复 Agent 工作流放到可自托管的平台，适合研发和平台团队看执行轨迹。仓库注明 Local CLI 计划退役，**不等于自托管平台停更**；新试点先分清组件与迁移成本。
8. **[MLflow](https://github.com/mlflow/mlflow)**｜整体日榜 **+69**。跟踪模型实验、版本和评估，适合推理与 Agent 的可追溯回归。先验一次评估能否指回确切候选、数据版本和判定器，不要只看仪表盘有分数。

**两个观察**：通用构建与工具项目仍有活跃信号，与 AI 热榜不可直接类比；Agent 工具则在把“显示、执行和评估”各自拆成结构化接口，测试也要按各自状态机断言。以上只查了公开资料，未安装或运行。
