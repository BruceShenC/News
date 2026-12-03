# AI 独立 Skill 热度双榜｜2026-12-03

**Diagram Design 近周净增 +4,840，仍居首；Hallmark +4,103 越过 Impeccable，来到第三。** 今天更值得看 Last30Days 4.9.0：新版补上了历史调研的时间边界，避免把后来发布的版本写进旧日报。

**样本与口径：** 北京时间 12 月 3 日约 09:01 核对 13 个固定公开候选。按[上期](https://github.com/BruceShenC/News/blob/main/daily/2026-12-02/ai-skills-ranking.md)的 README／技能定义分类，12 项符合独立 Skill，不是 GitHub 全站排名，可能漏掉低星快涨项目。公开详情 API 获取 10 个整数，其中 [Archify](https://github.com/tt-a1i/archify) **102,539** 只观察，不把整仓热度算给一个子项；另 3 项使用仓库页约数。读取不等于数据生成时刻，可能有缓存。框架、市场与合集不入榜。

## 总 Stars｜样本前十

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **238,042**：编码假设、小改动和验证目标；研发、QA；Claude Code、Cursor。
2. [Taste](https://github.com/Leonxlnx/taste-skill) **124,716**：网页设计与浏览器检查；前端、设计；Claude Code、Codex 等，先看 hooks 和素材授权。
3. [Impeccable](https://github.com/pbakaus/impeccable) **120,964**：界面设计、审查和复测；前端、UI QA；Claude Code、Codex、Cursor 等。
4. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **约 81.6k**：防御性代码审查与证据复核；安全、平台 QA；Claude Code 等兼容宿主，仅审查获授权的代码。
5. [Last30Days](https://github.com/mvanhorn/last30days-skill) **79,576**：近期跨来源讨论及引用；研究、产品；Claude Code、Codex、Cursor 等，来源覆盖受权限和额度影响。
6. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **77,877**：HTML／SVG 技术图解；架构、文档；Claude Code、Codex、Cursor 等，依赖方向仍需核对。
7. [Humanizer](https://github.com/blader/humanizer) **76,282**：减少模板化文风；作者、编辑；Claude Code、Codex 等，谨防引入原文没有的事实。
8. [Hallmark](https://github.com/Nutlope/hallmark) **65,204**：站点设计、审查和改版；前端、设计；Claude Code、Codex、Cursor、OpenCode。
9. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **约 63.6k**：用短步骤和行动优先组织输出；偏好结构化指引的人；Claude Code、Cursor，非医疗用途。
10. **第 10 位不强排：** [Book to Skill](https://github.com/virgiliojr94/book-to-skill) **约 39.6k**，将有权使用的文档制成可追溯知识 Skill，适合知识团队，支持 Claude Code、Codex、Copilot 等；[女娲 Skill](https://github.com/alchaincyf/nuwa-skill) **39,584**，面向研究、写作，以人物观点组织思考，支持 Claude Code、Codex、Cursor 等，生成内容不是人物原话。约数与整数不能在这里可靠定序。

## 近 7 日 Stars 净增｜9 个可比样本

[11 月 26 日 08:58](https://github.com/BruceShenC/News/blob/main/daily/2026-11-26/ai-skills-ranking.md) 到 12 月 3 日约 09:01，北京时间，约 **7 天 3 分**。按相同 GitHub 仓库 ID 用详情整数相减，含取消 Star；括号是相对起点增幅，不是 Trending 或安装量。缺整数的 3 项不参与净增排序。

1. Diagram Design：73,037 → 77,877，**+4,840（6.63%）**
2. Last30Days：75,110 → 79,576，**+4,466（5.95%）**
3. Hallmark：61,101 → 65,204，**+4,103（6.72%）**
4. Impeccable：116,897 → 120,964，**+4,067（3.48%）**
5. Taste：121,567 → 124,716，**+3,149（2.59%）**
6. Humanizer：73,592 → 76,282，**+2,690（3.66%）**
7. Karpathy Guidelines：235,717 → 238,042，**+2,325（0.99%）**
8. 女娲 Skill：39,029 → 39,584，**+555（1.42%）**
9. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill)：30,425 → 30,765，**+340（1.12%）**。适合做技术汇报；支持 Claude Code、Codex 等，输出 HTML 幻灯片而非原生 PPTX。

**榜单变化：** Hallmark 与 Impeccable 的周增排名由第 4／第 3 换成第 3／第 4，今天仅差 36 星。两个窗口的起点不同，不据此判定持续加速。

**优先复核 [Last30Days 4.9.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.9.0) 的历史日期。** [修复 PR](https://github.com/mvanhorn/last30days-skill/pull/1744) 中，作者报告旧结果把 11 月 27／28 日的发行写进截止 11 月 22 日的查询。Windows 验证中，新路径保留截止日当天版本、排除其后版本，并增加测试区分空窗口与来源超时。可用三条脱敏记录放在截止日前、当天和次日，再模拟来源不可达；要看到「前两条保留，后一条排除，取数失败不报空」。未安装或复测。

**整数观察记录（仓库 ID:Stars）：** 1142983825:238042、1162099055:124716、1097346685:120964、1140843380:79576、1212769188:77877、1136666433:76282、1222917575:65204、1201730379:39584、1219042200:30765、1211139949:102539（仅观察）。[详情 API 示例](https://api.github.com/repos/mvanhorn/last30days-skill)

**项目仓库是否被维护者设为只读归档状态：** 10 个详情 API 样本均为否，另外 3 个未以详情 API 复核。与本期简报归档无关。平台兼容性是项目公开声明，Stars 不代表成熟度或安全性。
