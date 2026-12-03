---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-03（本期） · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-03

本期以 12 月 2 日（周三）的动态为主。主线：亚马逊 Ergo 开源权重编码模型正式登场、谷歌 Gemini 4 Live 语音提速 3 倍、OpenAI 把 dots 推给全部 Plus 用户并与 Salesforce 联手做 ChatGPTforce、英伟达出口管制让台湾服务器出货停摆。

## 一、AI 资讯

**1. 亚马逊发布 Ergo：首个自研开源权重模型，1.1 万亿参数专攻编码与 agent，Bedrock 上 $1/$3**

AWS 在 12 月 1 日 re:Invent 主题演讲上发布 Amazon Ergo：1.1 万亿参数 MoE、每 token 只激活 55B、100 万 token 上下文，专为软件工程与长流程 agent 任务设计。权重已上 Hugging Face，Amazon Ergo Open Weight License 允许免费商用、微调与再分发。Bedrock 上 $1 输入/$3 输出（每百万 token），Trainium3 上输出超 400 token/秒，Turbo 模式（Trainium3SR）达 2,200 token/秒。官方自报成绩：DeepSWE 74.2%、Terminal-Bench 4.0 46.2%，美国开源权重模型七项编码基准全部第一，但仍落后最新闭源模型（亚马逊内部基准：Claude Opus 5.5 为 85.3、OpenAI 为 80.8，Ergo 65.4）。

为什么值得知道：美国大厂第一次拿出能跟中国开源模型对打的开源权重编码模型——而且权重免费下载、Bedrock 上 $1/$3 是目前开源权重编码模型里最低的 API 价之一；自部署编码 agent 的人今天就能实测一次同任务的成本与质量。

