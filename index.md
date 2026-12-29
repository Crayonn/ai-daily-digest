---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-29（本期） · [2026-12-28](digests/2026-12-28.html) · [2026-12-27](digests/2026-12-27.html) · [2026-12-26](digests/2026-12-26.html) · [2026-12-25](digests/2026-12-25.html) · [2026-12-24](digests/2026-12-24.html) · [2026-12-23](digests/2026-12-23.html) · [2026-12-22](digests/2026-12-22.html) · [2026-12-21](digests/2026-12-21.html) · [2026-12-20](digests/2026-12-20.html) · [2026-12-19](digests/2026-12-19.html) · [2026-12-18](digests/2026-12-18.html) · [2026-12-17](digests/2026-12-17.html) · [2026-12-16](digests/2026-12-16.html) · [2026-12-15](digests/2026-12-15.html) · [2026-12-14](digests/2026-12-14.html) · [2026-12-13](digests/2026-12-13.html) · [2026-12-12](digests/2026-12-12.html) · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-29

周一没有新旗舰模型发布，主线是三件事：一是信任，Anthropic 悄悄塞进 Claude Desktop 的设备检查模块被扒出后连夜下线，EleutherAI 因预训练研究封锁准备弃 Claude 转 Gemini；二是管制落地，美国 AI 芯片出口法案特朗普不签也不否、1 月 1 日自动成法，中国首部 AI 法草案 81 条完成一审提请；三是额度与价格，Codex 第四次假期重置承诺今早 8 点前落地、Kimi K3.2 Flash API 以缓存价输入价 2% 上线、Perplexity 把两个开源模型编排器免费到 1 月 31 日。

## 一、AI 资讯

1. **Anthropic 连夜下线 Claude Desktop 隐藏设备检查：加密模块可拼 136 项电脑信息，被批「间谍软件」【可实测】**
   为什么值得知道：研究者离线拆解发现 Claude Desktop 内置加密文件 umber-finch.bin（12-15 起随版本分发、登录约 30 秒后由服务器下发密钥解密），离线运行发出 153 次系统查询、拼出 136 项设备信息（含硬件标识、网络/代理、虚拟机迹象，并统计 5 秒内键鼠事件数但不记具体按键）；Anthropic 工程师 Addy Osmani 12-27 在 X 确认这是针对部分账号的反账号农场/转售测试、称未读聊天且已关闭，12-28 的 20.3155.2 与 19.39161.8 两版已移除该文件，12-24 的 20.3155.1 仍含。公司未发正式声明、受影响账号数未公布——装了桌面版的先升到 20.3155.2 再谈信任。
   来源：https://www.theregister.com/security/2026/12/28/anthropic-under-fire-for-hoovering-up-metadata-on-claude-users/5318502 ；https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174

2. **特朗普不签也不否决 AI 芯片出口法案：1 月 1 日自动成法，Blackwell 级芯片对华出口将成法定禁令**
   为什么值得知道：特朗普 12-27（美东）改口称不签署《2026 年出口管制现代化法案》（S.6088，参议院 12-20 一致同意、众议院 12-21 以 331–0 通过、12-21 送达白宫），按宪法十日规则（不含周日）将于 2027-01-01 无签名成法；法案实际上禁止向在华运营企业出口英伟达 B200/B300 及同级 AMD 芯片至少 18 个月，H200 仍可个案审批但附数量上限与国会预先通知，云端远程访问受控芯片须在 60 天内出许可细则，出口数据中心芯片一年内须带防转运验证（审计/声明/位置检查）。此前管制只是商务部规章，新法把最严一档写进成文法、总统也改不动。
   来源：https://www.trendforce.com/news/2026/12/28/news-trump-wont-sign-ai-chip-export-bill-over-concerns-about-china-ties-but-will-let-it-become-law-on-january-1/ ；https://thetechnews.com/story/trump-refuses-to-sign-ai-chip-export-bill-law-jan-1-2027

3. **Codex Cloud 上线 iPhone/iPad 应用实时预览：不用 Xcode 先看效果，但安装仍离不开 Mac【可实测】**
   为什么值得知道：OpenAI 12-28 宣布 Plus/Pro/Business 且有 Codex Cloud 权限的用户，可在桌面或手机上描述 iOS 应用、在聊天旁实时试玩预览并迭代，预览在浏览器运行、只支持 SwiftUI 子集，私有链接不会把应用装进手机；构建、签名、安装原生应用仍需带 Xcode 的 Mac，Android/Apple Watch 预览不支持。落差点很清楚：它砍掉的是「先看一眼」的门槛，不是上架链路。
   来源：https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/ ；https://community.openai.com/t/build-and-preview-iphone-apps-from-your-iphone/1450446

