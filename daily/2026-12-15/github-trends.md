# GitHub 整体与 AI 趋势｜2026-12-15

**今天最值得借鉴的两个变化：Paperclip 去掉任务列表的 100 条上限，AutoRAG 修正跨页表格的引用。前者要验「该看见的任务都能看见」，后者要验「答案对，出处也对」。**

北京时间 12 月 15 日约 09:03 读取 [GitHub 全站](https://github.com/trending)、[Go](https://github.com/trending/go)、[Rust](https://github.com/trending/rust) 和 [TypeScript 日榜](https://github.com/trending/typescript)。日榜数字是页面「总 Stars / stars today」，不是自算 24 小时净增。官方周榜未能直接读取，周口径采用 [GitStock 12 月 14 日冻结周榜](https://gitstock.org/trending/weekly/2026-12-14)，不冒充今日实时数据。以下功能来自项目发布说明或合并记录，未安装或运行。

## 整体开源项目

1. **[yq](https://github.com/mikefarah/yq)**｜Go 日榜 **16,461 总 Stars，页面 +14**。命令行读写 YAML 等配置，[v4.55.1](https://github.com/mikefarah/yq/releases/tag/v4.55.1)加入 jq 风格的 `startswith`、`endswith`，也调整 Go 1.27 扫描器兼容性。适合 CI、发布和配置治理；升级时用真实多文档配置比对选中项，别把命令退出码 0 当作选中了预期目标。
2. **[scrcpy](https://github.com/Genymobile/scrcpy)**｜全站日榜 **157,779 总 Stars，页面 +174**。Android 镜像和控制工具，[v5.1](https://github.com/Genymobile/scrcpy/releases/tag/v5.1)修复按会话回退硬解码、Android 17+ 新显示器启应用和部分录屏问题，窗口尺寸改按物理像素表达。适合移动 QA；固定设备密度，双查屏幕坐标映射和失效后重连，能连接不等于能正确录制、回放。
3. **[Cube](https://github.com/cube-js/cube)**｜Rust 日榜 **21,403 总 Stars，页面 +17**。面向 BI 和数据产品的语义层。[v1.8.42](https://github.com/cube-js/cube/releases/tag/v1.8.42)调整预聚合构建中状态：只有表可能不完整时才标运行中，同时报告分区水位；LTS 补丁不再移动 `latest` 等镜像标签。适合数据平台；验收用指定镜像摘要，并把界面状态与实际分区完整性分开核对。发布说明也标注停止提供 Intel macOS 的原生构建。

## AI 相关项目

4. **[Paperclip](https://github.com/paperclipai/paperclip)**｜TypeScript 日榜 **121,910 总 Stars，页面 +352**。多 Agent 任务与运行管理。[v2026.1214.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1214.0)让任务列表分页取数，解除部分列表原来的 100 条截断；运行还在准备时也可发出停止。适合 Agent 工作台团队；准备 101 条以上的固定数据核对任务 ID 完整、失败页重试不重复，再验「停止已接受」后是否还启动运行。发布方报告大看板变快，未独立量化。
5. **[AutoRAG 2](https://github.com/Marker-Inc-Korea/AutoRAG)**｜TypeScript 日榜 **7,003 总 Stars，页面 +177**。这是本地文档 Agent/RAG；原 Python AutoML 管线在 `legacy/`，不是同一产品线。[v2.17.5](https://github.com/Marker-Inc-Korea/AutoRAG/releases/tag/v2.17.5)修复跨页表格的出处定位。[合并记录](https://github.com/Marker-Inc-Korea/AutoRAG/pull/2408)中，贡献者举了 PDF 引用误落 8–10 页、修复后对准第 14 页的例子；部分跨页 HWP 留未知而不猜。适合知识库 QA：同一真值分别验回答、表格行、页码，重复行证据不足不能强给页码。
6. **[OpenUI](https://github.com/thesysdev/openui)**｜冻结周榜 **23,687 总 Stars，周 +4,643**。用于渲染模型生成功能组件的开源方案。[React UI 0.20.5](https://github.com/thesysdev/openui/releases/tag/@openuidev/react-ui@0.20.5)让范围滑块的两个端点都接受数值与上下界验证。适合生成式表单团队；回归不要只在屏幕上看控件，要用「左端合法、右端超界」检查宿主是否真拦下。
7. **[Basalt](https://github.com/jesdga95/basalt)**｜冻结周榜 **7,102 总 Stars，周 +3,397**。面向 NVIDIA Blackwell 的本地推理引擎。[0.7.3](https://github.com/jesdga95/basalt/releases/tag/v0.7.3)尝试锁住暂停会话放在主机内存中的 K/V 页，恢复或驱逐时释放；系统拒绝锁定的范围仍可换页。适合做终端推理选型；比较同一模型和会话在内存压力下的恢复尾延迟、锁定量和输出正确性，不只看空载吞吐。

**两条主线：** 工具越来越多地补齐「状态背后的证据」：分页证明覆盖，页码证明出处，分区水位证明数据走到哪。AI 应用也在把检查下沉给实际执行组件，而不是信界面绿灯。先读 **AutoRAG 的引用修复**，再用 **Paperclip 的分页与停止**做低成本边界回归。热度不等于成熟度或安全性。
