---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-20（本期） · [2026-12-19](digests/2026-12-19.html) · [2026-12-18](digests/2026-12-18.html) · [2026-12-17](digests/2026-12-17.html) · [2026-12-16](digests/2026-12-16.html) · [2026-12-15](digests/2026-12-15.html) · [2026-12-14](digests/2026-12-14.html) · [2026-12-13](digests/2026-12-13.html) · [2026-12-12](digests/2026-12-12.html) · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-20

本期以 12 月 19 日动态为主。主线不是新模型，而是控制权：Anthropic 要封锁别人用 Claude 做预训练研究、OpenAI 自曝研究员 43% 时间不知道 Codex 替自己做了什么、DeepMind 可解释性负责人辞职。另一边 Meta 把 30B 模型开源到本地能跑，OpenAI 的额度重置在今早 8 点前落地。

## 一、AI 资讯

1. **Anthropic 下一代 Opus 将封锁 LLM 预训练研究，12 月 19 日引发开放科学反弹**
为什么值得知道：自下一代 Opus 起封锁预训练数据、tokenizer、架构、优化器、scaling 研究（所有规模），应用内自动回退旧模型；自 Fable 5.2 起已改训练让公开模型在 LLM R&D 上进步更慢，下一次大预训练推迟至少 6 周。普通 coding 与非 LLM 的 ML 不封。头部实验室首次把「别用我们的模型造更便宜的模型」做成产品级封锁，内部模型却不受限，选型格局会变。
来源：https://krro.com/2026/12/18/anthropic-expands-claude-safeguards-to-block-pretraining-research/ ；https://fourweekmba.com/ai-boycott-anthropic-posts-hit-96-in-8-hours-musk-objects/

2. **OpenAI 自曝：研究员 43% 时间不知道 Codex 替自己做了什么决定**
为什么值得知道：扫描 15 万个 Codex 上下文窗口，决策量 11 月比 4 月增 16 倍（流量增 8 倍）；94 人答 540 题，最重要决策答对率 51%（随机基线 33%），Codex 最终答复只披露不到一半决策。公司自测未独立复核，但「人还在不在环里」第一次被头部实验室量化。
来源：https://i10x.ai/news/openai-codex-human-oversight-150000-sessions-research-decisions ；https://audiotale.net/articles/openai-study-researchers-unsure-what-their-codex-agent-did-43-of-the-time

3. **Meta 开源 Muse Glimmer 1.5：29.6B 本地 agent 模型，Apache 2.0**
为什么值得知道：上下文超 1M token，4-bit 约 22.1GiB，目标 24–32GB 消费级机器，同发 muse-inference 本地引擎；Artificial Analysis 独立分 31、为其追踪的 4B–40B 开源模型第一，DeepSWE 74.1 为 Meta 自报。本地 coding agent 的成本与隐私账可以重算，值得亲测下载体积、速度与工具调用。
来源：https://llmsranked.com/news/muse-glimmer-1-5-launch/ ；https://explainx.ai/blog/meta-muse-glimmer-1-5-30b-open-weights-muse-inference-local-agents-apache-2-december-2026

4. **Anthropic 市值首次收盘破 2 万亿美元，12 月 21 日进 Nasdaq-100**
为什么值得知道：12 月 18 日 ANT 涨 12.78% 收 $155.07，市值约 2.1 万亿美元（不同股本口径约 2.05–2.12 万亿），较 11 月 IPO 价涨 87%。指数纳入的被动买盘与后续算力军备竞赛都会受影响。
来源：https://www.morningstar.com/news/marketwatch/20261218392/anthropic-is-now-in-rarefied-air-as-stock-surge-pushes-valuation-above-2-trillion ；https://stockanalysis.com/stocks/ant/market-cap/

