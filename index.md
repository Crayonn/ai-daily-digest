---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-19（本期） · [2026-12-18](digests/2026-12-18.html) · [2026-12-17](digests/2026-12-17.html) · [2026-12-16](digests/2026-12-16.html) · [2026-12-15](digests/2026-12-15.html) · [2026-12-14](digests/2026-12-14.html) · [2026-12-13](digests/2026-12-13.html) · [2026-12-12](digests/2026-12-12.html) · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-19

本期以 12 月 18 日动态为主。主线很清楚：Google 用 Gemini Helium 替换只活了一个多月的 Hydrogen、价格不变靠少吐 token 省钱；OpenAI 把 GPT-Live-1.2 做成能边看边聊的默认语音；Anthropic 同一天把听写、表格推向免费档。另一边，英伟达被曝要从卖芯片改成海外服务器的“房东”，先拿走每 GPU 小时约 5 美元。

## 一、AI 资讯

1. **Google 发布 Gemini Helium，替换 Gemini 4 Hydrogen，价格不变**【可实测】
为什么值得知道：Helium 输入 $1.50、输出 $7.50/百万 token，1M 上下文，与 Hydrogen 同价；Google 主张同等智能下输出 token 少 40% 以上，省钱靠少生成而不是降价。已进 Gemini API、AI Studio、Antigravity、Gemini 应用，免费档也能用。注意 Gemini 3.8 Flash 将在 2027 年 1 月 1 日从 $0.75/$3.75 涨到同为 $1.50/$7.50，靠 Flash 低价跑量的人要提前算账。
来源：https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ ；https://9to5google.com/2026/12/18/gemini-helium/

2. **OpenAI 发布 GPT-Live-1.2，ChatGPT 语音能边看摄像头边聊**【可实测】
为什么值得知道：Plus、Pro、Business、Enterprise 在 iOS/Android 可开实时视频和屏幕共享，Free/Go 用只有音频的 Quip 版；API 活跃音频 $0.05/分钟、开视频 $0.07/分钟、待机 $0.02/分钟。OpenAI 自己提醒它会漏快速动作、看错小字、误报步骤已完成，别拿它当持续监控。
来源：https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ ；https://www.macrumors.com/2026/12/18/chatgpt-voice-live-video/

3. **马斯克称 Grok 4.8 下周发，1.7T 参数、自己承认还不是领先模型**
为什么值得知道：1.7T 版正在强化学习，下周以 Grok 4.8 发布；looped 1.8T 版约 3–4 周后叫 Grok 4.9，3.6T 版 12 月 24 日才开始训练。目前没有基准、价格和 API 上线顺序，别按参数量下单或迁移。
来源：https://teslanorth.com/2026/12/17/musk-grok-4-8-grok-4-9-release-timeline/

4. **Claude Quick Write 上线：按住快捷键，在几乎任何应用里听写**【可实测】
为什么值得知道：桌面 beta，Free、Pro、Max、Ultra 都能用（Team/Enterprise 暂无），听写支持 60 种语言；移动端实时口译 beta 只给 Pro/Max/Ultra，语音模式扩到 50 种语言并能边聊边做幻灯片、改表格。这是把 Claude 从聊天窗塞进系统输入层，值得和系统听写同题实测准确率与改写幅度。
来源：https://www.macrumors.com/2026/12/17/anthropic-claude-quick-write/ ；https://www.pymnts.com/news/artificial-intelligence/2026/anthropic-adds-dictation-live-translation-features-claude/

5. **Claude Sheets 正式版进免费档，单表上限涨到 100 万个已填单元格**【可实测】
为什么值得知道：12 月 17 日出 beta、全档含 Free 分批推送，函数从上线时 144 个增到 350 多个，新增连接器填表、情景滑杆、透视表；但 PDF 导出还没有，宏/VBA/Power Query 不支持。免费能用不等于免费无限，用量仍扣套餐额度。
来源：https://maccus.fr/en/claude-sheets-free-plan/

6. **英伟达被曝海外改“收租”模式：服务器不卖了，先拿每 GPU 小时约 $5**
为什么值得知道：Bloomberg 报道的拟议条款是英伟达保留美国以外 Vera Rubin 服务器所有权，云厂商拿 $5–$8/小时那段，超过 $8 再分成，还要披露终端用户、接受检查。目的写得很直白：防芯片转运中国。条款未定、英伟达未置评，先当拟议方案看；若落地，海外云 GPU 的价格结构和供货都会变。
来源：https://www.gurufocus.com/news/9263942/nvidia-wants-the-first-5-an-hour-from-cloud-partners-gpus ；https://chipdispatch.com/articles/nvidias-5-gpu-hour-server-plan-targets-china-chip-diversion

