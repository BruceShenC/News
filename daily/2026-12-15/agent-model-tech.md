# Agent 与大模型技术热点｜2026-12-15

截至北京时间 12 月 15 日 09:00。今天最值得关注的是，电脑操作 Agent 开始从逐步截图走向实时协作；另一条线是给会写入外部系统的 Agent 做版本、权限和提交控制。

## 头部 AI 公司重大变化

1. **OpenAI：Skydive 让 ChatGPT 实时看屏、听语音并操作 Mac。** 12 月 14 日公布，面向欧洲经济区、英国、瑞士之外的 Pro 用户及全球 Business Premium 用户在 macOS 桌面端逐步开放；Windows 尚未上线。官方称，同模型下默认档的视觉到点击响应快 17 倍，OSWorld 2.1 约 11 分钟→2 分钟且准确率相近；前者不是整项任务提速，后者也不代表所有桌面软件。测试优先验证人接管后的停止生效、慢页面及部分完成，而不只看点击频率。同日，**Chat 与 Work 开始合并到同一会话**，Plus/Pro/Business 逐步推出，Enterprise 后续，Codex 仍为独立入口；这与 Skydive 的适用套餐不是一回事。 [Skydive 公告](https://openai.com/index/meet-skydive/) · [Chat/Work 说明](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt)
2. **Google：个人版 Gemini Agent 与移动端 Gemini Live 分两条线推出。** 12 月 14 日发布。新 Agent 标签在美国、加拿大、澳大利亚、韩国向符合条件的用户免费推送，把邮箱、日历与后台事项放进一个持续会话；Gemini 4 Live 的任务交接能力另在可用市场的 Android/iOS 全球推送，支持 70 多种语言，结束通话后任务仍可运行。部分连接与操作有单独条件，不能把 Live 覆盖等同于完整 Agent 标签已开放。适合先验撤销权限后是否仍能继续写入，以及挂断、回到新会话后任务是否重复执行。 [Google 官方公告](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)
3. **DeepSeek：`deepseek-flash` 已切到 V4.1 Flash 1214，计算机操作能力增强。** 12 月 14 日更新 Web、App、API，调用名和定价不变，并公开 MIT 许可权重。模型通过 Agent 宿主获取屏幕与工具，不能把模型 API 当成自带桌面的执行器。官方称并行工具调用减少了等待；OSWorld 2.1 的 83.3 用的是 82 个无网络任务子集，编程成绩用 Claude Code，不与其他组合横比。对既有别名回归重点是固定宿主和工作负载，检查串并行工具依赖、漏结果和到业务完成的总时长。 [DeepSeek 更新日志](https://api-docs.deepseek.com/updates/) · [模型权重](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

## Agent 工程与研究

4. **Claude Enterprise 插件管理 API 正式可用。** 12 月 14 日 GA，符合条件的企业管理员可通过发布流水线查看、发布插件版本，选择成员接收的版本并设置访问范围；读写管理权限分开。它让插件也能按版本回退，但不是所有订阅都有，也不等于旧会话会自动切回。上线前分别检查允许/拒绝访问的两组用户实际加载的版本，以及回退后重开会话的生效情况。 [Anthropic 发布说明](https://claude.com/changelog/plugins-api-is-generally-available)
5. **Fish Audio 发布语音 Agent 的开放权重核心 Realtime1-Mini。** 12 月 14 日。35B 总量、约 3B 激活的音频推理模型直接读取流式语音，另有每 320ms 判断轮次的模型，可在确认轮末前起草、用户继续说时取消。自托管需配流式 TTS，官网托管则用 Live 3；官方端点 84.9 的语音榜分数不能当成自托管结果。验收先区分真实打断、句中停顿、简短附和，再量“用户停说到听见首段回复”的时延。 [Fish Audio 技术说明与权重入口](https://fish.audio/blog/fish-audio-realtime1-mini/)
6. **ToolVisor：让 Agent 试写，但不立刻写到真实服务。** arXiv 12 月 14 日公开列表，12 月 10 日提交。它把写入效果留在会话私有日志，再叠加到后续读取，让依赖前一步写入的动作能继续验证，真正写入单独受控。作者报告 Copilot Tuning 已部署，并在 600 个 AutomationBench 任务中将树搜索首次通过率从 48.6% 提升到 77.0%；这是其试验结果，部分搜索语义无法精确重建。试用重点：对照“会话内可看到、外部状态没变、批准后只提交一次”三个独立断言。 [论文](https://arxiv.org/abs/2612.17637)
7. **Beyond Recall：找齐多模态证据，仍可能答错。** arXiv 12 月 14 日公开列表，12 月 11 日提交。基准将图像、视频、PDF 分散到不同时间的会话，分别测记忆检索、推理和管理。作者报告，被评系统平均有 70.0% 的题取齐证据，但在这些题上的平均准确率只有 40.7%。这不是某个线上系统的故障率；做自己的验收时，把证据召回与跨材料解题分开计分，避免把“都找到了”当作业务通过。 [论文与基准入口](https://arxiv.org/abs/2612.18117)

**接下来值得跟踪：** 实时 Agent 的关键不是更快点鼠标，而是不同节奏下仍能安全交接、停止和确认结果。工具写入越多，越值得把试运行、人工批准和实际生效分开验证。