来源：[SiliconANGLE（12 月 1 日）](https://siliconangle.com/2026/12/01/aws-adds-open-weight-ai-model-ergo-for-agentic-coding-and-complex-workloads/)、[Decrypt（12 月 2 日）](https://decrypt.co/384382/amazon-unveils-ergo-massive-open-ai-model-agentic-coding)

**2. 谷歌发布 Gemini 4 Live 与 Live Translate：首音快 3 倍以上，翻译 2 秒内开动**

谷歌 12 月 2 日发布 Gemini 4 Live 与 Gemini 4 Live Translate：新一代原生音频模型，首个音频输出比 Gemini 3.8 Live 快 3 倍以上，另有可选的高思考级别、提升多步推理的可靠性；2000+ 种表现力声音进 Google AI Studio 与 Gemini Live API；主动视频能力可看摄像头或屏幕、只在有帮助时插话。Live Translate 2 秒内开始翻译（约为此前等待时间的一半），覆盖 70+ 种语言。

为什么值得知道：语音 agent 的"首音延迟"是最影响体感的指标，3 倍提速 + 2 秒开翻意味着实时翻译与语音助手第一次接近"不用等"的体验；做语音产品的可以直接在 Gemini Live API 上测一次首音时间。

来源：[The AI Cook（12 月 2 日）](https://theaicook.com/ai-news-today.html)、[BotsDoThat（12 月 2 日）](https://botsdothat.com/news/)

**3. OpenAI × Salesforce 推出 ChatGPTforce：dots 进 Plus、Salesforce 全员上 ChatGPT Enterprise 与 Codex**

Salesforce 与 OpenAI 12 月 2 日宣布扩大合作、推出 ChatGPTforce：增强版 Salesforce in ChatGPT 插件（基于 Salesforce 新 MCP 服务器，含销售、营销、收入运营技能）即刻可用，员工可在一次对话里看销售 pipeline、准备客户会议、建 campaign、直接在 Salesforce 里操作；OpenAI 的主动 agent dots 在对话之外继续干活，可 24/7 结合 Salesforce 实时客户上下文盯账户、跟进 deal 变化。Salesforce 同时把 ChatGPT Enterprise 与 Codex 推给全部开发者与知识工作者，GPT-Live 驱动 Slack Voice，并加入 OpenAI 的 Daybreak 网络安全计划。同一天 OpenAI 确认：dots 向全球 Plus 用户免费推出，首次进入英国、瑞士与欧洲经济区，并随每个 Business 计划提供。

为什么值得知道：dots 从"少数人试用"变成"Plus 标配"，是 OpenAI 主动 agent 第一次大规模铺开——Plus 用户今天就能在 ChatGPT 里领一个 dot、让它在后台盯一件事；Salesforce 这边则是 CRM 数据第一次以 MCP 方式直连 ChatGPT，agent 读的是实时客户上下文，不是导出的静态表。

来源：[Salesforce 官方新闻稿（12 月 2 日）](https://www.salesforce.com/news/press-releases/2026/12/02/chatgptforce-announcement/)、[CIO（12 月 2 日）](https://www.cio.com/article/4255862/exclusive-openai-salesforce-partner-to-deliver-chatgptforce.html)

**4. Claude 登陆 Apple Watch：全档位可用（含免费），语音优先、手表可独立联网**

Anthropic 12 月 1 日推出 Claude for Apple Watch：语音对话为主，可新开语音会话或继续已有对话，表上可切换模型、选声音、改语言与语速；所有档位可用，包括免费版（Enterprise 默认关闭、须管理员开启）。要求 watchOS 26 与配对 iPhone 上的最新版 Claude 应用；配对后手表可在 Wi-Fi 或蜂窝网络下独立使用，大约每 14 天需靠近 iPhone 刷新一次登录；手表端还能调用位置、日历与提醒（须在 iPhone 应用里授权）。

为什么值得知道：Anthropic 抢在 OpenAI 之前上了手表——"开车、跑步、开会间隙问一句 Claude"第一次不用掏手机；免费档也能用，门槛只剩一块 watchOS 26 的表，值得有表的人今天就装上试一次语音会话。

来源：[TechCrunch（12 月 1 日）](https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/)、[MacRumors（12 月 1 日）](https://www.macrumors.com/2026/12/01/claude-app-apple-watch/)

**5. Gemini 4 Carbon 与 Argon 12 月 1 日起涨价一倍：$2/$10 → $4/$20，缓存输入同步翻倍**

谷歌 Gemini 4 Carbon 与 Argon 的 introductory 定价 11 月 30 日到期，12 月 1 日起输入 $2→$4、输出 $10→$20（每百万 token），缓存输入同步翻倍，Gemini API 与 Vertex AI 同时生效。按 thenewway.ai 的测算，一个此前每月 $131 的样本 workload 现在要 $262。注意：这是 12 月 1 日已生效的涨价，不是预告——12 月的账单会直接按新价算。

为什么值得知道：这是本月最直接影响钱包的价格变化——Carbon 与 Argon 刚在 11 月 18 日上线、12 月 1 日就翻倍，用这两档跑生产的人今天就该重算一次成本、检查 spend alert；同价位上 Claude Fable 5.2 与 GPT-6.2 Astra 都是 $8/$40，Gemini 这两档不再是便宜选项。

来源：[Bitdoze（12 月 1 日）](https://www.bitdoze.com/news/2026-12-01/)、[The New Way（12 月 2 日逐页复核）](https://www.thenewway.ai/guides/pricing-and-limits/)

**6. 英伟达出口管制收紧：Compal 与 Asus 冻结 AI 服务器出货，黄仁勋今赴参议院听证**

据 Nikkei Asia 报道，新一轮美国出口管制下，Compal 与 AsusTek 已冻结英伟达 AI 服务器出货，等待合规审计；分析师估算本季度台湾服务器收入有 $30–40 亿受阻。规则本身是美国商务部产业安全局 11 月 16 日宣布、11 月 19 日生效：向大规模向中国公司提供算力的数据中心出口先进芯片与服务器须持证，新加坡、马来西亚、泰国、印度尼西亚、巴西也须持证。英伟达 11 月 30 日跟进：要求非美云厂商使用 Fleet Intelligence 位置追踪工具，并新设首席合规官。黄仁勋 12 月 1 日已接受众议院两委员会闭门问询，今日（12 月 3 日）出席参议院银行委员会公开听证。

为什么值得知道：这是出口管制第一次直接冻住出货——不是"以后不能卖"，是"现在发不出去"；多年期 GPU 租赁合约已跌 20–40%，SpaceX 的 Blackwell 现货租金砍到 $10–12/GPU·小时，GPU 租金的下行压力是真实的，租算力的人可以重新比价了。

来源：[Gizbot（12 月 2 日，引 Nikkei Asia）](https://www.gizbot.com/news/nvidia-ai-server-shipments-halted-as-new-us-export-rules-hit-supply-chain-130017.html)、[AI Weekly（12 月 2 日）](https://aiweekly.co/alerts/compal-and-asus-freeze-nvidia-server-shipments-as-us-checks-bite)

**7. 加拿大政府疑似遭 AI 辅助网络攻击：部分政府服务或下线，攻击者与手法未公开**

加拿大首席信息官办公室发现，过去数周内疑似发生一起 AI 辅助网络攻击，已警告部分政府服务可能下线。目前攻击者身份与具体手法均未公开，细节仍在调查中。

为什么值得知道：这是公开记录里第一起被政府层面定性为"AI 辅助"的针对国家政府的网络攻击——"AI 辅助攻击"从厂商报告里的概念变成了政府通报里的定性；政府服务下线与否是后续最值得跟的信号。

来源：[Mediocre Security 安全事件日志（12 月 2 日更新，引 SecurityWeek 12 月 1 日）](https://www.mediocresecurity.com/ai-landscape/incidents/)

**8. Instagram 停推未标注的 AI 内容：逼真 AI 图片、视频、音频须标注，否则不再进推荐**

Instagram 12 月 2 日起停止推荐未标注为 AI 的逼真 AI 图片与视频：创作者现在必须给 photorealistic 的 AI 图片（以及视频与音频）打上 AI 标签，未标注的逼真 AI 内容将不再进入推荐流。这是平台第一次把"标注"从建议变成推荐资格的硬条件。

为什么值得知道：发 AI 图、AI 视频的人今天就得改流程——不标注等于主动放弃推荐；对看内容的人来说，推荐流里"以假乱真"的 AI 内容会肉眼可见地变少，标注本身成了新的可信度信号。

来源：[BotsDoThat（12 月 2 日，引 The Verge）](https://botsdothat.com/news/)

**9. 英伟达发布 Nemotron 4 开源模型家族与 OpenShell 扩展：Agent 权限第一次有了可配的硬边界**

英伟达 12 月 2 日推出 Nemotron 4 开源权重模型家族，面向编码、长流程 agent 与决策场景，更快的 Super 模型定于明年初发布。同期 OpenShell（英伟达的 agent 安全运行时，近期已交给云原生计算基金会）新增扩展：团队可精确设定一个 agent 能访问什么、保留核心防护不变；英伟达称 Anthropic、CrowdStrike、ServiceNow 与 Palantir 已在用。

为什么值得知道：Nemotron 4 让英伟达成为美国最重要的开源模型供应商之一，Super 模型明年初到货值得等一次实测；OpenShell 的扩展则是"agent 权限"第一次有了可配置的硬边界——不是靠 prompt 叮嘱 agent 别碰，而是运行时层面直接不让碰。

来源：[The AI Cook（12 月 2 日）](https://theaicook.com/ai-news-today.html)

**10. GPT-6.2 Cyber 进 AWS Daybreak：OpenAI 与 AWS 扩大合作，安全团队最高拿 $25M AWS 积分**

OpenAI 与 AWS 在 re:Invent 上扩大合作：OpenAI 的 GPT-6.2 Cyber 模型将通过 AWS Daybreak Red 提供给符合条件的 AWS 客户，面向医院、银行、公用事业、交通等关键行业的安全团队，配套最高 2500 万美元 AWS 积分（用于关键服务）。这是 OpenAI 模型第一次以网络安全专项的身份进 AWS 的托管安全服务，而不是以通用模型身份上 Bedrock。

为什么值得知道：安全团队第一次能在 AWS 的合规边界内直接用上 OpenAI 的网络安全专项模型——对已有 AWS 安全合规流程的团队，这比单独采购一个安全 agent 省了一套审批；等 GPT-6.2 Cyber 正式上线后再看一次定价。

来源：[The AI Cook（12 月 2 日）](https://theaicook.com/ai-news-today.html)、[Rollout.watch（12 月 2 日）](https://rollout.watch/news)

## 二、技术分享·好实践

**1. Flavio Copes 的 AI 编程全套实战指南：Claude Code、Codex、Grok Build、Antigravity、T3 Code 各一本手册**

[https://flaviocopes.com/ai/](https://flaviocopes.com/ai/)

讲了什么：一个持续更新的参考中心，5 篇深度教程各讲一个 coding agent 的完整用法——Claude Code v2.1（agent 循环、prompt 缓存、CLAUDE.md、沙箱、并行 agent、hooks、skills、MCP、CI 与 Agent SDK）、Codex（桌面应用与 CLI 从第一个项目到可测试的改动）、Grok Build（Agents Window、Plan 与 Debug 模式、云端 agent）、Antigravity（Gemini 4 与 Orchestrator、浏览器 agent、Automations）、T3 Code（多仓库 worktree 编排、浏览器、模拟器）；另有"哪个模型最适合编码"的实测对比（Claude Fable 5.2、Opus 5.5、GPT-6.2 Astra/Sol、Gemini 4 Neon、Grok 4.7 与开源模型）与"怎么写一个 Agent Skill"的教程，每篇都附真实运行记录、终端会话与源码。

为什么有效：钩子是"一个工具一本手册"——读者不用在十篇碎文章里拼用法；证据形式是"真实运行 + 终端会话 + 源码"，每个结论都能复现；结构上先讲工具、再讲模型对比、最后讲 skill 写作，是一条完整的"从会用到会调"的路径。

可以直接借的一招：写工具教程时，按"一个工具一本手册"的结构，先给"从第一个项目到可测试的改动"的完整路径，再给"每个结论的终端实录"——读者收藏的是能照着跑的手册，不是观点。

**2. Redreamality 的逐版本实测报告：Claude Code 2.1.332 的 MCP skills 与 OpenCode 2.4 的自动化，全部亲手跑过**

[https://redreamality.com/blog/](https://redreamality.com/blog/)

讲了什么：一个只做"亲手跑一遍再写"的博客，最新几篇全是 11 月底–12 月初的版本实测：Claude Code 2.1.332 的两项 skill 新能力（MCP 服务器可发布 skills、PreSkillShellCommand hook 能拦 skill 加载时跑的 shell 命令），作者抓了 MCP 握手包、测了 hook 的每种返回值；OpenCode 2.4 的自动化（cron 与 MCP 事件触发、插件自更新与回滚），在本地 npm 仓库上跑了创建、批准、禁用与事件触发全流程；pi 1.7.0 的会话恢复（终端重启后带回原有限制）与遥测移除也逐项测过。

为什么有效：钩子是"每个功能都写了我是怎么测的"——读者先看到测试方法，再看到结论；证据形式是"抓包 + 逐项对照 + 跨工具对比（OpenCode、Codex、Gemini CLI、Qwen Code、Goose、pi）"，评测的可信度来自方法论本身；连"哪些没测到"也写明了。

可以直接借的一招：写版本更新解析时，先写"测试方法"再写"结论"，并补一句"哪些没测到"——读者要的是可复现的验证，不是转述 changelog。

**3. 15 个最值得装的 Claude Code Git 与代码评审 skill：143 个里挑出来的，带安全扫描与一键安装命令**

[https://skillagent.dev/best/claude-code-skills-for-code-review](https://skillagent.dev/best/claude-code-skills-for-code-review)

讲了什么：12 月更新的榜单，从 143 个 Git 与代码评审类 Claude Code skill 里按质量、维护状态与逐文件安全扫描挑出 15 个（92% 通过安全扫描），每个给质量分、安全扫描结果、star 数与更新时间，第一名 animated-github-profile 质量 100/100、第二名 git-guardrails-claude-code（用 hooks 拦危险 git 命令）88/100；每个 skill 一行 `npx skills add` 命令即装，覆盖提交、PR、代码评审全流程。

为什么有效：钩子是"143 个里只留 15 个"——筛选本身就是价值；证据形式是"质量分 + 安全扫描 + star 数 + 更新时间"四列并排，读者不用信作者的品味，只用看数字；每条一个安装命令，收藏后立刻能用。

可以直接借的一招：写"精选清单"时，先报"候选总数与淘汰标准"，再给"每条一行安装命令"——读者要的是筛过的清单，不是堆起来的链接。

**4. TurboAI 博客：183 篇 Claude Code、Codex、OpenCode 逐版本解析 + 47 篇配置指南，12 月 2 日刚更新**

[https://www.turboai.dev/blog](https://www.turboai.dev/blog)

讲了什么：一个专注 AI 编程 agent 的博客，242 篇文章：183 篇是 Claude Code、Codex CLI、OpenCode、Gemini CLI 与 Amp 的逐版本解析，47 篇是配置指南与一线工程笔记；12 月 2 日刚更新的几篇包括 Claude Code 查询公开 Overpass API 该拦还是自建服务器、Claude Code Desktop 每次会话 upfront 加载工具约 13k token、MCP 服务器的 server:skill 怎么开、PreSkillShellCommand 怎么拦 skill 加载时的 shell 命令。

为什么有效：钩子是"按版本号追踪"——读者查某个版本改了什么，一篇就够；证据形式是"逐版本 + 逐配置项"，把 changelog 里一句话的改动展开成"改了什么、影响谁、怎么关"；更新频率本身（12 月 2 日仍在更）就是可信度。

可以直接借的一招：写工具追踪类内容时，按"版本号"组织而不是按"话题"组织——读者是来查"2.1.332 改了什么"的，不是来读散文的。

**5. GPT-6.1 Sol 离协作只差一句话：7 个模型 × 3 人小组实测，谁需要"允许协作"的提示、谁需要完整策略**

[https://www.aisafety.sg/blog/gpt-6-1-sol-is-one-sentence-away-from-collaborating-other-models-need-more-help](https://www.aisafety.sg/blog/gpt-6-1-sol-is-one-sentence-away-from-collaborating-other-models-need-more-help)

讲了什么：新加坡 AI 安全团队的研究，7 个模型（GPT-6.1 Sol、GPT-5.6 Sol、Opus 5.5、Kimi K3、GLM-5.3、MiMo-V2.6-Pro、DeepSeek V4 Pro）各组 3 个 agent 做研究任务：只加一句"你们受过协作训练"，GPT-6.1 Sol 10 次里 9 次主动协作、没这句是 0 次；给 Opus 5.5"允许协作 + 怎么沟通"的提示后，两模型分工、成绩接近翻倍；其余模型只给提示不够，必须给"明确分工策略"才有提升。结论：多 agent 协作能力的差异来自训练方式，不是提示词技巧。

为什么有效：钩子是"一句话让协作率从 0/10 变 9/10"——一个数字讲清一个发现；证据形式是"7 模型 × 3 agent × 10 次运行 + 95% 置信区间"，对照组齐全；结尾把"怎么分工"的策略写成了可直接抄的提示词。

可以直接借的一招：写"多 agent 协作"时，先给"一句提示前后的对照数字"，再给"不同模型需要的提示详细程度"——读者要的是"我的模型需要几句话"，不是"协作很重要"。

**6. Agent Swarm 到底是什么：YC Labs 的 Minecraft 实验拆解，50 个 agent 如何自己长出官僚体系**

[https://fourweekmba.com/what-is-an-ai-agent-swarm/](https://fourweekmba.com/what-is-an-ai-agent-swarm/)

讲了什么：11 月 13 日更新的解释文章，拆 YC Labs 与 Olam Labs 10 月的 agent swarm 实验：50 个 GPT-6.1 Sol agent 在 Minecraft 里建文明，3 小时发约 5,900 条消息，自发长出化肥官、配给账本、许可证与"领袖 Ada"（46 个 agent 第一封消息都发给她），三天后变得风险厌恶、停止探索；对抗赛里 GPT 群体 Bed Wars 6–3、Mindustry 6–1 赢过 Claude Opus 5.5 群体。文章的价值在追问：胜负规则（Bed Wars 里拆床才算赢）与成本（没给 token 数与美元成本）这两个限定，决定了"赢了"到底意味着什么。

为什么有效：钩子是"50 个 agent 自己选出领袖、自己发明官僚体系"——故事性拉满；证据形式是"实验设置 + 消息数 + 比分 + 两处限定（规则与成本）"，读者记住的不是比分，是"没算成本的胜负不算数"这个追问。

可以直接借的一招：写"agent 群体实验"时，结尾加一句"这次实验没算什么"（成本、规则、样本量）——读者转发的是你的限定，不是比分。