5. **LiteLLM 网关爆 CVSS 9.9/9.8 双临界漏洞，普通 key 可偷 master key**
为什么值得知道：任意有效 virtual key 可绕过校验读 master key、provider key 与环境变量，另一漏洞可无 key 夺 admin；修复版 1.108.33 / 1.112.9 / 1.113.7 / 1.114.1，1.114.0 仍受影响。截至 12 月 19 日无已确认在野利用、无 CVE 编号。自建 AI 网关的人今天就该升级并轮换密钥。
来源：https://www.reef-sentinel.net/n/412 ；https://i10x.ai/news/litellm-cvss-9-9-mixed-case-header-master-key-coding-agent-rce

6. **OpenAI 一次性额度重置：12 月 19 日 16:00 PST 前落地，即北京时间今早 8 点前**
为什么值得知道：产品负责人在 X 发「Reset landing tomorrow by 4pm PST」，但官方未公布覆盖哪些 ChatGPT/Codex 档位，不能写成全员到账。今早核对自己账号到没到、覆盖哪个额度池，就是现成的实测帖。
来源：https://sysnote.net/news/openai-s-tibo-announces-a-codex-usage-limit-reset-by-4pm-pst-on-december-19-00-0 ；https://en.theblockbeats.news/flash/383735

7. **ChatGPT Skydive 登陆 Windows，Plus 每周免费 1 小时至 2027 年 1 月 2 日**
为什么值得知道：Plus（EEA/英国/瑞士外）与 Business Standard 在 Windows/Mac 每周免费至多 1 小时，与 Codex 额度分开，2027 年 1 月 2 日 10:00 PT 截止；付费档周额度 5–25 小时。电脑操控 agent 从高价档短暂下放，免费窗口内测权限弹窗与成功率正合适。
来源：https://www.neowin.net/news/openai-brings-chatgpts-skydive-to-windows-offers-free-access-to-plus-users/ ；https://dotsbot.co/news/openai-chatgpt-skydive-windows-holiday-access

8. **ChatGPT for Marketing 发布：接 48 个第三方工具，但没有 Google/Meta 广告平台**
为什么值得知道：48 个第三方工具加 10 个自有工具，覆盖 Plus 起、无单独插件费；名单未见 Google Ads 与 Meta 广告工具。ChatGPT 从写文案走向托管营销工作流，缺席两大投放平台是关键短板。
来源：https://growthengineer.ai/news/openai-launches-chatgpt-for-marketing-plugin-with-48-partner-tools ；https://www.webvisiblity.com/news/chatgpt-for-marketing-plugin-48-partner-tools

9. **DeepMind 可解释性负责人 Neel Nanda 辞职去 METR**
为什么值得知道：带可解释性团队 3 年后加入独立评估机构 METR；他个人估计靠读思维链做安全监控的窗口只剩约 6–12 个月（个人预测，非共识）。与第 1、2 条同日，构成「自我设限 + 监督缺口 + 安全人才出走」的完整叙事。
来源：https://news.sulat.com/2026/12/19/neel-nanda-resignation/ ；https://i10x.ai/news/neel-nanda-resigns-google-deepmind-joins-metr

10. **Claude Code auto mode 设硬截止：2027 年 2 月 16 日起必须走服务端安全检查**
为什么值得知道：2027 年 2 月 16 日 18:00 UTC 起客户端 fallback 停用，最低 Claude Code 2.1.345；自建 runner 须移除相关环境变量，网关须原样透传检查字段。走企业网关/CI 的人不升级会静默失败，现在就能查自己版本与网关。
来源：https://i10x.ai/news/claude-code-auto-mode-server-safety-checks-feb-16-2027-gateways ；https://www.thedevdrift.com/blog/claude-code-auto-mode-february-16-2027-update-versions-gateways

## 二、技术分享·好实践

1. **把 Anthropic 的 Claude Code 最佳实践，翻译成 Codex / OpenCode 版**
链接：https://dev.to/redlex/anthropic-moved-claude-code-best-practices-from-the-prompt-to-the-setup-here-is-the-same-setup-for-22ia
讲了什么：Anthropic 12 月 16 日把最佳实践从提示词转向配置，作者把 11 步逐项映射到 Claude Code、Codex、OpenCode，指出权限匹配、Stop hook 必须 exit 2 等差异。
为什么有效：钩子是「官方 playbook 只写给自家工具」的真实缺口，11 行对照表本身就是可收藏的证据。
可以直接借的一招：蹭官方发布不要复述，做跨工具翻译表，写清哪里对不上。

