---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-11（本期） · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-11

本期以 12 月 10 日的动态为主。主线：GPT-5 家族今天按计划在 OpenAI 自有 API 下线、Anthropic 主动型 agent Claude Duet 免候补开放 150+ 国家、Google 把长音频转写打到约 0.19 美元/小时；资本一侧 Exa 以 70 亿美元估值融 5 亿美元、Nscale 暂停 Anthropic 数据中心建设；监管与诉讼一侧，共和党参议员首次提出数据中心暂停法案，音乐出版商指控 Amodei 亲自批准盗版下载。

## 一、AI 资讯

**1. GPT-5 家族今天（12 月 11 日）按计划在 OpenAI 自有 API 下线**

弃用表列明今天关停 `gpt-5`、`gpt-5-mini`、`gpt-5-nano`、`gpt-5-pro`、`o3`、`o3-pro` 及带日期快照，通知提前约 183 天（6 月 11 日发出）；关停后标准 API 请求直接报错。12 月 10 日 20:46 UTC 的探测显示 `gpt-5` 当时仍在响应，今天是否已切断以实际调用为准。替代模型输入价普遍上涨：`gpt-5` 的 1.25 美元/百万 token 升至替代的 2 美元（+60%），`gpt-5-mini` 从 0.25/2 美元升至 1/5 美元。Azure 上同名模型退役更晚（`gpt-5` 到 2027 年 2 月 9 日）。

为什么值得知道：写死旧模型名的代码今天起会在 OpenAI 直连 API 上直接报错，且迁移涉及参数与 Responses API 形状变化，不是改个字符串就行。