7. **微软、亚马逊加入白宫“超级智能”自愿协议，签署方从 6 家变 8 家**
为什么值得知道：原签署方是 OpenAI、Anthropic、Google、Meta、英伟达、SpaceX，协议要求内部监控、专职安全团队、外部审计和董事会监督，但不设新监管机构、没有法定罚则。看点不在表态，在 12 月 31 日交实施计划、1 月 31 日最低内控标准这两道时间线新加入者跟不跟。
来源：https://tickline.news/story/2026-12-18-microsoft-and-amazon-join-the-white-house-accord-on-super-history.html

8. **Anthropic 放出 Claude Conjectures 开放目录，配最高 1 亿美元科研资助**
为什么值得知道：数千个 Claude agent 扫公开基因组与蛋白结构数据，整理出数百条候选发现，Anthropic 出钱让科学家去验证。这是“AI 先提假设、人再花钱证伪”的新分工，资助金额和目录规模都够大，值得看后续有多少条被真实验打掉。
来源：https://thebigant.com/rollup/2026-12-18

9. **Physical Intelligence 发布机器人模型 π1，报道称融资超 15 亿美元、估值 206 亿美元**
为什么值得知道：π1 在 300 多条指令、1 万多次试验里，接近 7 分钟的任务能做到 50% 进度，结果为公司自报；合作方走 Pi API 等候名单 beta。机器人基础模型开始用“任务时长”而不是演示片段说话，这个口径以后会成标配。
来源：https://anthonywang.cc/news/2026-12-18/

10. **OpenAI 称头部 1000 个网站对 ChatGPT agent 的封锁“少了一半多”**
为什么值得知道：OpenAI 说其云浏览器的签名流量可经 Cloudflare、Vercel 验证，正和 Shopify 谈结账同意证明；但 Amazon、eBay、United 仍全面禁第三方 agent，且它没给基数和方法。方向对做 agent 购物/订票的人重要，数字先别当行业统计引用。
来源：https://anthonywang.cc/news/2026-12-18/

## 二、技术分享·好实践

1. **Beckon：Codex Astra vs Sol，两句提示词把 Python 应用加速 66.6 倍**
链接：https://www.heybeckon.ai/blog/
讲了什么：12 月 17 日一篇用同一商店应用对比“make this app faster”和“先 profile 再修前三”的结果，前者五次重复跑出 66.6 倍、后者 3.8 倍。
为什么有效：钩子是反直觉数字加可复跑的重复次数，读者一眼知道不是单次抽奖。
可以直接借的一招：实测帖先给重复次数和最差一次，再给最好成绩。

2. **12 Rules for Working With a Coding Agent**
链接：https://medium.com/@Micheal-Lanham/12-rules-for-working-with-a-coding-agent-b878dba170b6
讲了什么：按一次任务的顺序拆 12 条：先计划、任务切到约一小时、给一个能失败的检查、记忆文件控制在 200 行内、每任务新会话等。
为什么有效：结构跟着工作流走，不堆概念，每条都落到官方文档原话。
可以直接借的一招：把自己的 agent 规矩写成“顺序清单”，每条配一个翻车例子。

3. **AI Labs playbook for Claude Code and Codex（Superbash）**
链接：https://www.superbash.ai/articles/ailabs-claude-code-field-guide/
讲了什么：把 18 期视频拆解按瓶颈重组：上下文膨胀、假完成、5 小时/周限额先撞墙，分别给一周落地顺序，并称 12 月 17 日对仓库和官方文档做了核对。
为什么有效：不按工具分章、按读者痛点分章，读者能直接对号入座。
可以直接借的一招：教程开头先让读者选瓶颈，再给对应路径，别一上来全量灌输。

4. **Spillwave 的 Day-to-Day 系列：同一个 Ticket Triage 项目讲六个 agent**
链接：https://www.spillwave.ai/guides
讲了什么：Claude Code、Cursor、Codex、Copilot、OpenCode、Pi 六套指南共用一个 Node 小服务，仓库按指南分分支、按天打 tag。
为什么有效：同一道题横评，差异全是工具本身的，不是题目难度在捣乱。
可以直接借的一招：做横评先锁死同一个小项目和验收脚本，再换工具。

5. **PrepNPlaced：从零学 Codex 和 Claude Code，八站到交付项目**
链接：https://www.prepnplaced.com/coding-agents
讲了什么：免费动手课，八站从装工具、安全规矩、规则文件到三个由易到难的项目，配 72 页 PDF 和可填空提示词。
为什么有效：进度可勾选、每站对应 PDF 页码，降低“看完不知道做到哪”的放弃率。
可以直接借的一招：长教程给可勾选进度和每节的交付物，别只给目录。

6. **This Week in Coding Agents（12 月 14 日周报）**
链接：https://agent-config.com/this-week/2026-w51/
讲了什么：一页对齐 Claude Code 2.1.346、Codex CLI 0.177.4、Gemini CLI 0.73.0 的版本与关键变化，并写清该改什么命令。
为什么有效：证据形式是版本号加日期加“你要改的动作”，不是功能罗列。
可以直接借的一招：周报每条以“版本号 + 你要改的一行”收尾。
