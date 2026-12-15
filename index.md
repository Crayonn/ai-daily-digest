---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-15（本期） · [2026-12-14](digests/2026-12-14.html) · [2026-12-13](digests/2026-12-13.html) · [2026-12-12](digests/2026-12-12.html) · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-15

本期以 12 月 14 日动态为主。主线：DeepSeek 同名同价换芯、Google 消费版 Gemini agent 第三次重做上线、Claude 一句话生成手机小组件；另一边 Copilot 下线 6 个模型、Anthropic 今日迎首批限售解禁。

## 一、AI 资讯

**1. DeepSeek 同名同价换芯：V4.1-Flash-1214 上线，API 名和价格都不变**

12 月 14 日 DeepSeek 把网页、App 与 API 背后的模型换成 1214 版，调用名仍是 `deepseek-flash`、价格不变（闲时输入未命中缓存 $0.15/百万 token、输出 $0.60，高峰翻倍），新增并行工具调用、强化电脑操作，官方自报 Terminal-Bench 4.1 从 39.2 升到 61.1（Claude Code harness 下测、未经独立复测）。权重方面多家报道称 MIT 开源到 Hugging Face/ModelScope，但也有报道指出 14 日 changelog 本身未提权重，引用时需留意这一出入。

为什么值得知道：同名换芯意味着现有流程不改代码就会换行为，值得先重跑回归集再谈涨幅。

