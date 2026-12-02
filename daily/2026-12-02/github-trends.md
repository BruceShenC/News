# GitHub 整体与 AI 趋势｜2026-12-02

**今天值得先看 T3 Code 和 OpenVINO。** 前者把 Agent 工作流关联到具体 PR 并限制并发，后者适合用同一模型验证不同推理设备上的结果与延迟。

口径：北京时间 12 月 2 日约 09:02 读取 [GitHub Trending 日榜](https://github.com/trending)，「日榜 +」是 GitHub 显示的 Stars today，非自算 24 小时净增。[官方周榜](https://github.com/trending?since=weekly)未能直读，周背景取 [12 月 1 日 Trend 七日快照](https://trend.ondo.sh/github/2026-12-01/en.html)，仅覆盖该站跟踪项目，与日榜不是同一采样时刻，不直接相减；没有同口径周数的不补值。

## 整体开源项目

1. **[NGINX](https://github.com/nginx/nginx)**｜日榜 34,144 总星、+145。反向代理和流量入口，适合网关与平台工程团队。[1.31.10](https://github.com/nginx/nginx/releases/tag/release-1.31.10) 是 11 月 23 日公开的主线维护版；今天上榜不等于今天有新版本，升级前先核对发行分支和回归范围。
2. **[AFFiNE](https://github.com/toeverything/AFFiNE)**｜日榜 81,295 总星、+485。把文档、白板和数据表放在一起，适合想统一个人或小团队知识整理的人。试用时先验离线编辑、恢复连接后的同步，以及导出能否带走关键内容。
3. **[App Store Compliance](https://github.com/mjmirza/app-store-compliance)**｜日榜 10,188 总星、+571。整理双端商店常见拒审场景和送审前检查项，适合移动端 QA 和发布负责人。适合做遗漏提醒，不能替代苹果与谷歌当期规则，也不能保证过审。

## AI 项目

4. **[OpenVINO](https://github.com/openvinotoolkit/openvino)**｜日榜 13,469 总星、+164。Apache-2.0 推理优化与部署工具，支持 CPU、Intel GPU 和 NPU，适合边缘推理及跨设备验证。先核对模型、算子和设备支持，不把某一设备的性能外推。
5. **[MiniMind](https://github.com/jingyaogong/minimind)**｜日榜 74,279 总星、+699。把预训练、SFT、蒸馏和工具使用串成可读的训练链路，适合想理解模型如何学会工具调用的研发和 QA。标题里的训练时长不是对任意配置的承诺。
6. **[Superpowers](https://github.com/obra/superpowers)**｜日榜 330,565 总星、+1,022；12 月 1 日快照近七日 **+5,764**。将方案、计划、执行和完成前验证串进编码工作流，适合希望统一交付证据的团队；流程里的提示不等于不可绕过的 CI 门禁。
7. **[T3 Code](https://github.com/pingdotgg/t3code)**｜12 月 1 日快照近七日 **+8,969**。适合集中管理本地编码 Agent 的开发效能团队。[v0.1.13](https://github.com/pingdotgg/t3code/releases/tag/v0.1.13) 增加工作流与 Issue／PR 的关联，以及命名并发池排队。先核对运行权限和多个任务共享工作区时的行为。

**两条趋势：** 编码 Agent 工具开始把任务归属、并发与验证记录做成明确控制，而不是只增加 Agent 数量；另一方面，网关、知识管理和移动发布检查各有独立热度，综合榜不能只当 AI 榜读。

**小范围验证：** T3 Code 用两个无副作用任务占同一个并发池，检查第二个是否排队、两条记录是否分别归属正确 PR。OpenVINO 用同一轻量模型和固定输入，先比输出偏差，再分开记录冷启动和热态延迟。均为建议，未安装运行；Stars 不是成熟度或安全性证明。
