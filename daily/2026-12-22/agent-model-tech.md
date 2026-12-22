# Agent 与大模型技术热点｜2026-12-22

最实用的变化：**Antigravity 的云端 Agent 已不以 Pro 为前提；Claude 5.6 已正式推出，GPT‑Ada 则仍是邀请预览。** 本期优先过去 24 小时，另补一项近 7 日研究。

## 头部 AI 公司重大变化

1. **Anthropic｜12 月 21 日，Claude Opus 5.6 和 Sonnet 5.6 正式推出。** 两者均上 Claude Platform 和主流云合作平台；Claude 免费用户默认可用 Sonnet 5.6，付费端可用两款。API 每百万输入／输出 token：Opus **US$4／20**，Sonnet **US$2／10**，与前代持平。自助 Opus 的数据保留通常为 30 天，企业零保留另有资格条件。换模型别只看单 token 价格：按实际任务比较结果质量、延迟、用量和合法任务的误拦。[官方公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
2. **OpenAI｜12 月 21 日，Voyager 首个模型 GPT‑Ada 开始邀请预览。** 选定企业和研究机构可更早接触前沿模型，不能当作普通 ChatGPT 订阅或公开 API 已上线。官方同时公布两项有人工研究者参与的物理研究案例；个案不等于任意任务的独立解决率。[Voyager 公告](https://openai.com/index/voyager/) · [开放范围](https://deploymentsafety.openai.com/gpt-ada) · [物理研究案例](https://openai.com/index/gpt-ada-physics/)
3. **Google｜截至本期，Antigravity Remote Agents 官方文档确认个人 Free 也能用。** 执行环境在云端，电脑休眠不影响已启动的云任务；这和从手机控制本机任务的 Remote Control 不是一回事。**如果只是想试云端跑任务，现在不用先买 Pro**；实际模型、配额和地区另看账号，Free 能用不等于与付费同量。团队账号的管理员授权、GitHub 资源和插件边界也不同。[远程 Agent 文档](https://antigravity.google/docs/remote-agents/) · [方案与配额](https://antigravity.google/pricing)

## Agent 与多模态研究

4. **ReFactor｜12 月 18 日预印本：视频 Agent 先看成片，再决定修哪一步。** 它把故事目标、调用历史和已生成素材一起交给 Agent，按步骤选择工具、检查中间产物并修订，不是只把提示词交给视频模型生成一次。值得借鉴的是把中间产物作为下一步决策依据；作者数据和工作流中的结果，不等于接上任意视频工具都有收益。[论文](https://arxiv.org/abs/2612.30972)

**值得关注**：云端 Agent 的入门门槛正在降低，但“能开会话”之外仍要核对模型配额、仓库权限和产物能否带走。模型选型则要把**正式可调用、受限预览、研究演示**分开比较。
