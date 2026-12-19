# GitHub 整体与 AI 趋势｜2026-12-19

北京时间约 09:05 核对 [GitHub Trending 官方日榜](https://github.com/trending)。下文「总星／今日」是同一页面快照，今日不是自采滚动 24 小时净增。官方周榜未能直接读取；周数据仅引用 [第三方 12 月 18 日 12:35 北京时间快照](https://github.com/YunhaoDou/github-weekly-trending)，不混排。

## 整体开源项目

1. **[PHP 源码](https://github.com/php/php-src)｜41,971 总星，今日 +41。** 五条在支持期内的分支在 12 月 17 日同步发布安全更新，包含 8.6.1。适合 PHP 应用和平台团队先查实际运行的镜像与版本，而不是以日榜热度定升级优先级。[PHP 发布公告](https://www.php.net/news/2026-12-17-1/php-8-2-37-php-8-3-38-php-8-4-29-php-8-5-14-and-php-8-6-1-released)
2. **[Unity Catalog](https://github.com/unitycatalog/unitycatalog)｜3,935 总星，今日 +112。** 给表、文件、函数及模型等资产提供统一目录。12 月 10 日 UTC 发布的 v0.8.0 新增 Spark 4.3 连接产物；适合多引擎数据平台比较元数据与权限行为。开源项目不等同商用托管版本。[v0.8.0](https://github.com/unitycatalog/unitycatalog/releases/tag/v0.8.0)
3. **[GPUI](https://github.com/zed-industries/gpui)｜第三方周快照 +3,244。** Zed 团队的 Rust GPU 加速 UI 框架，面向原生应用与 WebAssembly。适合内部桌面工具的架构评估；仍未到 1.0，iOS 属实验支持，不以平台列表替代兼容性验证。[项目说明](https://github.com/zed-industries/gpui#pre-10-status)

## AI 项目

4. **[OpenAI Plugins](https://github.com/openai/plugins)｜11,946 总星，今日 +1,117。** Codex 插件样例集，展示如何把清单、Skill、MCP、hooks 放在同一插件里。适合做团队级 Agent 扩展的研发和平台人员。样例上架不等于对每个账号可用，也不代表 hooks 或连接器权限经过你方审批。[目录与清单说明](https://github.com/openai/plugins#plugins)
5. **[Cinetic](https://github.com/Leonxlnx/cinetic)｜3,865 总星，今日 +768。** v3 在 12 月 16 日发布，让编码 Agent 从简报生成可编辑的短片工程，而不只交 MP4。适合产品演示、界面走查与动效设计；应核对素材授权及关键镜头是否真正可改。[v3.0.0 与可编辑示例](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0)
6. **[vLLM Ascend](https://github.com/vllm-project/vllm-ascend)｜3,500 总星，今日 +30。** 昇腾后端插件上榜。近期版本背景：12 月 8 日的 v0.30.0.post2 涵盖滑窗模型 KV Pool 及外部 KV 加载的修正，适合异构推理平台；这是指定 vLLM、CANN、torch_npu 组合下的版本说明，不能从插件名推断任意栈兼容。[版本矩阵与修复](https://github.com/vllm-project/vllm-ascend/releases/tag/v0.30.0.post2)
7. **[Anarlog](https://github.com/fastrepl/anarlog)｜10,490 总星，今日 +16。** 无需会议机器人入会，可本地转录、用 SQLite 存数据；12 月 18 日 UTC 有新桌面构建。适合需要掌控录音存储的团队；本地转录、本地存储和调用外部模型是三个不同环节，不能假设全程离线，使用前也应确认会议参与者的录音授权。[桌面 v2.0.20](https://github.com/fastrepl/anarlog/releases/tag/desktop_v2.0.20)

**两条观察：** AI 工具开始更重视可编辑产物和可审查的插件清单；基础设施的关键仍是版本矩阵与接口兼容，不是作品演示或一次上榜。**优先看 OpenAI Plugins 和 vLLM Ascend：** 前者适合静态检查一个插件声明了哪些权限，后者适合把后端版本、设备和传输路径整理成明确的验收矩阵。未安装或运行项目。
