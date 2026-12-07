# GitHub 整体与 AI 趋势｜2026-12-07

**今天优先看 Basalt 和 ICM Architect。** Basalt 把连续批处理扩到了更多本地模型，但不是所有模型都支持；ICM Architect 则把 Agent 的交接状态放进普通文件夹，值得拿一个小流程验证能否接着做。

**观察口径：** 北京时间 12 月 7 日约 09:04，读取 [GitHub 全站日榜](https://github.com/trending)、[Python 日榜](https://github.com/trending/python)和 [TypeScript 日榜](https://github.com/trending/typescript)。官方周榜未能直接读取，近周背景参考 [GitStock 12 月 6 日 UTC 周榜存档](https://gitstock.org/trending/weekly/2026-12-06)，未把存档当成本期实时排行。下文用“总 Stars / 日榜 stars today”分别列两种数字；日榜显示值不等于自行测得的滚动 24 小时净增，语言榜与全站榜采样也不必完全同步。

## 整体开源项目趋势

1. **[wacrm](https://github.com/ArnasDon/wacrm)｜可自托管的 WhatsApp CRM 模板。** 全站日榜 **3,571 / +357**。把共享收件箱、联系人和销售流程放在一个后台，适合需要自定义客服或销售界面的团队。它是模板，不等于已有 WhatsApp 接入权限；选型还需确认渠道资质、客户数据导出和保留规则。
2. **[InvenTree](https://github.com/inventree/InvenTree)｜零件、库存与物料清单管理。** Python 日榜 **8,046 / +28**。适合小型制造、实验室和硬件团队，把部件、库存位置和装配关系连起来。关注成熟业务工具的重新上榜，比数字本身更有用的是判断能否覆盖批次追溯、库存调拨和原有数据迁移。不把上榜当作新版本发布。
3. **[shadcn-admin](https://github.com/satnaing/shadcn-admin)｜管理后台样板。** TypeScript 日榜 **17,154 / +21**。为前端团队提供 React 后台常见布局、导航、表格与表单入口，适合内部控制台起步；样板里的菜单和可见性不是后端权限控制。来源是日榜和仓库，不宣称今天发版。

## AI 项目趋势

4. **[Strata](https://github.com/Niko1221/Strata)｜跨平台桌面推理。** 全站日榜 **53,790 / +1,170**。12 月 5 日的 [v0.2.28](https://github.com/Niko1221/Strata/releases/tag/v0.2.28)单独更新了 Apple Silicon 的 Qwen4 引擎包，Windows 和 Linux 等继续沿用先前引擎包。适合做个人本地推理和桌面工具集成；要按硬件、模型和引擎版本分别记录可用性，不把应用版本号当成所有平台都换了引擎。
5. **[Basalt](https://github.com/jesdga95/basalt)｜偏 NVIDIA Blackwell 的本地推理引擎。** 全站日榜 **3,395 / +304**。[v0.7.0](https://github.com/jesdga95/basalt/releases/tag/v0.7.0) changelog 标 12 月 5 日、GitHub 12 月 6 日发布：加入 Qwen4-35B-A3B，把连续批处理扩到 Inkling 2 Mini、DeepSeek V4.1 Flash 等，ERNIE 5.5 Flash、GLM-5.3 Flash 仍一次一个请求。适合在单机上做明确型号和并发档位的对照，不宜泛化为所有后端都变快。
6. **[ICM Architect](https://github.com/RinDig/icm-architect)｜用目录和 Markdown 组织 Agent 工作。** 全站日榜 **7,272 / +2,723**。编号目录表示工序，小索引引导读取，检查点记录状态，支持从描述生成新目录或先为旧目录给出迁移方案。适合流程文档、知识库和多人交接。最有价值的是 README 的验收思路：让没有前序对话的新 Agent 仅凭文件定位当前进度；目录结构本身不提供权限或并发保障。
7. **[Editkin](https://github.com/Hao0321/Editkin)｜带可编辑时间线和结构化 AI 命令的视频编辑器。** TypeScript 日榜 **1,235 / +269**。适合想观察“AI 给出剪辑动作、人还能回到时间线改”的视频工具团队。仓库公告明确：公开源码停在 **0.15.0-preview.20261029**，保留 GPL 社区延续；这次上榜不是当前商业版本开源或又发了新版。

**两个值得跟进的趋势：** 本地推理越来越要按具体“模型 × 硬件 × 引擎版本”验收，而不是只看软件支持列表；Agent 工具也越来越重视让人看见并接手状态，从 Markdown 目录到可编辑的视频时间线都是例子。若只挑两个，我会先读 Basalt 的模型并发支持表和 ICM 的无历史接手检查。热度不是成熟度或安全证明，本期未安装或运行项目。