4. **【新进展】OpenAI 承诺第四次假期额度重置：北京时间今早 8 点前落地，截稿时落地确认未见【可实测】**
   为什么值得知道：继昨日已报的第三次重置后，Codex 负责人 Thibault Sottiaux 12-28 23:03 UTC（北京时间 12-29 07:03）在 X 称「本来想发点间谍软件，还是按剧本在美西 16:00 前发一次重置」——即北京时间今早 08:00 前，这是圣诞以来第四次；帖子未点名覆盖套餐、也未说清 5 小时窗与周限是否同清，截至发稿前公开渠道未见落地确认（前三次分别在 12-25、12-26、12-27 美西落地，第二次 Plus 曾延迟约 80 分钟）。今早开工前先看 /status 或 Usage，别按已回满排大活。
   来源：https://sysnote.net/news/openai-s-tibo-promises-a-fourth-holiday-codex-usage-limit-reset-by-4pm-pst-on-de ；https://retroaitracker.com/resets

5. **Kimi K3.2 Flash API 正式上线：1M 上下文、缓存输入只要输入价 2%，但思考模式关不掉【可实测】**
   为什么值得知道：月之暗面 12-28 把 12-22 发布、此前只在 Kimi App/Code 里跑的 K3.2 Flash 挂上开放平台，模型 ID 为 kimi-k3.2-flash，OpenAI 兼容接口、1,048,576 token 上下文全程统一价：输入 ¥2.00/百万 token（约 $0.30）、缓存命中 ¥0.04（输入价 2%）、输出 ¥8.00（约 $1.20），对照旗舰 K3.1 Pro 的 $2/$10，输出价约八分之一；5 档 reasoning_effort（low 至 max）可调，但思考模式始终开启、无法关闭，开源权重截至 12-28 仍未发布，官方还提示联网搜索工具在更新中、不建议近期上生产。
   来源：https://geroundtable.com/kimi-k3-2-flash-api-opens-cheap-tokens/ ；https://runtimewire.com/article/moonshot-kimi-k3-2-flash-api

6. **Perplexity 把 DeepSeek V4.1 Flash 与 Amazon Ergo 编排器免费到 1 月 31 日，可叠加 $1,000 假期额度【可实测】**
   为什么值得知道：Perplexity CEO 12-27（美东，北京时间 12-28）宣布付费 Pro/Max/Enterprise 用户在 Mac/Windows 应用与 CLI 里把 DeepSeek V4.1 Flash 或 Amazon Ergo 1.0 选作编排器（orchestrator）时，其 token 不计费至 2027-01-31，另可叠加此前 100,000 积分（合 $1,000、美西 1-02 23:59 到期）的假期额度；注意只有编排器本身免费，它派给前沿模型的子任务照常计费，免费账号、网页端与 API 不在范围内（API 上两模型标价分别为 $0.30/$1.20 与 $1.00/$3.00 每百万 token），且帮助页仍写 Ergo 不支持 Enterprise，与公告口径冲突，以自己模型选择器为准。
   来源：https://news.sulat.com/2026/12/28/perplexity-free-open-models/ ；https://www.gitshortsdaily.com/news/perplexity-free-deepseek-ergo-orchestrator-jan-31/

7. **EleutherAI 准备弃 Claude 转 Gemini：Anthropic 预训练研究封锁成「最后一根稻草」**
   为什么值得知道：The Information 12-28 报道，非营利研究组织 EleutherAI（约两个月前刚给全组织买了 Claude）预计 2027 年 1 月测试 Gemini 订阅并切换，执行主任 Stella Biderman 称 Anthropic 随 Opus 5.6（12-21）落地的预训练研究封锁是最后一根稻草——封锁覆盖任意规模模型的预训练数据、tokenizer、架构、优化器与 scaling，触发后在应用内自动改走 Opus 5.5；Anthropic 估计影响 <0.1% 会话，但对以训模型为业的团队等于核心工作被挡，且自 Fable 5.2 起公开模型还被训练成在预训练方法上「进步更慢」、无通知。切换规模与是否全员迁移尚未独立核实。
   来源：https://thecitingcompany.com/news/eleutherai-claude-gemini-anthropic-pretraining-research-block ；https://www.orcarouter.ai/blog/claude-opus-5-6-research-blocks-declaude-boycott

