---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-18（本期） · [2026-12-17](digests/2026-12-17.html) · [2026-12-16](digests/2026-12-16.html) · [2026-12-15](digests/2026-12-15.html) · [2026-12-14](digests/2026-12-14.html) · [2026-12-13](digests/2026-12-13.html) · [2026-12-12](digests/2026-12-12.html) · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-18

本期以 12 月 17 日动态为主。主线：模型与生成工具密集上新（Mistral 5 Flash/Nano 开源权重、Meta Muse Video 2、腾讯混元 Hy Image 3.5、Perplexity Hydra 1 Flash），同时 Kimi K3 今日下线、Replit 收购 Cline 后托管服务进入倒计时；另一边台积电与三星同日在得州押注约 1550 亿美元建 2nm 厂。

## 一、AI 资讯

1. **Mistral 5 Flash / Nano 开源权重预览版发布（12 月 17 日）**【可实测】
为什么值得知道：Flash 为 422.1B 总参数、24.1B 激活，Nano 为 95.2B/6.7B 且可在单张 NVIDIA Hopper GPU 运行，两者均 1M 上下文；预览 API 价 Flash 输入 $0.21、输出 $0.60/百万 token，Nano 输入 $0.105、输出 $0.30/百万 token，许可证为改版 MIT，年营收超 10 亿美元或对外提供模型服务需另签商业协议。
来源：https://divux.si/blog/mistral-5-nano-flash-everyday-tasks
来源：https://llmbriefing.com/en/posts/2026-12-18-mistral-5-flash-nano-nemochonk-benchmarks-pricing/

2. **Google Gemini Live 1 正式可用、Gemini Live Duplex 1 全双工预览（12 月 16 日发布，12 月 17 日集中报道）**【可实测】
为什么值得知道：Live 1 面向生产级语音 agent，支持 70+ 语言、2000+ 声音，音频输入 $3.00、输出 $12.00/百万 token 且隐式缓存 95% 折扣；Duplex 1 能同时看、听、说，但按连接时长计费，音频 $0.09/分钟、加 1 FPS 视频 $0.105/分钟，静默也计费，选型成本差直接可算。
来源：https://agentscamp.com/news/2026-12-17-google-gemini-live-1-and-duplex-1
来源：https://www.beri.net/article/gemini-live-1-ga-gemini-live-duplex-1-v1beta-0-09-per-minute-no-standby-rate-artificial-analysis-speech-to-speech-tau-voice-88-voice-agent-migration-checklist

3. **Meta 发布 Muse Video 2 与 Muse Image 2（12 月 16 日）**【可实测】
为什么值得知道：Video 2 单条最长 30 秒、音画同步，可多场景拼接成长视频，并同步进 Muse、Instagram、Edits、WhatsApp、Messenger 及 Meta Model API；生成内容带 Content Seal 不可见水印，API 价格各来源说法不一致，本条不写价格。
来源：https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/amp/
来源：https://techcrunch.com/2026/12/16/metas-muse-can-now-make-images-and-videos-so-brace-for-holiday-ai-slop/

4. **腾讯混元 Hy Image 3.5 正式版上线（12 月 17 日）**【可实测】
为什么值得知道：最高 2K、单次最多 5 张参考图，新增透明生成、组图生成、视觉指代，腾讯称内部盲测较预览版综合能力提升超 30%；腾讯云 API 2K 图 0.20 元/张、只按输出收费，已上线元宝与 WorkBuddy，适合当天拿同一组提示词横测。
来源：https://www.ithome.com/1/043/296.htm
来源：https://technode.com/2026/12/17/tencent-launches-hy-image-3-5-with-2k-image-generation-at-0-03-per-image/

5. **Kimi K3 今日下线、阿里云百炼扩大 DeepSeek 闲时折扣时段（12 月 18 日生效）**【可实测】
为什么值得知道：7 月 16 日发布的 2.8 万亿参数 Kimi K3 将于 12 月 18 日从 Kimi 应用与 Kimi Code 下线（有报道称 20:00），开放平台 API 尚未发停服通知；同日 0 时起百炼 4 款 DeepSeek 模型闲时折扣时段扩大、忙闲单价不变，用 Kimi/DeepSeek 的人今天就要切模型或改调用时段。
来源：https://ai123.com/newshub/21023
来源：https://api.treerouter.ai/en/blog/kimi-k3-retirement-flash-model-ai-agent-economics
来源：https://ai123.com/newshub/20723

