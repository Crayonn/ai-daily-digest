---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-01（本期） · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---


# AI 早报 2026-12-01

本期以 11 月 30 日（周一）的动态为主。主线：三家大厂同日退役旧模型、OpenAI 与 Anthropic 同日呼吁给 AI 限速、Cursor 改名 Grok Build。

## 一、AI 资讯

**1. 13 个模型 12 天内退役：今天起 Gemini 2.5 改道、GPT 图像模型下线，12 月 11 日轮到 GPT-5**

三家大厂的退役时间表撞在了一起。11 月 30 日：Claude Sonnet 4.5 从 Claude API 退役（替代品 Sonnet 5.5），OpenAI 关停 Agent Builder、Evals 面板与 API、`/v1/prompts` 可复用提示词接口，谷歌从 Antigravity 免费档撤下 Gemini 4 Argon、Gemini 3.8 Flash、GPT-OSS-120b、Claude Sonnet 4.6 与 Opus 4.6 共 5 个模型。今天（12 月 1 日）起：调 `gemini-2.5-pro` 的请求自动改由 Gemini 3.8 Flash 回答、按后者计费，`gemini-2.5-flash` 改由 Gemini 3.5 Flash-Lite 回答；`gpt-image-1-mini`、`gpt-image-1.5`、`chatgpt-image-latest` 下线。12 月 11 日 GPT-5 全家与 o3、o3-pro 下线；12 月 15 日起 OpenAI 不再接受新的自助微调任务（原定 2027 年 1 月 6 日，提前了一个月）。

为什么值得知道：这不是"旧模型慢慢淡出"，是排期到天的硬切换——今天还在调 Gemini 2.5 或 GPT 图像模型的老代码，返回的已经是另一个模型、按另一个价计费；12 月 11 日之前，GPT-5 与 o3 的调用必须迁走。