来源：[BitsMinds](https://www.bitsminds.com/news/deepseek-v4-1-flash-1214-parallel-tool-calls)、[DEV](https://dev.to/paullovelace/deepseek-v41-flash-1214-is-live-at-the-same-price-terminal-bench-jumps-to-611-3cb9)

**2. Google 消费版 Gemini agent 改版上线：能打电话、购物、读邮箱日历，先在美加澳韩免费推出**

12 月 14 日 Google 把此前 Spark/Tasks 收进 Gemini 的独立 Agent 标签页，单个持续对话里可代打商家电话询价预约、盯价并用 Google Pay 下单（支付与打电话首发仅限美国）、经 Password Manager 登录第三方网站，并主动汇总 Gmail/Calendar/Drive 信息；在美国、加拿大、澳大利亚、韩国免费推出，明年初扩更多国家，Gemini Live 同步扩到 70 多种语言。

为什么值得知道：这是 Google 七个月内第三次重做消费 agent，生态入口（邮箱、支付、密码）是它和对手拉开差距的牌，在美国可直接实测打电话与购物两项。

来源：[Longbridge](https://longbridge.com/en/news/308702453)、[StockAnalysis](https://stockanalysis.com/news/google-gemini-agent-shops-calls-businesses/)

**3. Claude 能一句话生成手机主屏小组件，Pro/Max/Ultra 先行 beta**

12 月 14 日 Anthropic 开放 Claude 生成 iPhone/iPad/Android 主屏小组件（beta，Pro、Max、Ultra），描述需求即可生成会议卡、倒计时清单、订单列表等，App 关闭时每 15–60 分钟刷新一次；生成与每次刷新请求都计入套餐用量，Android 每组件每天最多请求 Claude 30 次，暂不能分享、多数金融健康类连接器不可用。

为什么值得知道：实测时最值得验的是常驻刷新到底吃多少额度——功能免费不等于运行免费。

来源：[Engadget](https://www.engadget.com/2345940/claude-can-build-widgets-for-ios-and-android-devices/)、[Neowin](https://www.neowin.net/news/you-can-now-ask-claude-to-build-widgets-for-your-phones-home-screen/)

**4. Anthropic 企业版同日两更新：Auto 自动选模型 beta、Plugins API 正式 GA**

12 月 14 日 Claude Enterprise 上线 Auto 模型路由 beta，管理员开启后按每段新对话的首条消息自动在 Haiku 5.5、Sonnet 5.5、Opus 5.5 间选模型与努力等级，路由本身免费、按所选模型计费，官方称测试中大致成本中性；同日 Plugins API 出 beta 正式 GA，企业可从自有流水线发布、钉版本、控制插件可见范围，但去掉 beta header 后 `content_scan.reason` 值由连字符改下划线，硬编码比对的代码会 break。

为什么值得知道：两条都指向同一件事——企业版在把选模型、管插件收进管理员手里；升级 Plugins API 前先改那处字符串比对。

来源：[AI Tech News](https://aitechnews.digital/story/anthropic-s-new-auto-router-picks-the-claude-model-for-each-work-chat-8208bc078d01/)、[Claude 平台发布说明](https://platform.claude.com/docs/en/release-notes/overview)

**5. GitHub Copilot 12 月 14 日下线 6 个模型，Kimi K3 暂无替代**

按 GitHub 11 月 13 日 changelog 的预告，Claude Fable 5、Claude Haiku 4.5、Gemini 3.8 Flash、Gemini 4 Argon、Grok 4.6、Kimi K3 于 12 月 14 日从 Copilot 全部入口退役；五个有指定替代（Fable 5.2、Haiku 5.5、Gemini 4 Hydrogen、Gemini 4 Carbon、Grok 4.7），Kimi K3 替代仍为「待公布」，个人年付订阅者例外保留 Haiku 4.5。

为什么值得知道：钉了旧模型名的工作流今天起会直接失效，尤其 Kimi K3 是断供不是降级，值得 grep 一遍自己的配置。

来源：[AIDose](https://www.aidose.in/news/github-copilot-retires-six-models-december-14-2026)、[AI Tools Briefly](https://aitoolsbriefly.substack.com/p/six-ai-models-leave-github-copilot)

**6. 韩国「AI for All」今晨 10 点（韩国时间）免费开放：SKT、KT、Kakao 三家国产 agent 全民可用**

韩国科学技术信息通信部 12 月 14 日发布、12 月 15 日 10:00 起免费开放三套政府背书的 agent 服务（SK Telecom、KT、Kakao，均用国产模型），入口覆盖电话、短信、KakaoTalk、电视与 App，能办证、订 KTX 车票、查福利等，12 月 15–30 日同步跑公众测试；2027 年预算约 2,500 亿韩元、其中约 1,700 亿投算力。官方「接近付费外国服务 90%」的说法未给出对照模型与测法，不宜当事实引用。

为什么值得知道：这是国家打包国产模型做公共服务的完整样本，入口先行、模型国产、测试期收集准确性与偏见反馈。

来源：[转载 Reuters 12 月 14 日稿](https://wtbx.com/2026/12/13/south-korea-to-launch-free-homegrown-ai-service-in-challenge-to-foreign-rivals/)、[TSN Media](https://tsnmedia.org/korea-ai-for-all-agents/)

**7. 美国参议院两条 AI 立法线同日浮出：拟授权商务部暂停高风险模型发布、拟全面禁止 AI 芯片技术流向中国（均为草案/拟提出，未成法）**

12 月 14 日 Semafor 报道参议员 Jim Banks 与 Andy Kim 正起草法案，拟让商务部审查大型 AI 开发商并在狭窄情形下发临时停止令、暂停高风险模型发布，框架与 Anthropic 10 月在国会游说的方案相近，法案文本尚未公布；同日 CBS 报道参议员 Josh Hawley 拟提出「No AI Chips to China Act」，拟禁止 AI 知识产权与技术出口/转移至中国、禁止美企在华做 AI 研究与投资中国 AI。12 月 17 日商务部长 Lutnick 还要就出口管制监督到参议院作证。

为什么值得知道：两条都还停在草案阶段，但方向一致——模型发布与芯片出口同时收紧。

来源：[Reason](https://reason.com/2026/12/14/senators-want-the-commerce-department-to-decide-which-ai-models-get-released/)、[IgniteItAI 12 月 14 日简报](https://igniteitai.com/daily-prompt-december-14-2026/)

**8. Anthropic 今日迎首批限售解禁（最多 3.03 亿股），12 月 21 日进纳斯达克 100**

12 月 14 日承销 Anthropic 11 月 IPO 的银行结束静默期、首发研报，股价承压；12 月 15 日最多 3.03 亿股（约占流通盘 25%、估值约 350–370 亿美元，不同来源口径略有出入）解禁可售，后续还有分阶段解禁至 2027 年 11 月；同时 Anthropic 将于 12 月 21 日纳入纳斯达克 100 指数。

为什么值得知道：解禁抛压与指数被动买盘一周内对撞，是这家公司上市后第一个真实定价考验。

来源：[IgniteItAI 12 月 14 日简报](https://igniteitai.com/daily-prompt-december-14-2026/)、[StockNow 转 Newsquawk](https://stocknow.ai/en/breaking-news/f3xld2g3q53mts6xeqyil0ue/newsquawk-daily-us-equity-opening-news-anthropic-falls-ahead-of-post-ipo-lockup)

**9. Mistral 与摩洛哥开源实时阿拉伯语语音模型 Voxtral Mini 4B Realtime Arabic（Apache 2.0）**

Mistral 与摩洛哥数字转型部 12 月 13–14 日公开 Voxtral Mini 4B Realtime Arabic，4.4B 参数流式语音转文字，覆盖摩洛哥达里贾语、现代标准阿拉伯语与 14 种方言，Apache 2.0 权重上 Hugging Face，可用 vLLM 或 Transformers 运行，官方模型卡自报七个阿拉伯语基准平均字符错误率 8.82%（480ms 延迟），尚无独立复测。

为什么值得知道：这是主权 AI 合作落到可下载权重的又一例，价值在方言覆盖与可本地部署，不在跑分本身。

来源：[The Nomad Creator](https://thenomadcreator.com/posts/ai-news-dec-14-2026/)、[Cortex](https://cortex.sa/blog/mistral-morocco-open-arabic-realtime-speech-model-voxtral-darija?lang=en)

## 二、技术分享·好实践

**1. Anthropic 说 Claude Code 砍掉 80% 系统提示词，作者实测四版只有 65–79%**

讲了什么：针对 Anthropic 12 月 8 日《Unhobbling agent harnesses》里「Claude Code 为 Opus 5/Fable 5 删掉 80% 以上系统提示词、编码评测无可测损失」的说法，作者用本地 mock server 录下四个版本实际发出的新旧提示词逐模型对比，实测当前版 Opus 5.5 约砍 75%、Fable 5.2 约 65%，9 月曾接近 79%。

为什么有效：证据形式——不转述官方数字，而是把可复现的测量方法与逐版本字符数表格一起摆出来，读者能自己验。

可以直接借的一招：引用大厂热帖时先做一个小复测再发帖，正文只放「官方说 X，我实测 Y，方法一句话」，链接放第一条自回复；数字对不上本身就是钩子。

链接：https://sysnote.net/news/anthropic-says-claude-code-cut-over-80-of-its-system-prompt-across-four-releases

**2. Two AI Agents, One Repo：Codex 与 Claude Code 同仓协作的规则**

讲了什么：作者 12 月 13 日分享双 agent 同一仓库不打架的实操规则：AGENTS.md 作唯一规则源、CLAUDE.md 只一行导入它；每任务先 git status；一个 checkout 同时只许一个 agent 写、并行用 worktree；未完工留 NOTES.md；「done」定义成一串可跑命令；不要让 agent 审自己的活，换另一个审。

为什么有效：结构——每条规则都配踩过的坑 + 可直接抄的原句/命令，读者收藏的理由是能整段复制进自己的 AGENTS.md。

可以直接借的一招：发帖时给一段可复制的规则原文（如「Start with git status，未提交改动可能是另一个 agent 的，不要 revert」），比讲道理更容易被收藏转发。

链接：https://medium.com/@arunsivan18.8/two-ai-agents-one-repo-what-i-learned-using-codex-and-claude-code-together-6566ea10a3f1

**3. 12 Rules for Working With a Coding Agent**

讲了什么：按任务流程顺序排的 12 条编码 agent 使用规则：先 plan 再写代码、任务切到约一小时/几百行、给 agent 一个能 pass/fail 的检查、保留短记忆文件；每条都引 OpenAI Codex 与 Claude Code 官方文档原话并标注出处与查阅日期（2026-12-05）。

为什么有效：钩子+证据——标题用数字清单降低阅读门槛，正文每条先给一句可执行动作、再用官方文档原话背书。

可以直接借的一招：做清单帖时每条只留「动作句 + 一句官方/实测证据」，并在帖尾标来源查阅日期。

链接：https://medium.com/@Micheal-Lanham/12-rules-for-working-with-a-coding-agent-b878dba170b6

**4. Vercel《The State of Production AI in 2026》：agent 已占 AI Gateway 近九成花费**

讲了什么：Vercel 用自家 AI Gateway 生产数据做年度复盘：2026 年 11 月 agent 估计占平台约 89% 花费、约三分之二请求；能明确识别为 agent 的请求约八分之一、花费约三成。

为什么有效：证据形式——不用问卷和预测，只用自家平台的真实账单数据，且主动区分「可识别 agent」与「估计总量」两个口径。

可以直接借的一招：发数据帖时把实测口径和估计口径分开写清，标题用估计值抓眼、正文第一句交代口径。

链接：https://vercel.com/blog/the-state-of-production-ai-in-2026

**5. Simon Willison：shot-scraper video，让 agent 自己录演示视频证明干了活**

讲了什么：12 月 13 日介绍 shot-scraper 的 video 命令：用 YAML 描述浏览器操作步骤并录成视频，格式专门设计成 agent 读完 --help 就能自己写脚本，从而让编码 agent 交付可看的演示而不只是文字汇报。

为什么有效：证据设计——把「agent 说做完了」变成「agent 交一段录像 + 一份可复跑的 YAML」，演示本身就是证据。

可以直接借的一招：以后实测工具更新，结尾附一段 agent 自己录的操作视频或可复跑脚本，比截图和文字描述更能证明真跑过。

链接：https://simonwillison.net/2026/Dec/13/shot-scraper-video/

**6. AI Agent Skills vs MCP：从聊天机器人到可复用工作流**

讲了什么：12 月 13 日的实操指南（14 日补了选型标准、示例 Skill 文件与失败修复节），用官方文档区分 Prompt/Skill/MCP 三层职责：prompt 是订单、skill 是菜谱、MCP 是够到设备和食材的通道；并以「每周支持工单分诊」为例走完完整流程。

为什么有效：结构——先用一个生活类比把三个易混概念切开，再给对照表和一个完整 worked example。

可以直接借的一招：解释新概念帖先给一句类比定性、再给一张三列对照表（干什么/例子/不保证什么），最后一句落到「你这种情况先做哪个」。

链接：https://upkeep.blog/post/ai-agent-skills-mcp-practical-guide

**7. Claude Code 与 OpenAI Codex 选哪个？双持工作流与共享额度算账**

讲了什么：12 月 14 日核验的中文对比长文：先给选型结论（高频交互/前端重构选 Claude Code，后台长跑大重构/只花 20 美元选 Codex），再拆 harness 与模型、12 月共享额度池的真实账本（Plus 20 美元、Astra 给 Plus/Pro/Business 3 倍配额等），并写明核验日期与一手官方文档来源。

为什么有效：钩子——开头不铺垫、直接给「选哪个」的结论和适用人群，再用价格/额度算账支撑。

可以直接借的一招：工具对比帖第一句就给结论和人群划分（谁选 A、谁选 B），细节和算账放后面。

链接：https://leedu.ac.cn/article/claude-code-vs-codex-astra-opus-comparison-guide/