6. **Replit 收购开源 coding agent Cline，托管服务 2027 年 1 月 15 日结束（12 月 16 日宣布）**
为什么值得知道：Cline 有 1500 万+ 下载、10 万+ 日活，代码保持 Apache 2.0、全队加入 Replit，但新注册已关，Cline credits 与 ClinePass 到 2027 年 1 月 15 日止、账号数据 2027 年 2 月 12 日前删除；还在用托管额度的用户需提前切自有 API key。
来源：https://origotech.dev/articles/replit-acquires-cline-gemini-titanium-live-duplex-1-hydra-1-flash-muse-video-2-model-hardware-standard-arm-claude-code-2-1-351/
来源：https://blog.thinxai.net/posts/ai-news-briefing-2026-12-17/

7. **Perplexity 开源 Hydra 1 Flash 研究模型（12 月 16 日）**【可实测】
为什么值得知道：321B 参数 MoE、由智谱 GLM-5.3-Flash 纯强化学习后训练，权重 MIT 许可证，专为多 agent 分工检索、互相核查来源设计；报道称四 agent 协作在其 WANDR 基准上由 65.5% 升至 80.6%，是少见的“研究团队”而非单模型开源。
来源：https://origotech.dev/articles/replit-acquires-cline-gemini-titanium-live-duplex-1-hydra-1-flash-muse-video-2-model-hardware-standard-arm-claude-code-2-1-351/
来源：https://blog.thinxai.net/posts/ai-news-briefing-2026-12-17/

8. **台积电确认得州 226 亿美元 2nm 厂，三星得州投资升至最高 1330 亿美元（12 月 17 日）**
为什么值得知道：两家一周内在同一州押注合计约 1550 亿美元，台积电 Brazos County 厂直接创造 2000+ 岗位、三星 Taylor 新增三座 2nm 及以下晶圆厂约占 750 亿美元；但量产都在数年后，短期不解算力供给，更多是美国本土制造与客户绑定的信号。
来源：https://www.theinvestor.co.kr/article/10973033
来源：https://www.tradingview.com/news/cnbctv:cb9f605b3094b:0/

9. **Anthropic 拉 Arm 共建 Model Hardware Standard，并推 Rust SDK 与 Sign in with Claude（12 月 16 日）**
为什么值得知道：该标准仍为研究预览，让 agent 用统一接口发现并操作机器人、传感器等实体设备、每台设备自带安全上限，AWS、Infineon、NXP、Oracle、Universal Robots 等已在接入或探索，后续计划开源；同批 Claude 平台新增 Rust SDK 公开 beta 与 Claude 账号登录 beta，开发者生态继续向 agent 基础设施扩张。
来源：https://opentools.ai/news/anthropic-arm-model-hardware-standard-mhs-ai-agents-robots-devices-explained
来源：https://npdev.ai/news/ai/2026-12-17

10. **OpenAI 称 ChatGPT agent 被头部网站拦截率 11 月降超一半（12 月 16 日 Bloomberg 采访，12 月 17 日报道）**
为什么值得知道：OpenAI 应用平台负责人称全球前 1000 网站对 ChatGPT agent 的拦截率在 11 月数周内下降超一半，并正与 Shopify 谈结账授权确认；但 OpenAI 未公布拦截率起止数值、无独立审计，Amazon、eBay、United Airlines 仍全面禁止第三方 agent，这条只能当公司口径看。
来源：https://www.tradingview.com/news/seekingalpha:31677c527094b:0-openai-cuts-website-bot-blocking-rates-as-it-pushes-ai-agents-report/
来源：https://aifrontierpost.com/articles/openai-chatgpt-agent-blocking-halved-top-1000-sites-dec16/

## 进展（昨日已报事项的后续）

- **四州起诉前沿模型案进展（12 月 16 日提交、12 月 17 日报道）**：4 名 OpenAI/Anthropic 前研究人员提交宣誓声明，指控 Anthropic 在 2025 年 5 月 Claude Opus 4 发布前约 8 天放宽 ASL-3 安全要求、OpenAI 让发布团队自批安全案例；指控尚未经法庭检验，OpenAI 未回应、Anthropic 只重申支持强监管但反对该诉讼。
来源：https://growthengineer.ai/news/former-ai-researchers-say-under-oath-openai-and-anthropic-bent-safety-rules
来源：https://signal.tokenta.space/articles/former-researchers-sworn-statements-anthropic-openai-safety-four-state-suit/

## 二、技术分享·好实践

1. **From Prompt Craft to Harness Design: 4 Shifts in Anthropic's Dec 2026 Claude Best Practices（2026-12-17）**
   - 链接：https://dev.to/boqiangclaudeu/from-prompt-craft-to-harness-design-4-shifts-in-anthropics-dec-2026-claude-best-practices-2595
   - 讲了什么：拆 Anthropic 12 月 16 日 Lydia Hallie 官方新版最佳实践的四个转变——删旧 CLAUDE.md 规则、auto mode 之外仍需 deny+沙盒守不可逆操作、Stop hook 必须 exit 2、审查用新鲜上下文并给风格挑刺设上限。
   - 为什么有效：钩子是反直觉数字——1053 名付费测试者中人手点审批只拦下 14% 危险命令，auto mode 分类器拦下 89%，先用数据打脸「手动审批更安全」，再给配置。
   - 可以直接借的一招：发实测帖先抛一个反常识数字，再贴可复制的 deny 规则/hook 代码，读者收藏的是代码、转发的是数字。

