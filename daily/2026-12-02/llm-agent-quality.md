# 大模型与 Agent 质量简报｜2026-12-02

观察窗口：北京时间 12 月 1 日 09:00 至 12 月 2 日 09:00。精选四条，未找到同等证据的新训练质量条目，不凑数。测试数字均来自上游作者，未独立复测。

## 1. SGLang｜同配置跑得稳，不等于跨 TP 输出等价

**12 月 1 日，开放 Issue，尚无全模型修复验证。** 作者用 8 张 H20、同一 DeepSeek-V4.1-Flash 权重，固定 EP4／PP1，仅对比 TP4 和 TP8。实际运行的是主干 `5d521f0d` 加三项未合入、已移植的补丁，不能用容器里的包版本代替。四条固定 4,096 token 输入，每个拓扑各做三次贪心生成和固定续写打分，共 48 请求；配置内重复一致，跨 TP 首 token 一致 4/4，但 32 token 完全一致 0/4。对同一前缀和同一续写打分，logprob 平均绝对差 **0.09235 nat**，最大 **0.66684 nat**。后续 WoB／MoE 只报告第 0 层的独立回放，部分对照用参考实现，不是组合后的整模型结果。

**可迁移门禁：** 先固定权重、真实源码、输入和 cache 条件，分别检查同拓扑重复性、跨拓扑固定续写分数、真实任务输出；不要把逐位一致当默认目标，也不要用首 token 一致替代整段校验。[Issue、最小输入及脚本入口](https://github.com/sgl-project/sglang/issues/54414)

## 2. SGLang 多模态｜LoRA 加载成功，不代表挂载后的生成路径可用

**12 月 1 日，公开缺陷；有作者的局部改动验证，未视为发布修复。** 作者在 CUDA 13 nightly `f28309ee`、单张 GB300、TP1，使用指定 revision 的 Pika H3 Flex 和 MiniMax-H3。服务启动、LoRA 显示已加载，但生成请求在投影层类型检查处报错；作者报告无 LoRA 的基座不受影响。把类型检查提前后，作者报告单卡可服务 t2va、fl2va、ref2va，耗时 5–15 秒；耗时不是性能基准，未见该 Issue 中的正式 LoRA CI 回归。

**可迁移门禁：** 同一镜像先对比基座和 LoRA，再跑最小生成请求，断言请求进入正确 Adapter、以成功终态结束且产物可读，不把启动健康或覆盖层日志当放量条件。[Issue、环境、请求入口及验证](https://github.com/sgl-project/sglang/issues/54338)

## 3. Dify UI｜浅色和深色分别跑，对比度豁免不能藏在全绿里

**12 月 1 日，已合入 main。** 组件库给两个主题的 Storybook Vitest 全局开启 axe-core 对比度规则。作者先跑基线，两主题各 290 个 stories，浅色 8 个失败、深色 14 个失败。修正 3 处示例样式，并对 14 个 story 留下局部、有理由的豁免后，作者报告两套分别 290/290 通过。不能把这个数字解读成 290 个 stories 都在两种主题下通过了对比度检查，也不能当作整个产品的无障碍合规证据。

**可迁移门禁：** CI 把「通过」「失败」「规则豁免」分开计数。主题与焦点、悬停、禁用状态分别保留样例；豁免要注明为什么、由谁跟进，不能全局关掉规则。[Dify PR、基线与验证命令](https://github.com/langgenius/dify/pull/47556)

## 4. AWS DevOps Agent｜代码风险绿灯不能替代检查报告或部署探针

**AWS 文档列出 12 月 2 日退役。** 旧 Release Testing 针对已部署应用做检查，AWS 将从 Web 端移除此能力并弃用对应 GitHub Action；历史报告保留。替代的自动验证在 AWS 托管环境拉代码和构建，不是对目标部署实例的探测。另一个检查 `aws-devops-agent/code-change-risk-analysis` 只有 BLOCK 时失败；文档明确，审查失败、超时或取消仍可能返回通过，并留言要求人工复核。

**可迁移门禁：** 用无副作用样例模拟「当前 PR 的检查是绿的，但报告缺失／属于上一个提交」，门禁应停在待确认；发布后另用绑定目标环境和部署 revision 的探针验证。该项是官方文档核验，不是实际工作流测试。[下线说明](https://docs.aws.amazon.com/devopsagent/latest/userguide/working-with-devops-agent-release-testing.html) · [检查状态语义](https://docs.aws.amazon.com/devopsagent/latest/userguide/code-change-risk-analysis-reviewing-code-changes.html)

**优先做两项：** 推理侧，把固定续写打分与自由生成分开，先定位 TP 切换是数值漂移还是任务级退化。发布侧，要求「当前提交的有效报告」与「目标部署的成功探针」分别出证据，任一缺失都不宣称验收完成。
