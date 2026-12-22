# GitHub 项目趋势｜2026-12-22

今天我会优先看 **Litestream 的恢复验收**，以及 **Open Ontologies 的变更证据**。两者都能用一个小样本验证实际效果，不必先搭整套平台。

榜单观察：北京时间 12 月 22 日 09:00 前后。[GitHub 整体日榜](https://github.com/trending)、[Go 日榜](https://github.com/trending/go)、[Rust 日榜](https://github.com/trending/rust)的“日增”取各自页面的 Today 数字，不是我对两次总星数做差；不同页面抓取时间不完全一致。官方周榜未能读取，周增单独引用[第三方周榜快照](https://github.com/YunhaoDou/github-weekly-trending#top-100-overall)（更新于北京时间 12 月 21 日 12:42），不与官方日榜混排。

## 整体开源项目趋势

1. **[Litestream](https://github.com/benbjohnson/litestream)**｜Go 日榜 **+5**。把 SQLite 的变化持续复制到外部存储，适合用 SQLite 的自托管服务和小型控制面。[12 月 15 日 v0.5.21](https://github.com/benbjohnson/litestream/releases/tag/v0.5.21)调整了 S3 区域选择行为。值不值得用，先看断写后能恢复到哪一笔事务，而不是备份进程是否显示正常。
2. **[Arcane](https://github.com/getarcaneapp/arcane)**｜Go 日榜 **+31**。用 Web 界面管 Docker 与 Compose，适合需要简化多环境容器操作的小团队。BSD-3-Clause；评估时把查看与修改分开，尤其不要把 Docker 管理权限等同于普通应用权限。
3. **[Open Ontologies](https://github.com/fabio-rovai/open-ontologies)**｜Rust 日榜 **+81**。为本体变更提供计划、影响范围报告和回滚，适合知识图谱和数据治理团队。可迁移的是“修改前给影响、修改后给证据”，不是把它直接当代码依赖分析器。

## AI 项目趋势

4. **[Google GNM](https://github.com/google/GNM)**｜整体日榜 **+1,839**。参数化人体建模生态从 GNM Head 起步，面向 3D 视觉、数字人和感知研究。仓库标为 Apache-2.0；不能把首发头部组件当成已交付的全身能力。
5. **[DeepSeek 3FS](https://github.com/deepseek-ai/3FS)**｜整体日榜 **+396**。以 SSD 和 RDMA 提供共享存储，面向训练和推理基础设施团队。仓库描述的集群带宽不能直接推导你们的推理收益：应把存储读取、缓存恢复和请求 TTFT 分开测。
6. **[Apache Maka](https://github.com/apache/maka)**｜Rust 日榜 **+8**。孵化中的 Agent 工作区，主打记录执行过程，适合需要排查多 Agent 长链路的团队。先区分“记录齐全”和“验收结果可信”；保存了动作，不代表它们达成了业务目标。
7. **[Strata](https://github.com/Niko1221/Strata)**｜第三方周增 **+4,537**。尝试在消费级硬件跑更大的本地模型，适合推理开发者做设备可行性摸底。“能加载”不是“可服务”；指定同一权重、量化和上下文，分开记加载峰值、首 token 和持续吞吐。

**两个值得追的方向**：轻量服务的运维工具开始把重点放在“能恢复、能回滚”；AI 基础设施则同时走向大集群共享存储和小机器本地推理，两端都不能用单个峰值数字代替真实工作负载。

**我会怎么试**：Litestream 用一份写入序号已知的测试库，恢复到新文件后核对记录和最后一笔已确认事务；Open Ontologies 用一条有下游引用的关系，人工写出预期影响清单，再核对计划、应用与回滚后的状态。以上只查了公开榜单与项目资料，未安装或运行。