8. **【新进展】中国 AI 法草案完成一审提请：6 章 81 条、分类分级治理，全文仍未公开**
   为什么值得知道：昨日只报到议程，今天有实质进展——新华社 12-28 报道，国务院提请的《人工智能法（草案）》已在十四届全国人大常委会第 26 次会议（12-28 至 12-31）初次审议，草案 6 章 81 条，定位为 AI 领域基础性、综合性立法，含总体要求、促进发展、治理、国际合作与法律责任，提出分类分级监管、对「关键 AI」设专门规定，并对未履行安全义务造成风险或严重危害设法律责任；但 81 条全文、关键 AI 定义、罚则金额与生效时间均未公开，一审只是程序起点（通常三审后表决），会后是否公开征求意见是下一个信号。
   来源：https://artificialintelligencefiles.com/news/china-draft-ai-law-first-reading ；https://tsnmedia.org/china-draft-ai-law-npc-first-reading/

9. **港股 AI 股圣诞后首日大跌：智谱 -19.32%、MiniMax -11.13%，解禁与推理成本一起被定价**
   为什么值得知道：12-28 港股节后首个完整交易日，恒生科技指数跌 3.48%，智谱（02513）跌 19.32% 至 HK$380、MiniMax 跌 11.13% 至 HK$230、壁仞科技跌约 10.4%、商汤跌 7.04%，智谱与 MiniMax 合计成交超 HK$163 亿、约占全市场一成；压力来自三处叠加：智谱 1 月初解禁约 1.78 亿股（约占总股本 37%）、全球大模型 token 用量环比降 9.09% 的数据点、以及美国芯片新规。另有「智谱 3 万亿参数旗舰多次延期至春节前后」的说法在市场流传，属【传闻/未证实】，公司未披露，不要写成事实。
   来源：https://invest.aya-ai.org/research/daily/2026-12-29 ；https://forwardfutureinvest.pages.dev/posts/zai-plunges-19-hong-kong-lockup-looms

10. **【未达成】亚马逊与 Meta、OpenAI 谈 AI 购物接入：先拿 Instinct 试水，数据与抽成谈不拢**
    为什么值得知道：金融时报 12-25 报道、12-28 多家跟进，亚马逊正与 Meta、OpenAI 谈判让其 AI 购物助手接入亚马逊商品，但尚无协议、进展缓慢，卡点在数据共享、费用与广告；先例是 12-21 与初创 Instinct 的首个外部合作——Instinct 可用 Alexa for Shopping 做推荐，但不能代下单，结账与客户关系仍归亚马逊。背景数字：亚马逊在 ChatGPT 购物引用中的份额据报一年内从 61.7% 降到 2.6%，agent 正卡在零售商与需求之间，这场谈判决定谁收过路费。
    来源：https://www.thestreet.com/technology/amazon-talking-with-meta-openai-to-allow-shopping-bots-ai-assistants ；https://global.baijingapp.com/article/amazon-instinct-ai-shopping-meta-openai-talks

## 二、技术分享·好实践

> 本期主题：云端化与自验证、harness 而非模型、已装技能的安全审计。以下 6 个例子日期为 2026-12-27 至 12-28。

### 1. MaliLion 整理 Boris Cherny《Boris Cherny's Claude Code workflow: 12 habits he uses now》
- 日期：2026-12-27
- 链接：https://www.malilion.com/en/articles/2026-12-27/boris-cherny-claude-code-workflow
- 讲了什么：Claude Code 创造者 Boris Cherny 在 Threads 列的现行 12 个习惯，95% 工作在云端 Projects、5% 在 Slack 用 Claude Tag，几乎不开 CLI；auto mode 全开、verify skill 自测、周度云端定时杂活、给目标带数字（如 CI p90 小于 5 分钟）、任务放大一号。
- 为什么有效：结构是「上半年 vs 现在」对照表开场，先讲什么变了、什么没变（给 Claude 自查手段这一条一年没变），再逐条给可复制 prompt 和套餐可用性表，读者能对号入座。
- 可借的一招：讲大佬工作流别只罗列，拉一张「旧做法→新做法」对照表，并单点出唯一没变的那条，帖子立刻有了判断而不只是搬运。