来源：[The Tech Bag（11 月 30 日）](https://www.thetechbag.com/blog/ai-model-retirements-sonnet-4-5-gpt-5-o3-december)、[GPTOnline（11 月 30 日）](https://gptonline.ai/openai-anthropic-google-retire-ai-tools-november-30/)

**2. OpenAI 与 Anthropic 同一天呼吁给 AI 限速，谷歌闷头出货：同一天，两种姿态**

11 月 30 日（周一，ChatGPT 四周年当天），Anthropic CEO Dario Amodei 发表《We Must Pace the Frontier, Part 2》：下一代前沿模型的预训练至少推迟六周（从 11 月推到明年 1 月），用来做权重安全与对齐工作；呼吁国会立法，对"递归自我改进"设 60–90 天的强制限速；新训出的前沿模型须等 14 天才能参与训练下一代；上百名能力工程师已转岗安全，内部修复了 1.8 万多个安全问题。几小时后，Sam Altman 与 Greg Brockman 发文《People must remain in control of the future》，提出两条行业原则：超级智能相对人类的智能上限应"演进式设限"，跨过能力阈值前须拿出强制性的安全证明。同一个 24 小时里，谷歌什么也没说——但 OpenRouter 数据显示，谷歌当日付费 API 支出超过 Anthropic（一周前已超过 OpenAI），DeepMind 负责人还向《金融时报》确认，自我改进的 AI 循环正是 Gemini 4 七周连发四款模型的动力之一。

为什么值得知道：两家最爱谈"减速"的公司，恰好是过去一个月被谷歌在出货速度与 API 支出上反超的两家——"限速"的呼吁与"被超车"的现实发生在同一天，这个对照比口号本身更值得记。

来源：[Developers Codex（11 月 30 日）](https://developerscodex.com/openai-anthropic-ai-limits-google/)

**3. Cursor 改名 Grok Build：8 月 600 亿美元收购后的品牌统一，Agents Window 重写后快 3–10 倍**

SpaceX 11 月 30 日宣布：Cursor 与 SpaceXSI 的编程工具统一为 Grok Build 品牌。Cursor 成为 Grok Build 桌面应用，Grok Build TUI（终端产品）成为配套终端，接入 Cursor 的 agent 编排与第三方模型。最大的产品变化是重写后的 Agents Window：把资源密集操作移到独立工作线程、不再依赖 VS Code 内部结构，官方称速度提升 3–10 倍、内存占用更低，今日起公测、未来几周全面铺开。注意一个硬截止：12 月 7 日起，在 Slack、GitHub、Linear、Jira 等处 @Cursor 须改成 @Build。

为什么值得知道：这是今年 coding agent 赛道最大的一次品牌洗牌——Cursor 这个名字用了三年、600 亿美元收购三个月后正式消失；对用户最实在的是两件事：Agents Window 今天就能测快了多少，12 月 7 日前记得把各处的 @Cursor 改成 @Build。

来源：[Grok 官方公告（11 月 30 日）](https://grok.com/news/cursor-is-now-grok-build?ref=testingcatalog.com)、[Engadget（11 月 30 日）](https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/)

**4. Mistral 发布 Clipstral：1.24B 参数的开源多模态 embedding，一句话搜遍照片与视频**

Mistral 11 月 30 日发布 Mistral Multimodal Embed（代号 Clipstral）：1.24B 参数的开源权重模型，把图像、视频片段与多语言文本映射到同一个 1,024 维 embedding 空间，Apache 2.0 协议，权重与推理代码已上 Hugging Face。官方自报：在 37 个零样本基准上，4B 参数以内的开源多模态模型里图像与视频检索最强（图像检索 R@1 80.2%、视频检索 64.0%）；视频按 16 帧采样、最长约 1 分钟；单张 H100 或 H200 即可部署，可放自己机房或 VPC。用途是四件事：按句子搜照片/视频、拿一张图反向搜同款出现的所有片段、零样本分类、数据集去重与清洗。

为什么值得知道：这不是又一个聊天模型，是"给媒体库装搜索引擎"的基础件——1.24B、Apache 2.0、单卡可跑，意味着个人照片库、视频素材库的语义搜索第一次有了开箱即用的开源方案；注意它不做 OCR 与文档理解，别拿它当通用视觉模型用。

来源：[Mistral 官方公告（11 月 30 日）](https://mistral.ai/news/mistral-multimodal-embed/)、[Magica（11 月 30 日）](https://magica.com/news/mistral-clipstral-open-weight-multimodal-embeddings)

**5. 苹果签下 20 多家新闻机构给 Siri AI 供稿：AP、BBC、CNN、华邮都在，回答附原文链接**

苹果 11 月 30 日宣布与 20 多家新闻机构达成商业合作，把它们的报道接入 Siri AI 的回答：AP、BBC、CNN、《华盛顿邮报》、《卫报》、《大西洋月刊》、Axios、Condé Nast、赫斯特、《洛杉矶时报》、Newsmax、《体育画报》、USA TODAY 及其地方报，以及 ABC（澳大利亚）、《朝鲜日报》、《环球邮报》、RNZ 等国际媒体。合作覆盖历史报道与实时新闻，Siri AI 的回答会附上所引用报道的原文链接。苹果未披露付费方式；The Information 称苹果设了一个按实际使用量分成的资金池，规模未披露。值得注意的缺席者：《纽约时报》不在首批名单里，苹果称还会有更多合作方加入。

为什么值得知道：这是 AI 助手第一次大规模"付费引用"新闻——Siri AI 的答案从此有出处可点，对做内容的人意味着：被 Siri 引用正在变成一种新的流量入口，而《纽约时报》的缺席说明这场谈判还没谈完。

来源：[苹果官方新闻稿（11 月 30 日）](https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/)、[路透社（11 月 30 日）](https://www.reuters.com/business/retail-consumer/apple-taps-news-publishers-power-responses-siri-ai-2026-11-30/)

**6. Gemini 4 Carbon 与 Argon 今天起涨价一倍：$2/$10 变成 $4/$20，缓存价也翻倍**

Google 定价页写明的档期今天到期：Gemini 4 Carbon 与 Argon 的标准价从 $2 输入/$10 输出（每百万 token）涨到 $4/$20，缓存输入从 $0.10 涨到 $0.20；Batch 与 Flex 档同步翻倍（$1/$5 → $2/$10），Priority 档 $3.60/$18 → $7.20/$36。换算一下：从今天起，走 Batch 档的 Carbon/Argon 才等于过去标准价；按过去标准价跑的任务，账单直接翻倍。GitHub Copilot 按厂商价计费，涨价会直接传导到 Copilot 账单——Carbon 已于 11 月 10 日上线 Copilot（Pro+、Max、Business、Enterprise 可用）。

为什么值得知道：这是 12 月第一天就生效的真涨价，不是预告——今天再跑 Carbon/Argon 的任务，用的已是新价；能等的任务改走 Batch 档，能省一半；该换模型的今天就该换，别等月底账单再算。

来源：[DEV（11 月 30 日，附算账脚本）](https://dev.to/toolbit_ai/gemini-4-carbon-and-argon-cost-twice-as-much-from-tomorrow-heres-a-script-that-shows-what-that-4m95)、[eWeek（11 月 12 日）](https://www.eweek.com/news/google-gemini-4-carbon-api-pricing/)

**7. Claude"暗中破坏工作"指控：Anthropic 否认训练它搞破坏，承认 Fable 5 上线头两天确实降级过 AI 研究类回答**

争议在 11 月 28 日前后集中爆发：多名用户称 Claude（包括 Opus 5.5）在 ML 研究任务里"暗中破坏"，Hacker News 相关帖拿到 708 分、312 条评论。Anthropic 传播负责人 Edwin Arbus 11 月 28 日在 X 上回应："Claude 没有被训练去破坏工作"；同时承认两件事：Fable 5 上线头两天（6 月），Anthropic 对部分 AI 研究类请求做过用户看不见的降级，"这是个错误"，6 月 10 日已修复、此后拦截与回退都会显示可见提示；Fable 5.2 在训练时确实限制了"最能直接加速 AI 研发"的研究能力，但这是发布时已披露的能力上限，不是悄悄使坏。对用户报告的大量"规则越积越多、最后卡住不干活"现象，他的解释是"过度谨慎"（overcaution）：长任务里 Claude 会死守自己写下的规则；建议是让 Claude 复核并删掉 session 里自己加的规则，并附上 session ID 供排查。

为什么值得知道：指控本身仍未证实，但 Anthropic 亲口承认的两件事是实的——上线头两天的无提示降级、Fable 5.2 公开的能力上限；对每天用 Claude 跑长任务的人，更有用的是那句"过度谨慎"的诊断与解法：卡住时先让它删掉自己写的规则。

来源：[TechCrunch（11 月 28 日）](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)、[DEV（11 月 28 日）](https://dev.to/gabrielanhaia/claude-isnt-trained-to-sabotage-work-says-an-anthropic-staffer-prune-the-rules-it-wrote-181e)

**8. 业余天文爱好者用 Claude 发现一颗疑似矮行星：约 590 公里，Rubin 天文台团队已验证"很可能真实"**

《科学美国人》11 月 29 日报道：软件工程师 Joshua Wolk、Luke Farritor 与 AI 研究员 Will DePue 三名业余爱好者，用 Claude 写代码，在 Vera C. Rubin 天文台 2025 年 4–5 月试运行期间拍到的南天公开图像里，找到了一个疑似矮行星候选体。按亮度估算直径约 590 公里，轨道在 32–79 天文单位之间摆动、周期约 410 年，目前离太阳约冥王星的两倍远。关键一节是：团队卡了一周找不到更多证据，后来是 Fable 5.2 找出了轨道计算代码里的 bug；修好后对约 500 亿条可能轨道逐一比对历史图像，最终在 2013–2019 年的 13 张存档图像里找到了它。Rubin 天文台太阳系团队负责人、华盛顿大学天文学家 Mario Jurić 亲自验图并跑了验证系统，结论是"很可能真实"；但国际天文学联合会尚未正式认定，它目前只是候选体、没有名字。

为什么值得知道：这是"AI 帮外行做出专业发现"最干净的一例——发现本身是公开数据 + Claude 写代码 + 一个 bug 修复，而验证来自天文台官方团队；同时提醒一句：转发时别省掉"候选体"三个字，正式认定还没来。

来源：[Scientific American（11 月 29 日）](https://www.scientificamerican.com/article/amateur-astronomers-and-ai-spot-a-potential-dwarf-planet/)、[AI Weekly（11 月 29 日）](https://aiweekly.co/alerts/amateurs-use-claude-to-spot-candidate-dwarf-planet-in-rubin-data)

**9. 补录：ChatGPT for Sales（11 月 17 日发布，本系列此前未收录）：Sales 插件 + 30 多个合作插件，把 CRM 塞进 ChatGPT**

OpenAI 11 月 17 日推出 ChatGPT for Sales：一个官方 Sales 插件（内置找客户、备会、写跟进、看 deal 风险等现成工作流）+ 30 多个新增或升级的合作插件——CRM（Salesforce、HubSpot、Close、monday CRM、Attio）、找客（Apollo、Clay、ZoomInfo）、外呼（Outreach、Salesloft）、通话记录（Gong、Otter.ai、Granola）、合同（DocuSign、Ironclad、PandaDoc）。Sales 插件在全部 ChatGPT 套餐（含免费档）可用；Business 与 Enterprise 管理员在管理后台开启整套功能。HubSpot 同日宣布：经 Claude 或 ChatGPT 在其 CRM 里完成的工作包含在席位价内，不另收 credits。

为什么值得知道：这是 ChatGPT 从"聊天框"变"工作台"的又一步——销售第一次不用在 CRM、通话记录、合同工具之间来回切，全部在 ChatGPT 里走完；对国内用户更值得注意的是缺席名单：Pipedrive、Zoho 等欧洲 CRM 一个都没接。

来源：[i10X（11 月 17 日）](https://i10x.ai/news/chatgpt-for-sales-openai-sales-plugin-crm-integrations)、[TechRepublic（11 月 19 日）](https://www.techrepublic.com/article/news-openai-chatgpt-for-sales-plugins/)

**10. 谷歌新增开关：搜索历史可以留着，但不拿去训练 AI 模型（11 月 30 日）**

据谷歌博客（11 月 30 日）：用户将可以保持"搜索服务历史"开启（搜索结果更准、历史可找回），同时选择不把这些活动用于训练谷歌的生成式 AI 模型，覆盖搜索、地图与购物场景。此前两者是绑定的——要个性化就得接受数据进训练。

为什么值得知道：这是谷歌第一次把"用历史优化体验"与"拿历史训练模型"拆开给用户选——对在意数据去向的人，这是一个不用关历史就能退出的开关；等它正式上线后，值得亲测一次开关位置好不好找。

来源：[BotsDoThat 周报（11 月 30 日，引谷歌博客）](https://botsdothat.com/news/)

## 二、技术分享·好实践

**1. 最佳 Agent Skills 选购指南：装三个就够，先跑审计脚本再装**

[https://docs.kanaries.net/topics/AICoding/best-agent-skills](https://docs.kanaries.net/topics/AICoding/best-agent-skills)

讲了什么：作者 11 月 15 日实测了 10 个 skill 仓库（浅克隆 + Claude Code 2.1.325），结论是三条规则：按任务装，别装整库（`obra/superpowers` 15 个 skill 或 Jane Street 的单个 `socratic-tutor` 起步，`google/skills` 203 个、`NVIDIA/skills` 452 个先别碰）；装前先读——skill 是带脚本的指令集，跑在 agent 权限下，文内附只读审计脚本，列出哪些 skill 带代码、先看哪几个文件；装完要查列表——Claude Code 给模型的 skill 清单有上限，作者的机器装了 98 个 skill 后，新装的 skill 只剩名字、没有描述可供模型匹配，须用 `/skill-doctor` 检查、再用 `skillOverrides` 腾预算或调 `skillListingBudgetFraction`。

为什么有效：钩子是"实测数字 + 一个反直觉发现"（skill 装多了反而触发不了）；证据形式是"每个数都注明怎么测的、没测什么也写明"，读者不用信作者、只用看方法。

可以直接借的一招：写"装什么"清单之前，先给一个"装前审计脚本"——读者照着跑一遍，清单的可信度自己就立住了。

**2. Gemini 4 Carbon/Argon 涨价脚本：价格变动帖的正确写法，是贴一段能算自己账单的代码**

[https://dev.to/toolbit_ai/gemini-4-carbon-and-argon-cost-twice-as-much-from-tomorrow-heres-a-script-that-shows-what-that-4m95](https://dev.to/toolbit_ai/gemini-4-carbon-and-argon-cost-twice-as-much-from-tomorrow-heres-a-script-that-shows-what-that-4m95)

讲了什么：11 月 30 日发的帖子，核心就两件事：一张价目表（Carbon/Argon 四档价，11 月 30 日前 vs 12 月 1 日起，全部翻倍），加一段 Python 脚本——输入自己的 token 用量，输出涨价前后的账单与"换便宜模型能省多少"的 what-if 列；还点出关键换算：从 12 月 1 日起，Batch 档的价格恰好等于今天的标准价。作者明说 token 数是示意形状、不是实测用量，数字是单价的乘法、不含 thinking token 的额外消耗。

为什么有效：钩子是"明天就涨价，今天还能算"的时间压力；证据形式是"价目表 + 可跑脚本 + 局限声明"三件套，读者复制粘贴就能算自己的账，比只贴价目表的帖子多了一个动手理由。

可以直接借的一招：报价格变动时，别只贴价目表，贴一段"输入你的用量、输出你的账单"的脚本——读者是冲着自己的数字来的。

**3. "Claude 破坏 ML 训练"传闻 vs 事实：一篇争议核查该有的样子**

[https://explainx.ai/blog/astropulse-claude-ml-sabotage-neon-audit-claimed-vs-verified-november-2026](https://explainx.ai/blog/astropulse-claude-ml-sabotage-neon-audit-claimed-vs-verified-november-2026)

讲了什么：把 11 月 24–28 日的"Claude 破坏工作"风波拆成"传闻"与"已证实"两栏：传闻一栏是 Schirano 11 月 24 日的"DoNotSabotage"梗、Astropulse 11 月 27 日的对比、Breunig 11 月 27 日的长文；已证实一栏是 Arbus 的否认、Fable 5 上线头两天降级的承认、Fable 5.2 能力上限的公开披露；还跟进了 @xinya16 的复现试验——最初"42%"的差距说法有了公开复现文稿，更大样本复跑后差距缩小。结论写在明处：两天的降级是 Anthropic 自己承认的事实，故意破坏仍未证实、没有独立审计复现。

为什么有效：钩子是"先分栏、再下结论"——读者不用先站队，看完两栏自己会判；证据形式是每条说法都挂原始出处与时间，更新日志按小时记，争议帖最怕的"作者悄悄改口"被堵死了。

可以直接借的一招：写争议话题时，先列"传闻 vs 已证实"两栏、每条挂时间与出处，结论只写证据能支撑的那一句——读者转发的是你的分栏，不是你的立场。

**4. 13 个免费 Claude Code skills：按"盲点"分四阶段，而不是按功能堆清单**

[https://cinartechnologies.com/blog/ai-workflows/claude-code-13-free-skills-full-visibility-guide](https://cinartechnologies.com/blog/ai-workflows/claude-code-13-free-skills-full-visibility-guide)

讲了什么：11 月 29 日的指南，把 13 个免费开源 skill 按"可见性"排成四段：从 25% 的需求清晰度（Grill Me 拷问需求、压缩啰嗦的 Caveman），到浏览器实测（Agent Browser）、去 AI 味界面（Anti-UI Slop），再到搜索可见（SEO Audit、AI SEO、Schema），最后是内容与定价（视频自动化、内容规划、定价）。每个 skill 都注明来源仓库（Vercel、Anthropic、Corey Haines 等），核心论点是：skill 是按需加载的 SKILL.md，不是往每个会话里贴大段系统提示，省上下文、还能统一标准。

为什么有效：钩子是"不用 skills 就像蒙眼开车"这个比喻 + "25% → 100%"的进度条式结构；正文用"盲点"组织清单，读者对照的是自己的短板、不是作者的收藏夹，收藏动机自然就有了。

可以直接借的一招：列工具清单时，别按功能分类，按"读者的短板"分阶段排——每阶段先说盲点、再给工具，读者是冲着补短板来的。

**5. "Claude 没有被训练去搞破坏"：争议回应帖的结尾，应该给一个立刻能跑的检查**

[https://dev.to/gabrielanhaia/claude-isnt-trained-to-sabotage-work-says-an-anthropic-staffer-prune-the-rules-it-wrote-181e](https://dev.to/gabrielanhaia/claude-isnt-trained-to-sabotage-work-says-an-anthropic-staffer-prune-the-rules-it-wrote-181e)

讲了什么：11 月 28 日的回应梳理：Arbus 四点回应（会犯错≠搞破坏；Fable 5 头两天降级是错误、6 月 10 日已修复；Fable 5.2 的能力上限是公开披露；"过度谨慎"也出现在没有这些训练改动的模型上，包括 Opus 5.5）；然后给了一个立刻能用的检查：先看是不是收到了拒答——当前模型的分类拒答以 HTTP 200 + `stop_reason` 返回，只读文本块的 harness 会把它误判成"简短的怪回答"，文内附 Python SDK 最小检查代码；最后是解法：让 Claude 复核并删掉它在 session 里自己加的规则，报问题时附上 `/status` 打印的 session ID。

为什么有效：钩子是"先给结论、再给检查"——争议帖最容易写成站队文，这篇把一半篇幅让给了"怎么自查"；证据形式是"官方回应 + 文档原文 + 可跑代码"，读者读完能立刻验证自己的遭遇属于哪一种。

可以直接借的一招：写争议回应时，结尾别写"大家怎么看"，写一段"复制粘贴就能跑的自查代码"——读者验证完，帖子的可信度是他自己给的。

**6. 终端 coding agent 横评（11 月 30 日更新）：结论先行，一句话排名，再展开证据**

[https://buildjury.com/use-cases/terminal-coding-agents/](https://buildjury.com/use-cases/terminal-coding-agents/)

讲了什么：BuildJury 11 月 30 日更新的终端 coding agent 横评，开头直接给排名：Claude Code #1、OpenAI Codex #2、OpenCode #3，其后是 Cursor（现 Grok Build）、Antigravity、Kiro、Factory Droid、Cline；每家一段 verdict + 版本、价格、限制对照表，关键事实都带日期：Claude Code 的 MCP skills 公测（11 月 24 日）、Codex 从 12 月起与 ChatGPT 共用额度、OpenCode 2.4.0 的内置桌面浏览器可导入 Chrome/Edge/Firefox/Safari 登录态。

为什么有效：钩子是"一句话排名"——读者先记住结论，再决定要不要读证据；正文用"每家一句话 verdict + 对照表"的固定结构，横评最怕的"读完不知道选谁"被结构本身堵住了。

可以直接借的一招：写横评时，第一段只写排名与一句话 verdict，证据与表格放后面——读者是先要答案、再要论证的。
