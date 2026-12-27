---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-27（本期） · [2026-12-26](digests/2026-12-26.html) · [2026-12-25](digests/2026-12-25.html) · [2026-12-24](digests/2026-12-24.html) · [2026-12-23](digests/2026-12-23.html) · [2026-12-22](digests/2026-12-22.html) · [2026-12-21](digests/2026-12-21.html) · [2026-12-20](digests/2026-12-20.html) · [2026-12-19](digests/2026-12-19.html) · [2026-12-18](digests/2026-12-18.html) · [2026-12-17](digests/2026-12-17.html) · [2026-12-16](digests/2026-12-16.html) · [2026-12-15](digests/2026-12-15.html) · [2026-12-14](digests/2026-12-14.html) · [2026-12-13](digests/2026-12-13.html) · [2026-12-12](digests/2026-12-12.html) · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-27

圣诞次日没有新旗舰模型发布，但国产开源连出两款：蚂蚁百灵 Ling-3.3-flash 以 MIT 协议放出 560B 权重，腾讯混元 Hy4.1 Flash 输入价压到 ¥0.5/百万 token。另一条线是钱：软银暂停 SB Energy 上市，OpenAI 俄亥俄园区的融资链承压；亚马逊第一次向第三方 AI 购物 agent 开门。额度与价格党看最后两条：阿里音乐模型 ¥0.2 一首、DeepSeek 图片搜索 $0.75/千次。

## 一、AI 资讯

1. **蚂蚁百灵开源 Ling-3.3-flash：560B 总参、MIT 协议、API 输入 ¥2.2/百万 token**
   为什么值得知道：12-26 宣布、权重 12-24 已上架，560B 总参、每 token 激活 25B、1M 上下文、原生文本/图像/视频输入，MIT 无营收门槛，是近期国产开源里协议最松的旗舰档；Artificial Analysis 智能指数 41 分（上代 30 分）。但 FP8 权重约 567GB，官方配方要 8 张 H200/B200 或 4 张 GB300，API 尚未全面开放，今天想用基本只有自部署一条路，基准多为厂商自报。
   来源：https://1k.com.cn/news/2026-12-26-ling-3-3-flash-mit-560b/ ；https://www.aifreshsignal.com/briefing/briefing-2026-12-26

2. **腾讯混元 Hy4.1 Flash 开源：220B/约 12B 激活，输入 ¥0.5/百万 token 不变（12-24 发布）【可实测】**
   为什么值得知道：1M 上下文多模态 MoE，主攻办公文档/PPT/表格与电脑操作，官方称 OSWorld 2.1 成功率 74.9%（自报、无第三方复现）；腾讯云 TokenHub 原 hy4-flash 已静默升级、价格不变（输入 ¥0.5、输出 ¥2.0、缓存命中 ¥0.02），WorkBuddy 内个人免费用到 2027-01-31。许可证是 Apache 2.0 改版，年营收超 5,000 万美元或月活过亿的 MaaS 服务需另行授权。
   来源：https://aicodewith.ai/zh/blog/tencent-hy4-1-flash-review-api-pricing ；https://laodad.com/tools/8458.html

3. **亚马逊首次向第三方 AI 购物 agent 开门，并与 OpenAI、Meta 谈接入（FT 12-25 报道）**
   为什么值得知道：亚马逊此前一年多一直在封堵、甚至起诉外部购物 agent；12-21 先与初创公司 Instinct 合作，Instinct 经亚马逊 Shopping MCP 向 Alexa for Shopping 要推荐，但不能代下单，结账必须回亚马逊 App/网站。FT 称与 Meta、OpenAI 的谈判进展缓慢，卡点是数据共享与佣金；三家均未公开确认达成协议——「在谈」是报道口径，不是已签约。
   来源：https://www.at-pulse.com/stories/18757/ ；https://thetulsalocalnews.com/amazon-opens-platform-to-outside-ai-shopping-assistants-for-first-time-with-instinct-deal/

4. **软银暂停 SB Energy 上市，OpenAI 俄亥俄 5,000 亿美元园区的融资链承压（Bloomberg 12-25 报道）**
   为什么值得知道：SB Energy 原计划 IPO 募资 50–70 亿美元，为俄亥俄 PORTS-Pike 园区（17 栋、8GW，OpenAI 20 年租约）提供股权层资金；项目总投入约 1,760 亿美元、约九成靠债务，英伟达最高 1,050 亿美元信用支持以 SB Energy 完成融资与建设里程碑为条件。公司称第一期仍按 2028 年推进，暂停未正式公告、无新上市日期。
   来源：https://thecitingcompany.com/news/softbank-pauses-sb-energy-ipo-500bn-ohio-openai-campus ；https://xshorts.news/news/softbank-pauses-sb-energy-ipo-pressuring-500-billion-ohio-ai-data-center-bet