来源：[OpenAI 官方弃用页](https://developers.openai.com/api/docs/deprecations?ref=hackernoon.com)、[12 月 10 日复核（含探测记录）](https://referencesource.org/news/gpt-5-shutdown-openai-december-11-2026/)

**2. Anthropic Claude Duet 走出研究预览，150+ 国家免候补开放**

12 月 10 日宣布结束 10 月开始的研究预览、取消候补名单，面向 Pro、Max、Ultra、Team 订阅，iOS、Android、Mac、网页可用；EEA、英国、瑞士暂未开放，Enterprise 需申请私有 beta。默认跑 Claude Opus 5.5，自带云端电脑与浏览器，关机也能继续，与 Claude、Claude Code 共用同一套用量额度；Anthropic 称相比预览版完成更多步骤、请求批准的频率约减少三分之一。Team 组织若无人干预，12 月 17 日自动开启。

为什么值得知道：Anthropic 把"主动盯邮箱日历干活"的 agent 推向付费用户全量，正面撞 OpenAI 的 Dots 与 Google 的 minis，今天有订阅就能亲测它省事还是乱打扰。

来源：[SiliconANGLE（12 月 10 日）](https://siliconangle.com/2026/12/10/anthropics-claude-duet-ai-agent-for-work-leaves-research-preview-and-drops-its-waitlist/)、[9to5Mac（12 月 10 日）](https://9to5mac.com/2026/12/10/claude-duet-drops-waitlist-expands-to-more-than-150-countries/)

**3. Google 发布 Gemini Transcribe 1：单次转写 8 小时，价格降约 37%**

12 月 10 日上线文件版 `gemini-transcribe-1` 与实时版 `gemini-transcribe-live-1`，已在 Gemini API 与 AI Studio 可用。文件版单次最长 8 小时（前代 1 小时）、93 种语言、词级时间戳，估算约 0.0032 美元/分钟、约 0.19 美元/小时，比前代低约 37%；代价是说话人分离上限从 30 分钟收紧到 15 分钟（最多 8 人）。实时版约 0.38 美元/小时，降约 29%。

为什么值得知道：长音频转写成本打到每小时约 1.4 元人民币量级且不用再切段，适合拿一段长录音当天实测中文准确率与时间戳；但会议纪要流水线不能只换模型名。

来源：[价格与规格复核（12 月 10 日，引 Google 定价页）](https://i10x.ai/news/gemini-transcribe-1-live-1-price-per-hour-benchmarks-vs-mai-transcribe)、[迁移细节（12 月 10 日）](https://developerscodex.com/gemini-transcribe-1/)

**4. Ideogram 4.6 Dev 开放权重：9.3B 图像编辑模型，量化版能塞进单张 24GB 显卡**

北京时间 12 月 10 日凌晨发布，同一权重做文生图与一句话指令改图，权重已上 Hugging Face 并有 ComfyUI 模板。bf16 38GB、fp8 21GB、nf4 14GB，后两者可跑单张 24GB GPU。许可不是标准开源：代码 Apache-2.0，权重为非商业协议，年收入低于 100 万美元可免费商用，托管成 API 服务不在免费范围内。

为什么值得知道：这是近期少有的"本地可跑、主打精确局部编辑"的开放权重图像模型，但"宽松许可"的宣传与实际许可有落差，商用前先读协议。

来源：[Hugging Face 官方模型卡](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)、[许可与规格核查（12 月 10 日）](https://dev.to/bgtpltdcyber/ideogram-46-dev-whats-new-how-to-try-it-and-what-to-check-first-5bjl)

**5. OpenAI 首次公布单次查询能耗：中位数 0.33 Wh，平均值 2.9 Wh**

12 月 9 日技术报告基于 2026 年 7 月 ChatGPT 与 Codex 流量 0.1% 样本实测：单次查询电耗中位数 0.33 Wh（约看 15 秒电视），平均 2.9 Wh，90 分位 2.7 Wh；现场耗水中位数 0.002 毫升、平均 0.97 毫升；碳排中位数 0.15 克 CO2e。不含训练、API 流量与建数据中心；一个近期旗舰模型预训练摊到每次查询约 2.43 Wh。

为什么值得知道："一颗芝麻水量"的标题数字只算现场冷却且是中位数，重度 agent 查询把平均拉高近 9 倍，这组数是今后讨论 AI 能耗绕不开的官方基线，也最容易被误引。

来源：[OpenAI 官方技术报告（12 月 9 日）](https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf)、[Interesting Engineering](https://interestingengineering.com/ai-robotics/openai-chatgpt-energy-data-center-water-consumption)

**6. 共和党参议员 Hawley 提出 AI 数据中心一年暂停法案**

密苏里州参议员 Josh Hawley 12 月 9 日提出《Moratorium on AI Data Centers Act》，拟对新建及扩建 AI 数据中心暂停一年，除非满足五项条件：全额承担电、水等公用事业成本；征地补偿达市价 150%；举行社区听证；公开全部税收减免与补贴；不得要求签署保密协议。其办公室称他是首位呼吁暂停的共和党参议员；法案尚无共同提案人报道，今年内通过可能性被评估为低。

为什么值得知道：数据中心电费与征地争议第一次由共和党参议员以联邦暂停法案形式提出，算力扩张的政治阻力从地方抗议升级到国会层面。

来源：[Hawley 参议员办公室（12 月 9 日）](https://www.hawley.senate.gov/hawley-introduces-ai-data-center-moratorium-bill-to-protect-american-families/)、[TechCrunch（12 月 9 日）](https://techcrunch.com/2026/12/09/senator-hawley-introduces-a-data-center-moratorium-bill-the-first-from-a-republican/)

**7. 音乐出版商指控 Amodei 亲自批准 LibGen 种子下载，索赔口径超 30 亿美元**

Universal Music Publishing、Concord、ABKCO 于 12 月 4 日提交 113 页第三版修正诉状，12 月 9–10 日被集中报道。出版商称 Amodei 与联合创始人 Benjamin Mann 在证据开示回应中承认讨论并批准通过 BitTorrent 获取 LibGen（2021 年 6 月，约 500 万本书）。诉状锁定 714 首相关作品，按每件最高 15 万美元法定赔偿计 1.071 亿美元；全案 20,517 件作品，潜在法定赔偿超 30 亿美元。Anthropic 答辩期限为 2027 年 1 月 11 日，法院尚未裁决，以上为原告主张。此前作者集体诉讼已以 15 亿美元和解。

为什么值得知道：争议点从"训练是否合理使用"转到"CEO 是否亲自批准盗版获取"，个人责任与按件计价的赔偿算法可能成为训练数据诉讼的新模板。

来源：[Decrypt（12 月 9–10 日）](https://decrypt.co/384949/anthropic-ceo-book-piracy-3-billion-lawsuit)、[Crypto Briefing](https://cryptobriefing.com/music-publishers-anthropic-ceo-amodei-piracy-suit/)

**8. OpenAI 给 ChatGPT 加暴力干预阶梯：警告、结束对话、暂停账号 24 小时**

12 月 9 日宣布与暴力预防组织 Moonshot（与做 Kimi 的月之暗面无关）合作上线：对话显示持续、令人担忧的暴力执念时先自动警告；可能危及他人时结束对话且该对话此后不可再打开；跨对话持续出现时暂停账号 24 小时，最严重者仍永久停用。OpenAI 称回溯评估中约 60% 曾被标记需专家复核的账号会在复核前被警告、切断或暂停。

为什么值得知道：这是主流聊天产品首次把"谈暴力"做成可结束对话、可暂停账号的分级处置，误伤边界与申诉路径将直接影响普通用户。

来源：[宣布内容复核（12 月 9 日，引 OpenAI 官方帖）](https://dev.to/mikefluff/chatgpt-adds-chat-ending-and-24-hour-pauses-for-violence-risks-hfa)、[AI Weekly](https://aiweekly.co/alerts/openai-adds-chatgpt-violence-interventions-with-moonshot)

**9. 中国信通院 12 月"方升"榜单：MiniMax M4 为国产第一，前十中唯一国产模型**

12 月 10 日发布的综合榜中 Claude Fable 5.2 第一、GPT-6.2 Astra 第二；MiniMax M4 以 61.5 分居国产第一，且是前十中唯一国产模型。

为什么值得知道：国产模型与第一梯队的差距在官方测评口径下仍以"前十占一席"呈现，选型时国产模型的定位更适合成本与合规场景而非能力上限。

来源：[新浪科技（12 月 10 日）](https://finance.sina.cn/tech/2026-12-10/detail-inkcrnar8892524.d.html)、[快科技（12 月 10 日）](https://news.mydrivers.com/1/1172/1172194.htm)

**短讯：ChatGPT 12 月 10 日短暂故障。** OpenAI 状态页显示当天 ChatGPT 网页与 Codex Web 错误率升高，影响对话、Dots、Projects、GPTs、文件下载与管理控制台，约 1 小时 9 分钟后解决。来源：[OpenAI 状态页](https://status.openai.com/incidents/01M9FMQASSJSZ0Q3SJ4NW2ZMPN)

## 二、技术分享·好实践

**1. [官方说砍了 80%，他自己抓包量出来是 65–79%](https://sysnote.net/news/anthropic-says-claude-code-cut-over-80-of-its-system-prompt-across-four-releases)（12 月 9 日，sysnote）**

讲了什么：Anthropic 称 Claude Code 为 Opus 5 / Fable 5 砍掉系统提示词 80% 以上且评测无损，作者用本地 mock server 抓了 2.1.154、2.1.224、2.1.280、2.1.340 四个版本的真实请求逐模型对比，实测最高 79.5%，当前版 Opus 5.5 约 75%、Fable 5.2 约 65%，并指出首请求里工具定义（约 46,947 字符）远大于系统提示词本身。

为什么有效：证据形式——不转述官方结论，而是给出可复现的抓包方法、环境变量开关和逐版本表格，标题的反差本身就是钩子。

直接可以借的一招：厂商报一个百分比时，自己找开关把 A/B 两版都跑一遍量出来，哪怕结论是"基本属实但没那么高"，也比转发原文有传播力。

**2. [上下文压缩 67%，账单反而涨 22.3%](https://dev.to/tappers_/when-67-context-compression-backfires-re-reads-thinking-raised-cost-223-23e9)（12 月 10 日，tappers）**

讲了什么：在隔离 VM 里对 Gemini 4 Carbon 做 N=3 对照实验，初始代码上下文从 39,817 字符压到 13,198 字符（−66.85%），准确率同为 32/32，但 agent 两次不信任精简版、回头重读 4 个依赖库，thinking token 涨 41.36%，有效成本从 0.3150 美元涨到 0.3853 美元（+22.32%），文末给了带"完整性声明"的 AST 切片代码。

为什么有效：钩子是反直觉结论加精确数字，且把失败机制（重读螺旋）拆到每一次试验，还主动写了适用边界。

直接可以借的一招：给 agent 喂精简上下文时附一句完整性声明（"直接依赖已全部附上，非报错不要重读全文件"），并把这句话本身做成 A/B 帖子。

**3. [39 条 Claude Code 技巧，逐条查证哪条已过期](https://theaispotlight.com/a/claude-code-39-habits-checked-stale-claude-md-one-line-fix/)（12 月 8 日，The AI Spotlight）**

讲了什么：把本周流传的 39 条 Claude Code 技巧逐条核对：auto mode 有 Anthropic 1,053 人研究支撑（人只抓到 13.6% 的危险命令，auto mode 拦下 89%）；"把 autocompact 降到 400K"已被 12 月 1 日 v2.1.334 改成默认、属于过期建议；最硬的一条来自 arXiv 实验——在指令文件加一句"代码与指令冲突时以代码为准"，遵循代码的比例从 4.2% 升到 91.4%。

为什么有效：结构——借爆款清单的流量，但每条只给"查证通过 / 已过期"的裁决和出处，读者收藏的是裁决表而不是又一份清单。

直接可以借的一招：别人发"X 个技巧"时不要再发一份，挑其中 3 条实测并标注过期/有效，标题就写核查结果。

**4. [一条命令在 Mac 上跑本地 Qwen 查自己的数据库](https://simonwillison.net/2026/Dec/9/running-local-llms/)（12 月 9 日，Simon Willison）**

讲了什么：发布 datasette-llama-server 插件，用 llama.cpp 的 `llama-server` 子进程在 Datasette 里跑本地模型，视频演示 Qwen 3.5 4B（2.7 GB）和 Qwen 4 35B-A3B（58.8 GB）查数据、答问题、生成 dashboard，模型装好后全程离线，Mac 上一条 `uvx` 命令即可启动整套。

为什么有效：证据形式——短文只做三件事：演示视频、模型体积数字、可直接复制的一条命令，读者 1 分钟内能判断自己跑不跑得动。

直接可以借的一招：发本地模型帖子时把"模型体积 + 一条启动命令 + 离线"放正文，安装细节和原理全部放自回复。

**5. [同一个 SKILL.md，四个 agent 扫四个不同的文件夹](https://tooltier.dev/blog/where-agent-skills-load-claude-code-copilot-cursor-codex)（12 月 10 日，ToolTier）**

讲了什么：Agent Skills 格式已统一，但 Claude Code 只扫 `.claude/skills`、Codex 只扫 `.agents/skills`、Copilot 三个都认、Cursor（Grok Build）两个界面还不一样，没有任何一个项目文件夹能同时覆盖四家；解法是真身放 `.agents/skills` 再在 `.claude/skills` 建 symlink，frontmatter 只保留 name 和 description。

为什么有效：钩子是"放错文件夹会被静默忽略"这个真实痛点，结论一句话能说清，且给了可照抄的目录方案和自检清单。

直接可以借的一招：写跨工具兼容帖时先给一张"谁扫哪里"的对照表，最后一行必须是可直接执行的目录/配置方案。

**6. [三家 agent 的"后悔药"根本不是一回事](https://www.antheia.win/en/posts/agent-checkpoints-claude-cursor-codex-rewind/)（12 月 10 日，Antheia）**

讲了什么：Claude Code 每条 prompt 一个 checkpoint、`/rewind` 可分别回滚代码和对话（保留最近 100 个、约 30 天）；Cursor 只回滚文件、消息留着；Codex 文档里没有文件级回滚，只能靠 git 的 `/diff`、分支和 commit；三家都救不了 Bash 改动、装包、数据库迁移这类"世界状态"。文中明说基于官方文档、未逐条实跑命令。

为什么有效：结构——先把状态拆成代码/对话/世界三层再上对照表，读者立刻知道自己工具的盲区在哪，且主动标注文档没写清的地方不猜。

直接可以借的一招：做工具横评先定义分类维度再填表，并把"官方没写、我没实测"的格子明确标出来，这反而是可信度来源。

**7. [给 agent 设预算，要在发请求之前先预留](https://ofox.ai/blog/ai-agent-per-task-budget/)（回放实验 12 月 9 日，Ofox）**

讲了什么：用一笔真实试点账单（路由 0.00018250 美元、重试 0.00013150 美元、生成草稿 0.00009655 美元）做离线回放：任务上限设 0.00045 美元三步全过，0.00042 美元会在生成前停下，0.00038 美元连重试都不放行；核心公式是"已结算 + 在途预留 + 下一步预留 ≤ 任务上限"，超时先按在途计、重复回执只算一次。

为什么有效：证据形式——金额小到四位小数反而显得真实，三个预算档位对同一组账单的对照表把抽象的"成本控制"变成了可照抄的判定逻辑，还附了可下载的 Python 回放。

直接可以借的一招：讲成本控制别讲原则，拿自己一笔真实账单做三档上限回放，表格里写清每档停在哪一步、交给谁处理。