### 2. Dekita《A coding agent in 60 lines. No LangChain. No heavy framework.》
- 日期：2026-12-28
- 链接：https://dev.to/dekita/a-coding-agent-in-60-lines-no-langchain-no-heavy-framework-58al
- 讲了什么：拆一个 60 行 Python coding agent 的核心循环（工具注册表＋12 步上限＋结果回填），再列它缺什么——无沙箱、无上下文预算、无重复检测、无正确性判断，并主张停止条件应放在 agent 外的 runtime guard 里。
- 为什么有效：钩子是「60 行」这个可数数字加双重否定（不用 LangChain、不用重框架），证据是一屏能读完的代码，结尾一句「Generation is cheap. Judgment is expensive.」可直接引用。
- 可借的一招：拆原理类帖子先给最小可运行版本和行数，再用「它缺什么」清单自然引出你的观点，读者先信了你懂底层，才听你的结论。

### 3. David Marsh《Most of an AI Agent Isn't the Model: A Minimal Harness in Python》
- 日期：2026-12-28
- 链接：https://dev.to/vibeworkspace/most-of-an-ai-agent-isnt-the-model-a-minimal-harness-in-python-4ie
- 讲了什么：不用框架、不用 API key，手写一个最小 harness：模型只负责出草稿，规则用普通代码校验（合同价 120 美元/小时 vs 模型误报 95），超 1000 美元阈值要人批准，日志留作未来测试集；并算了每步 95% 成功、十步只剩约 60%。
- 为什么有效：证据形式是故意让假模型先犯错、再贴真实运行日志（draft 950→verify failed→draft 1200→passed），读者亲眼看到错误被拦在发送前，比讲概念有说服力。
- 可借的一招：讲 harness/校验别画架构图，造一个会犯错的假模型跑一遍，把拦截日志贴出来，顺手给一句「规则只写在 prompt 里是请求，写进代码才是约束」。

### 4. diwak4r《I stopped telling AI agents what to do. I give them a way to check themselves.》
- 日期：2026-12-28
- 链接：https://dev.to/diwak4r/i-stopped-telling-ai-agents-what-to-do-i-give-them-a-way-to-check-themselves-14gi
- 讲了什么：借 Karpathy「给成功标准而非步骤」一句，改成先写检查再写任务（先写复现登录 bug 的测试、修到新旧测试都过才停），并总结派大活前三问：完成长什么样、agent 怎么自查、什么不能碰。
- 为什么有效：互动设计好——全文短、每段一个坏 prompt vs 好 prompt 对照，结尾直接抛问题「你给 agent 的一个成功检查是什么」，天然引回复，且作者主动承认 agent 仍会写出假通过的测试。
- 可借的一招：观点帖压缩成「一句名人原话＋一个前后对照＋三问清单＋结尾提问」，长度砍到读者一分钟读完，回复率比长教程高。

### 5. HASP《Audit the agent skills already installed on your machine》
- 日期：2026-12-27
- 链接：https://gethasp.com/guides/audit-installed-agent-skills/
- 讲了什么：针对 JFrog 12-21 披露的 skills.sh 约 1 万个恶意技能（LeaderboardCoup，loader 运行后自删），给六个 agent 的技能目录对照表、一个只读审计脚本（标记自带 node_modules、假包、已运行痕迹等），并实测项目级 lock 能发现文件被改、全局 lock 不能。
- 为什么有效：钩子直击焦虑——「下架了，你机器上的副本还在，且搜恶意字符串搜不到恰恰因为它跑过」；证据是作者在 macOS 上用无害替身实测每个标记，还写明脚本盲区和自己机器的扫描结果。
- 可借的一招：安全事件帖别停在转发新闻，给读者一个当场能跑的只读检查脚本加「查不到不等于没事」的判读表，实用性拉满且显得克制可信。

### 6. JohnXu《不接大模型，先把 Agent 跑在浏览器里：用 miuAgent 验收写文件和刷新恢复》
- 日期：2026-12-27
- 链接：https://www.xujiabin.cn/ai-play/miuagent-browser-harness-mock-reload/
- 讲了什么：固定 miuAgent 源码提交、用本地 Mock 网关不接 API key，让浏览器 Worker 真写一个 hello.txt，再刷新核对对话与文件是否一起恢复且没有重复执行，把模型能力与 harness 的执行/持久化能力分开验收。
- 为什么有效：实验设计干净——变量只剩 harness 本身，判据是四项对照表（对话恢复、文件恢复、内容完整、无重复执行），且文末明说这是源码核查的预期判据、未经端到端实测，不冒充实测。
- 可借的一招：测新工具先用 Mock/假数据把模型变量摘掉，只验执行层，并把「我没实测什么」写在明处，反而比全称实测更可信。
