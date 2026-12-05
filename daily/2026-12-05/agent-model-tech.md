# Agent 与大模型技术热点｜2026-12-05

观察窗口：北京时间 12 月 4 日 09:00 至 12 月 5 日 09:00 为主，补充近 7 天影响选型的发布。日期按官方来源；性能与基准分数为作者报告，未独立复测。

## 头部 AI 公司重大变化

1. **阿里通义：Qwen4-35B-A3B 已开放权重，并提供托管 API。** 12 月 4 日发布报道与官方模型卡可交叉核对：Apache 2.0，35B 主模型、每 token 激活 3B，另有 20B n-gram embedding 和 2B MTP 模块，原生上下文 1,048,576 token。架构把线性与稀疏注意力混用，目标是降低长序列缓存负担。**3B 激活量不是显存需求**；自托管要按权重格式、运行时和上下文实测。官方称 Qwen Cloud 还有内置工具，不能默认自部署与托管行为一致。 [Qwen 官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [Hugging Face 发布说明](https://huggingface.co/blog/qwen4)

2. **Anthropic：Claude Enterprise 可在文件存储前执行组织检查。** 12 月 4 日进入 Beta，默认关闭，由组织 Owner 开启。覆盖 claude.ai 聊天和经典项目中的指定上传场景；组织端点可根据文件详情、Microsoft 敏感度标签或内容拒绝上传。它将部分数据策略前移到入库前，不是全渠道 DLP。采用前先列清覆盖面，用合成文件核对该允许、该拒绝、检查不可用三种情况。 [官方公告](https://claude.com/changelog/inference-hooks-check-uploaded-files) · [文件检查文档](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks)

3. **Microsoft：MAI-Transcribe-2.5 进入 Foundry 公测。** 12 月 3 日公告：65 种语言、最多 10,000 个提示关键词，公开价每音频小时 US$0.10。关键词适合内部术语和产品名，会议类应用还得看说话人归属。微软报告 FLEURS 64 种语言平均词错率 4.5%；「1 小时音频不到 6 秒」是厂商公布的速度，不等于包含上传、排队的服务 SLA。 [Foundry 公告](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/mai-transcribe-2-5-1-on-multilingual-accuracy-and-speed-at-0-10-per-hour-of-audi/4578746) · [模型卡](https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf)

## Agent 与模型技术

4. **Ai2 Molmo 3：开放视觉模型开始把深度、可见性和拒答一起评估。** 12 月 3 日发布 4B、8B 权重及训练数据、代码。作者报告 8B 的指定点深度估计在 Depth-Eval 达 83.0；在 Normal-Eval 对没有定义的表面点，88.2% 正确拒答。可把定位拆成「看得见吗、指得准吗、没证据能否不猜」；3D 基准成绩不直接代表网页控件定位精度。 [Ai2 发布公告](https://allenai.org/blog/molmo3)

5. **Ai2 MolmoWeb 2：用跨站轨迹训练可执行的视觉浏览 Agent。** 12 月 2 日开放；约 3.4 万条浏览轨迹用于扩充监督训练，之后再做强化学习。27B 版在 Odysseys 的完整任务通过率为 46.0%；Online-Mind2Web 的 75.3% 使用 GPT-6 Luna 判分，口径不同。适合研究长链路 GUI 操作，迁移到测试场景时，应独立核对最终页面状态或导出物，不只让模型给轨迹打分。 [Ai2 发布公告](https://allenai.org/blog/molmoweb2)

6. **Ai2 DR Tulu 2：在模拟检索环境里训练，去真实网页上评估。** 12 月 1 日开放 4B 模型和 DR-Anything。模拟环境保留干扰文档而非只放答案，训练过程可重复；在三个真实网页基准的同题、同训练步数对照中，作者报告模拟训练平均 38.2、真实网页训练 35.4。它说明可先把评估环境做成可控变量，不证明模拟能覆盖所有线上检索故障，特别是过期、权限和来源冲突。 [Ai2 发布公告](https://allenai.org/blog/dr-tulu2)

**优先关注：** 自托管 Qwen4 时先用短文本验工具协议，再按输入长度和模态测显存、首 token 延迟与吞吐；做 GUI Agent 时，先把「任务最终状态」做成独立验收，再比较纯视觉和截图加 DOM 是否各有优势。
