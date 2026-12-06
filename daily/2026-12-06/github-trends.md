# GitHub 整体与 AI 趋势｜2026-12-06

**今天先看 app-store-compliance 和 oMLX。** 前者的更新提醒移动端 QA：扫描没跑完，不能当成通过；后者让 Apple Silicon 上的本地推理多了一条实验路径，但模型能启动，不代表两种后端行为一致。

**观察口径（北京时间 09:00 前后）**：[GitHub Trending 日榜](https://github.com/trending)直接可读；官方周榜未能直接读取，用 [GitStock 12 月 6 日 UTC 周榜快照](https://gitstock.org/trending/weekly/2026-12-06)补充；另参考 [Ageshio 12 月 5 日语言榜快照](https://ageshio.dev/archive/2026-12-05/)。下文分别标注总 Stars、日榜 `stars today`、周榜 `stars this week`；榜面数字来自不同采样，不是我重算的滚动 24 小时或 7 天净增，也不能单凭一次上榜判定持续增长。

## 整体开源项目趋势

1. **[app-store-compliance](https://github.com/mjmirza/app-store-compliance)｜移动应用上架前检查。** 周榜第 13，总 Stars 11,228，周榜增量 +3,008。[v2.5.7](https://github.com/mjmirza/app-store-compliance/releases/tag/v2.5.7)修复了临时目录受限时扫描落到 `NOT CHECKED` 的问题，也减少了把普通日志命名误判成登录逻辑的情况。适合移动端 QA 和发布工程师收集审查线索；项目规则不是应用商店的最终裁定。
2. **[fframes](https://github.com/dmtrKovalenko/fframes)｜用 Rust 编排和渲染视频。** 12 月 5 日 Rust 日榜快照第 5。[v1.4.2](https://github.com/dmtrKovalenko/fframes/releases/tag/v1.4.2)让视频导出、单帧渲染和预览时间轴使用同一指定帧率，并支持整段单次编码以统一码率控制。适合需要批量生成字幕短片或固定模板视频的团队；先验证帧数、字幕时间点和目标平台导出，不把项目名主张当性能结论。
3. **[zot](https://github.com/project-zot/zot)｜自建 OCI 镜像与制品仓库。** 12 月 5 日 Go 日榜快照第 5。[v2.1.23](https://github.com/project-zot/zot/releases/tag/v2.1.23)支持按用户划分仓库命名空间，并修复了磁盘写满后残留上传及同步远端目录分页的问题。适合平台工程和私有云团队；比较现有仓库时优先验分页同步、隔离和失败后的空间回收。
4. **[Bitcoin Core](https://github.com/bitcoin/bitcoin)｜比特币全节点实现。** 官方日榜显示总 Stars 91,307、日榜增量 +307。[v33.0 计划](https://github.com/bitcoin/bitcoin/issues/36695)是开发进度观察入口，排期不代表已发布。面向节点维护者和协议开发者；仓库热度与币价无关。

## AI 项目趋势

5. **[oMLX](https://github.com/jundot/omlx)｜Apple Silicon 本地推理服务。** 官方日榜总 Stars 24,481、日榜增量 +81。[v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5)加入实验性 Transformers 后端，可运行尚无 MLX 移植的部分模型；发行说明指向 macOS 15 或 26/27 构建，且该后端通常加载官方格式而非 MLX 量化版。适合在 Mac 上做功能验证；比较后端时先固定模型格式与配置，不用本地测量替代生产 GPU 容量数据。
6. **[Unsloth](https://github.com/unslothai/unsloth)｜本地运行和微调模型的工具链。** 官方日榜总 Stars 81,209、日榜增量 +181。[v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta)支持在 GGUF 上训练 LoRA 并导出适配器；发布说明明确应用内 GGUF 训练目前不支持 Mac。适合低显存微调实验；分别验证适配器能重新加载、同一模型配置下能否改善目标任务。
7. **[Anthropic Formal Math](https://github.com/anthropics/formal-math)｜论文和 Lean 形式化证明。** 周榜第 1，总 Stars 2,024，周榜增量 +864；[12 月 2 日合入的 PR #72](https://github.com/anthropics/formal-math/pull/72)加入一个不变子空间问题反例的论文和 Lean 证明。适合形式化方法和模型评测人员。最值得借鉴的是把主张对应到可检查的证明；仍要审查形式陈述与论文主张是否一致。
8. **[Figma MCP Server Guide](https://github.com/figma/mcp-server-guide)｜Figma 官方 MCP 接入指南与示例。** 官方日榜总 Stars 2,392、日榜增量 +14。官方指南区分读取设计、生成代码以及远程服务写入画布；写入仍处于 Beta。[Figma 开发者文档](https://developers.figma.com/docs/figma-mcp-server/)适合设计系统和前端平台团队先核对读写权限；不要把指南仓库当作可直接自托管的 Figma 服务。

## 两个趋势与试用建议

- **本地模型工具开始分化。** oMLX 把服务和后端切换放在一起，Unsloth 把量化权重和适配器训练放在一起。选型别只对照模型支持列表，应先区分要验证的是推理契约，还是训练后的产物能否复用。
- **验收要看可验证的结果，而不是面板状态。** app-store-compliance 要区分通过、未扫描和失败；Formal Math 要区分有证明文件、证明通过检查以及形式化命题确实对应原主张。

**优先试两条小用例：** 用 app-store-compliance 思路建立“检查未运行 ≠ 通过”的发布门禁；如有合适的 Apple Silicon 测试机，再用 oMLX 选一个兼容的小模型，核对流式结束状态和一次工具调用的回传。不必先下载大模型。本期只核查公开资料，未安装或运行项目。