5. **韩国海关通报疑似 AI 辅助入侵，约 86 万旅客数据可能外泄（12-25 披露）**
   为什么值得知道：韩国海关 12-22 发现旅客申报网站异常访问并紧急封堵，估计约五年的记录受影响，包括姓名、出生日期、护照号前三位与申报细节。注意：官方只称「疑似」AI 参与，未说明依据、未指认嫌疑人，AI 元素是官方怀疑而非已证实结论。
   来源：https://www.thehindubusinessline.com/info-tech/south-korea-customs-agency-says-suspected-ai-hack-exposed-data-of-about-860000-people/article71855742.ece ；https://en.sedaily.com/business/2026/12/25/korea-customs-says-ai-hack-of-traveler-declaration-site-may

6. **特斯拉 FSD v15.2 开始推送：可对 Grok 说话启动自动驾驶（12-25 至 26，早期体验用户）**
   为什么值得知道：软件 2026.44.25.15 新增语音启动 FSD、切换速度档、改路线/加停靠点，以及 Tap to Go 点选停车（限 25km/h 以下、限速 40km/h 以下道路）；仅 HW4/AI4 车型、北美早期体验，尚无全量推送日期与安全数据，仍是 Supervised 需驾驶员接管。
   来源：https://www.notateslaapp.com/news/5263/tesla-releases-fsd-v152-with-tap-to-drive-and-grok-fsd-controls ；https://theelectricstandard.ca/news/tesla-fsd-v15-2-rolls-out-2026-44-25-15-tap-to-go-grok

7. **芯片法案新进展：中国商务部 12-25 晚称将「坚决反制」，具体措施未公布**
   为什么值得知道：这是昨日已报法案的后续——特朗普 12-24 表示将签署后，商务部第二次、措辞更强地表态，警告实施将造成供应链「巨大动荡和混乱」；但截至 12-26 未见正式反制措施出台，稀土等只是报道中的候选手段，法案本身当时也未见已签署的确认。
   来源：https://www.tradingview.com/news/seekingalpha:dbc266e57094b:0-china-pledges-retaliatory-measures-if-u-s-enacts-chip-export-bill/ ；https://thediplomaticinsight.com/china-vows-retaliation-against-us-chip-export-controls/

8. **【未证实】马斯克称 22 万块 GB300 约 20 天可训完 3.6T 循环模型（12-25 至 26 X 发帖）**
   为什么值得知道：这是昨日 Grok 4.8 循环架构的后续数字：3.6T 循环（k=2）、约 130T token、自研 C/C++ 栈替代 JAX，称旧栈同任务要 6 个月以上。但全部数字仅来自马斯克本人发帖，无技术报告、训练日志或第三方核查，且 20 天是进行中训练的预计而非已完成结果；卡数从约 4.5 万增至 22 万本身已解释大部分提速。
   来源：https://dealroom.co/news/184979-musk-says-spacex-cut-a-3-6t-model-training-run-from-6-months-to-20-days/ ；https://chipdispatch.com/articles/spacex-trains-3-6t-parameter-looped-model-in-20-days-on-220k-gb300s

9. **阿里 HappyShrimp 2.0 发布并开放 API：一首歌 ¥0.2、最长 10 分钟（12-25）【可实测】**
   为什么值得知道：文本生成 ¥0.2/首、带 1–3 段参考音频 ¥0.4/首，按首计费不按时长，支持只改一句歌词不整首重生成、双音色对唱；API 同日上线但仅阿里云北京区，下载链接 24 小时过期，模仿唱法/口音的授权边界需自行把关。
   来源：https://jiazhuangai.com/articles/alibaba-happyshrimp-2-music-model-api-20261225-en ；https://informopedia.com/guides/happyshrimp-2-0-price/

10. **DeepSeek Search API 新增图片搜索，与文本同价 $0.75/千次（12-25）【可实测】**
    为什么值得知道：新增以文搜图与以图搜图，单次最多返回 50 条，仅成功且结果非空才计费，价格不到 Perplexity 12-23 上线图片端点（$5/千次）的六分之一；注意返回图片链接 7 天过期、与文本搜索共用账户级 100 QPS 配额，且与模型内置服务端搜索是两套计费。
    来源：https://www.k8n.com/article/1452.html ；https://aipressbox.com/image-search-api-prices-deepseek/

## 二、技术分享·好实践

> 本期主题：热门新工具的边角路径实测、harness 的可数问题、横评的口径声明。以下 7 个例子日期为 2026-12-25 至 12-26。

