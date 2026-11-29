# 11 月 29 日｜Agent 与大模型技术简报

观察窗口：北京时间过去 24 小时优先，另列近 7 日遗漏的版本更新和 48 小时内即将生效的迁移。以下是官方文档和发布记录，不把截止提醒当成新上线。

## 头部 AI 公司重大变化

1. **Google Gemini API：12 月 1 日起，两个 2.5 模型 ID 将自动转发。** `gemini-2.5-pro` 转到 `gemini-3.8-flash`，`gemini-2.5-flash` 转到 `gemini-3.5-flash-lite`，并按目标模型费率计费。这是 Gemini Developer API 的已公告变更，不是 Vertex AI 的通用结论。风险是旧 ID 仍能调用，但行为和账单基线已变。若网关仍保留旧别名，建议核对工具调用、结构化输出和实际响应模型，不只看 HTTP 成功。 [Google 退役表](https://aistudio.google.com/docs/deprecations)
2. **Anthropic：11 月 30 日停用 Opus 4.8 的 API Fast 模式。** 10 月 30 日已公告，`claude-opus-4-8` 搭配 `speed: "fast"` 届时返回错误；要继续用 Fast 模式，官方指向 Opus 5.5。本条不是 Opus 4.8 整体退役，也不是 Sonnet 4.5 的退役提醒。排查应同时匹配模型 ID 和速度字段，避免漏掉只在低延迟路径使用的配置。 [Claude Platform 更新日志](https://platform.claude.com/docs/en/release-notes/overview)
3. **阿里通义：Qwen Code v0.28.6 支持挂起并恢复等待中的托管会话（11 月 26 日已发布）。** 等工具审批、回答或后台工作时，部分托管回合可挂起；发布说明还明确覆盖重启后恢复审批等待。Web Shell 则用幂等键处理提交，并对临时失败自动重试。这是会话与提交机制的变化，不是新模型，也不代表任意工具都能安全重放。接入常驻 Agent 时，重点区分「恢复等待」与「重复执行」。 [Qwen Code v0.28.6](https://github.com/QwenLM/qwen-code/releases/tag/v0.28.6)

本期不凑条数。两个可落地的关注点：**模型别名要能追踪实际路由与费率；Agent 恢复要能区分回合状态与外部动作是否已提交。**