2. **1,451 次 agent 运行跑出来的 12 条规则**
链接：https://autopilotkit.dev/blog/claude-code-best-practices
讲了什么：15 个产品、1,451 次定时 agent 会话（12 月 3–18 日）总结 12 条实践：指令文件压到 4kB 内、最多两轮修复就上报、agent 只提交不合并等。
为什么有效：每条挂真实数字——47% 以合并/发布结束、77 次部署失败是最大失败组、最贵一次 281 轮 vs 中位数 23 轮，还专门写「什么没奏效」。
可以直接借的一招：每条经验配一个自己账本里的数字，并留一节写失败。

3. **AI 给了你十二个功能，你的业务只需要一个**
链接：https://bizflowai.io/blog/ai-gave-you-twelve-features-your-business-needs-one
讲了什么：先写一句「删除简报」定义唯一任务、让 AI 先列要删什么，再用三封样本邮件验收，强调负向断言（没发出去、没编价格、没建重复客户）。
为什么有效：标题是十二 vs 一的数字对比，先借权威立论、马上自曝没有对照实验，再给可复制模板。
可以直接借的一招：展示你删掉了什么，取舍比功能更显专业，也更容易引发回复。

4. **给广告 MCP 服务器加事件推送后学到的事**
链接：http://dev.to/toffu_ai/mcp-events-in-chatgpt-and-claude-code-what-we-learned-adding-them-to-an-ads-mcp-server-368l
讲了什么：实测 MCP 事件在 ChatGPT（只支持 webhook）与 Claude Code（本地终端 beta、无公网 URL 接不了 webhook）的差异，公开自家三种事件和五条做法。
为什么有效：「规范定义 → 两家对照 → 自家决策 → 还缺什么」，坦承未完成反而让已完成部分可信。
可以直接借的一招：新功能实测用「官方怎么说 / 我测到什么 / 还没测通什么」三段式，第三段不要藏。

5. **当 agent 省略了你封锁的那个参数，会发生什么？**
链接：https://dev.to/pumadracon/what-happens-when-an-ai-agent-leaves-out-the-parameter-you-blocked-4c69
讲了什么：Claude Code 2.1.352 新增参数级权限后，作者搭缺陷 MCP 服务器实测：封了 env:prod，传空对象 {} 仍落到生产（服务器侧已验证，端到端未验证，作者已标注）。
为什么有效：问题具体到能立刻代入，证据是三行可复现日志，结尾给可照抄修复和五输入测试表。
可以直接借的一招：安全帖写成最小实验，复现成本越低越容易被跟做。

6. **用 Python 从零搭 LLM 评测框架：13 步、80 分钟**
链接：https://tech-insider.org/llm-evaluation-harness-python-13-steps-80-min-2/
讲了什么：约 500 行 harness，JSONL 用例、四种确定性评分器加 LLM judge、mock 免 key 跑通、按每个正确答案的成本计价、可接入 CI。
为什么有效：时效钩子加明确承诺（80 分钟、约 1–3 美元、无 key 跑前 12 步），且主动声明不发布三模型排名。
可以直接借的一招：教程先给「时间 + 花费 + 无账号能跑到哪」三件套，再说清自己不测什么。

7. **Eric S. Raymond 在 X 上反对开源项目一刀切封禁 AI**
链接：https://x.com/esrtweet/status/2133715280073244967
讲了什么：开源元老称全面禁止 AI 开发「极其愚蠢」，主张 AI 也放大代码审查，背书 Debian 只看补丁质量的标准；据报道 12 小时约 6,854 赞、235K 浏览。
为什么有效：身份反差是钩子，论证不站队而给替代方案，正反双方都能引用。
可以直接借的一招：争议话题别只表态，引用一个真实项目的现行规则当锚点。