2. **How to connect Codex and Claude Code (so they share what they know)（2026-12-17）**
   - 链接：https://naetive.ai/blog/how-to-connect-codex-and-claude-code
   - 讲了什么：双 agent 同仓协作的连接方式从简到繁——AGENTS.md 做唯一规则源、CLAUDE.md 只写一行 @AGENTS.md、分任务/分 worktree 防踩脚、共享笔记与 MCP 互调各自的断点，最后才是共享记忆产品。
   - 为什么有效：结构是「免费土办法先讲透、产品放最后」，先给读者立刻能用的零成本解法，广告感被压到最低，可信度反而上来。
   - 可以直接借的一招：推任何工具前先写「不用它也能怎么做」，把产品定位成土办法的升级而非唯一答案。

3. **Context Engineering in Practice: Six Techniques to Keep AI Agents on Track on Long Tasks（2026-12-16）**
   - 链接：https://blog.inig.ai/en/posts/2026-12-16-context-engineering-for-long-running-agents
   - 讲了什么：长任务 agent 跑偏多半是上下文喂错而非模型不行，给六招——信息分层定优先级、工具输出截断结构化、外部状态文件、子 agent 上下文隔离、主动压缩交接、按需加载，并附故障对照表和行动清单。
   - 为什么有效：证据形式是「症状→病因→招数」对照表，读者能对号入座自己的翻车现场，比纯清单更容易被存下来查。
   - 可以直接借的一招：写技巧帖时加一张「你遇到的症状 / 真正原因 / 对应一招」小表，帖子立刻从观点变成工具。

4. **Thariq Outlines Five-Step Agent Workflow for Complex New Projects（2026-12-16，X 讨论汇总）**
   - 链接：https://xnews.xgrowing.ai/news/thariq-outlines-five-step-agent-workflow-for-complex-new-projects-6946
   - 讲了什么：前 Claude Code 核心成员 Thariq（现 OpenAI）做复杂新项目的五步——写详细 spec 并让模型反过来采访你、先做可交互 HTML 原型、交上下文后拆活、迭代、跑偏太远就推倒重来；并直言一句话甩给模型做完仍是坏做法。
   - 为什么有效：互动设计在于同帖呈现对立观点——Lauren（@poteto）主张跳过 spec 边做边迭代，两种打法摆在一起，评论区自然站队。
   - 可以直接借的一招：引用大号方法时主动配一个相反流派的说法并问读者站哪边，对立面就是评论量。

5. **AI Coding Agents in 2026: Real Developer Workflow (Cursor, Claude Code, Antigravity)（2026-12-15）**
   - 链接：https://www.veereshbashetti.com/blog/ai-coding-agents-2026-developer-workflow
   - 讲了什么：三工具分工的真实工作流——Cursor 管键盘前快改、Claude Code 管跨 5–15 文件深重构、Antigravity 管并行委派与浏览器验证；五步为规则只写一次、先计划后改、git worktree 并行、强制验证环、每两周一次「去臃肿」清理。
   - 为什么有效：钩子是点破隐藏成本——AI 代码「局部聪明、全局臃肿」，两周攒出三份日期格式化函数，这个具体画面比抽象警告更扎人。
   - 可以直接借的一招：给读者一个带周期数字的习惯（如每两周清理一次），有节奏感的建议比一次性技巧更容易被照做和回帖汇报。

6. **如何把 AI Agent 用到炉火纯青：Greg Isenberg 的七步实战指南（中文译介，近两日更新；原文 2026-12-03）**
   - 链接：https://www.waerfa.com/greg-isenberg-how-to-get-dangerously-good-with-ai-agents-cn
   - 讲了什么：差距不在模型而在模型外那套体系——任务简报模板、纯文本记忆文件夹、把重复活写成 Skill、用 eval 给 agent 考试、把品味写成 taste.md、多 agent 并行、接外部工具定时跑，每步附可复制提示词和文件模板。
   - 为什么有效：结构是每节都落到「可直接抄的模板」，且反复强调同一动作——把脑子里的东西写到 agent 读得到的地方，口号统一、收藏价值高。
   - 可以直接借的一招：长帖每节结尾放一个可复制模板块，读者为模板收藏整帖，模板本身又自带传播。