### 1. Simon Willison《How I build and release Datasette plugins》
- 日期：2026-12-25
- 链接：https://datasette.io/videos/day-25-building-datasette-plugins
- 讲了什么：用 cookiecutter 模板、Claude Code 和 GitHub Actions，从零做一个把 JSON 数字数组渲染成内嵌小图的 datasette-sparklines 插件，并发布到 PyPI。
- 为什么有效：证据形式强——不是讲概念，而是把模板、写代码、跑测试、建仓库、发版全过程录下来，成品当场可安装验证。
- 可借的一招：发工具帖时别只晒结果，晒「从空目录到可安装成品」的完整链路，最后一帧放安装命令。

### 2. AI Frontier Post《Alma, hands-on: run the agent harness headless on Linux》
- 日期：2026-12-26
- 链接：https://aifrontierpost.com/articles/alma-agent-harness-headless-server-hands-on-tutorial/
- 讲了什么：yetone 12-24 开源 Alma 后，实测其无界面版 alma-server 0.4.3098：在 Linux 上安装、接模型、跑线程，并探了安全默认值。
- 为什么有效：钩子是「大家都在晒桌面窗口，我测没人测的 headless 路径」，且明确披露用了本地 mock 模型、哪些没测，可信度拉满。
- 可借的一招：热门新工具别跟风晒界面，挑一个没人测的边角路径实测，并把「没测什么」写在开头。

### 3. Ali Haghighi《AI Agent Harness Engineering in .NET》
- 日期：2026-12-26
- 链接：https://www.alihaghighi.pro/blog/ai-agent-harness-engineering-dotnet
- 讲了什么：用一个自包含 C# 示例说明：重试上限、参数校验、取消传播应该写进应用代码，而不是写在提示词里求模型自觉。
- 为什么有效：开头一个具体问题「工具失败重试后，底层到底该被调用几次」直接戳中所有做 agent 的人，后面全部围绕这一个问题展开。
- 可借的一招：技术帖用一个可数的问题开场（如「到底调用几次」），比「聊聊 harness」更容易让人停下来。

### 4. Gaurav Lodha《It worked on my machine. Production wanted more.》
- 日期：2026-12-26
- 链接：https://medium.com/@gauravlodha91/it-worked-on-my-machine-production-wanted-more-7efc9bebe66f
- 讲了什么：把生产级 AI 的结构拆成六件套：AGENTS.md、Skills、MCP、Hooks、Rules、模块化，并给出仓库布局示例。
- 为什么有效：结构是「自曝误区→一句转折（问题不在模型，在缺结构）→清单→最小起步法」，读者读完能立刻照做第一步。
- 可借的一招：清单帖结尾加一句「别全上，先做这一件」，把收藏帖变成行动帖。

### 5. Idoras《Dify 1.21.1 Claude Code and Codex Plugin》
- 日期：2026-12-25 核查官方文档发布
- 链接：https://idoras.com/guides/dify-claude-code-codex-plugin/
- 讲了什么：Dify 1.21.1 新增 Claude Code / Codex 插件后，本地插件、直连 MCP、独立 CLI、单应用 MCP 四条接入路线怎么选、权限怎么收窄。
- 为什么有效：先用一张对比表解决「选哪条路」，再讲安装；且明说「本文是文档核查、未实机部署」，不装实测。
- 可借的一招：新功能帖先给选型表再给命令，读者不用读完全文就能做决定。

### 6. HarnessMap《MCP, AGENTS.md, and SKILL.md Across 46 AI Coding Tools》
- 日期：2026-12-26
- 链接：https://feedsmonitor.com/article/mcp-agents-md-and-skill-md-across-46-ai-coding-tools-what-the-data-7b28677ed7
- 讲了什么：统计 46 个 AI 编码工具对 MCP、AGENTS.md、SKILL.md、CLAUDE.md 的支持：31 个 agent/harness 里 83.9% 三者都支持，CLAUDE.md 可移植性最差（仅 16/31 有 documented 行为）。
- 为什么有效：证据形式是自建数据集 + 百分比，且先声明「Unverified≠不支持」，把最容易被挑的口径问题堵在前面。
- 可借的一招：做横评先公布口径和「未确认」的定义，数字才站得住，也显得专业。

### 7. TecSpectrum《Top 10 Free AI Coding Agents (Open Source)》
- 日期：2026-12-26
- 链接：https://tecspectrum.com/ai-coding-agents/top-10-free-ai-coding-agents/
- 讲了什么：OpenCode、Gemini CLI、Cline、Codex CLI 等 10 个开源 coding agent 的定位、安装命令和 star 数，并按使用场景给出选择建议。
- 为什么有效：每条都是固定三段「做什么／适合谁／怎么装」，扫读成本极低；结尾专门拆「免费到底免什么」，回应读者最大的疑虑。
- 可借的一招：盘点帖每条用同一模板，最后加一节拆穿标题里的关键词（如「免费」），可信度立刻不一样。
