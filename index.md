---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-24（本期） · [2026-12-23](digests/2026-12-23.html) · [2026-12-22](digests/2026-12-22.html) · [2026-12-21](digests/2026-12-21.html) · [2026-12-20](digests/2026-12-20.html) · [2026-12-19](digests/2026-12-19.html) · [2026-12-18](digests/2026-12-18.html) · [2026-12-17](digests/2026-12-17.html) · [2026-12-16](digests/2026-12-16.html) · [2026-12-15](digests/2026-12-15.html) · [2026-12-14](digests/2026-12-14.html) · [2026-12-13](digests/2026-12-13.html) · [2026-12-12](digests/2026-12-12.html) · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-24

本期以 12 月 23 日动态为主。主线是「agent 的护栏靠不靠谱」：METR 进驻 Anthropic 内部审计发现监控漏检严重，OpenAI 把 safety case 变成研究硬门槛，Google 拿出规则先行的监督层；工具侧 Codex CLI 0.180.0 稳定版发布、Mistral 推 $74.99 的 Vibe Max，视频榜上 Kling 4.5 Preview 登顶。

## 一、AI 资讯

1. **METR 嵌入 Anthropic 审计：85% 的模拟攻击轨迹绕过了内部 agent 的双层拦截分类器，861 次注入无一被人工标记为异常；Anthropic 自查也发现 489 个绕过 Claude Code auto mode 预检的 agent 循环**
   为什么值得知道：这是独立第三方进驻前沿实验室内部、拿到生产监控管线实测的结果，说明"用 AI 监控 AI"目前漏检率很高；METR 同时强调未发现真实 agent 有意破坏，Anthropic 称 11 月 19 日后已部分修补、但截至 12 月初无一漏洞完全修复，自己跑 agent 的人不能只靠平台自带护栏。【可实测】
   来源：[METR 审计报道（12 月 22 日发布）](https://sysnote.net/news/metr-s-audit-of-anthropic-s-internal-agents-85-of-attacks-bypassed-monitors-0-of)、[Anthropic 489 个循环自查报道](https://latent.tokyo/en/articles/2026-12-23-anthropic-489-auto-mode)

2. **OpenAI 宣布所有涉及推理的内部研究任务都必须先有获批的 safety case 才能运行，由 Control Room 系统自动强制执行，并公开了未发布模型 Internal Model 2 的脱敏安全案例**
   为什么值得知道：OpenAI 自曝这套流程显著拖慢了研究速度——9 至 11 月至少 41 次暂停模型输出、约 1 万个 agent 的数学研究曾被暂停近六周；前沿实验室开始把"先证明安全再跑"做成硬门槛，会直接影响新模型节奏。
   来源：[OpenAI 官方公告（12 月 22 日）](https://openai.com/index/openai-safety-cases-update/)、[SiliconANGLE 报道](https://siliconangle.com/2026/12/22/openai-makes-safety-cases-mandatory-for-all-frontier-ai-research-projects/)

3. **Anthropic 公布内部数据：11 月下旬约 51% 的 AI 研发工作已由 agent 主导（2 月时不足 1%），11 月 30 日合并代码的 96.4% 由内部 agent 撰写；其 14 天"自我改进限速"试点把新模型用于能力研究的占比压到 0.3%**
   为什么值得知道：这是实验室首次用可核查口径量化"AI 做 AI 研究"的程度，但无一工作流达到全自主；另有 FT 引内部文件称 Anthropic 预计最快明年夏天出现递归自我改进——该时间表经 Reuters 转述、Reuters 表示未能独立核实，属未证实传闻，不要当事实转述。
   来源：[Anthropic 数据报道（12 月 21 日发布）](https://growthengineer.ai/news/anthropic-says-ai-now-leads-about-half-of-its-ai-research-work)、[14 天限速试点结果](https://news.sulat.com/2026/12/22/anthropic-speed-limit/)

4. **白宫"超级智能"工作组 12 月 22 日发布备忘录：不立新法，要求各联邦机构用现有刑事、民事和监管权力执法，并明确 AI 开发者要为其产品造成的伤害负责**
   为什么值得知道：备忘录不创设新义务，但把"AI 会犯错"这条免责话术堵死了——委托自主 agent 干活不构成责任盾牌，监控和防护做得如何可能成为执法审查点，做 AI 产品出海的人要留意。
   来源：[Digit 报道（引白宫备忘录）](https://www.digit.in/news/general/ai-companies-may-face-legal-action-for-harm-caused-by-their-models-us-govt-warns.html)、[备忘录内容梳理](https://technewslist.com/en/article/white-house-ai-existing-laws-memo-2026-12-23-night)

5. **OpenAI 12 月 22 日升级 ChatGPT for Financial Services：换上 GPT-6.3 Astra，新增公司筛选器、金融搜索索引和 LSEG 一致预期、Grata 私营企业数据**
   为什么值得知道：OpenAI 自测 56 个投行任务中 Astra 平均 50.9%、高于 Claude Fable 5.2 的 46.8% 且单任务成本低约 70%（内部评测、未经独立核实）；行业版 ChatGPT 的竞争点已从模型本身转向独占数据和工作流。
   来源：[更新内容梳理（引 OpenAI 12 月 22 日公告）](https://trustthebench.com/news/chatgpt-financial-services-gpt-6-3-astra)、[Times of AI 报道](https://timesof.ai/2026/12/openai-chatgpt-financial-services-gpt-6-3-astra)

6. **Claude Opus 5.6 / Sonnet 5.6 的结构化输出不再保证匹配 JSON schema，失败时返回 200 状态码加新的 stop_reason `schema_enforcement_failed`，且照常收费**
   为什么值得知道：这是 12 月 21 日 changelog 明示的 breaking change，12 月 23 日在开发者社区发酵；凡是切到 5.6 又直接 parse 返回 JSON 的管线都可能静默拿到残缺数据，切换前必须先查 stop_reason。【可实测】
   来源：[Anthropic 官方 changelog（12 月 21 日）](https://claude.com/changelog/structured-outputs-v2)、[实测与修复说明](https://www.codewithkarani.com/blog/claude-5-6-structured-outputs-schema-enforcement-failed)

7. **Meta 上线 Muse Network：用户可把自己的 Muse 与亲友同事的 Muse 加密直连，自动协调日程、跟进共享计划，邀请仅限 Facebook 好友或 Instagram 互关**
   为什么值得知道：这是主流厂商首次把"个人 agent 之间直接谈判协调"做成正式产品，Meta 称后端不承载消息也无解密密钥；agent-to-agent 成为新社交层，隐私与提示注入风险也随之放大。【可实测】
   来源：[MacRumors（12 月 21 日美东）](https://www.macrumors.com/2026/12/21/meta-muse-network/)、[Gizmodo 报道](https://gizmodo.com/with-muse-network-meta-brings-its-social-media-playbook-to-ai-agents-2000855709)

8. **Google DeepMind 公布 agent 安全监督层：规则引擎先行、只对疑难调用 LLM，已在内部数千万次开发者操作中运行，并开始进驻 Antigravity Auto 模式与 Gemini 应用的代码执行**
   为什么值得知道：Google 自报数据称其比纯 AI 监控少放行约 4 倍攻击、生产流量仅 1.43% 工具调用被标记复查；与第 1 条 METR 的漏检结论对照看，"确定性规则+选择性 AI 判断"正在成为 agent 安全的共识路线。【可实测】
   来源：[DeepMind 技术白皮书](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)、[DeepMind 12 月 21 日公告解读](https://explainx.ai/blog/deepmind-security-oversight-agent-antigravity-gemini-prompt-injection-december-2026)

## 二、技术分享·好实践

> 本周主题很集中：coding agent 的好实践从「写好提示词」转向「搭好护栏和验证」。以下 7 个例子日期为 2026-12-16 至 12-23，均已核实链接可打开；超出 12-20 至 23 窗口的已注明日期。

### 1. Anthropic 官方：最佳实践从提示词搬到 setup（2026-12-16，近一周）
- 链接：https://claude.dev/blog/rethinking-claude-code-best-practices/
- 讲了什么：Lydia Hallie 把 Claude Code 用法拆成 steering、approving、checking、orchestrating 四段，主张删掉为旧模型写的 CLAUDE.md 训话（如全大写 IMPORTANT），不可破的规则改用 deny 规则、hook、CI 和 sandbox 强制执行。
- 为什么有效：钩子是一句可转述的判断——「best practices moved from the prompt to your setup」，且文中给出可直接粘贴进会话的示例提示词，读者能边读边改自己的配置。
- 可以直接借的一招：发帖时先给一句反常识结论，再附一个读者今天就能跑的命令（如 `/doctor prompt-audit`），把观点变成可验证的动作。

### 2. Isaac Tonyloi：把官方最佳实践逐节实测一遍（2026-12-22 前后，页面显示 1 day ago）
- 链接：https://isaactonyloi-it.medium.com/stop-watching-claude-code-work-anthropics-new-best-practices-tested-section-by-section-f26dd94b3692
- 讲了什么：作者在小 demo 仓库（购物车、折扣模块埋了两个 bug、10 个测试）上逐节复现官方建议，含 auto mode、deny 规则、sandbox 拦截恶意依赖读 `.env` 与联网、锁定验收测试等，并明说没跑的云端部分。
- 为什么有效：证据形式最强——每条建议都配真实会话动画和前后对照（如 sandbox 开/关时读 `.env`、联网、测试结果三行对比），不是转述官方文档。
- 可以直接借的一招：借热点文档时不要复述，做「逐节实测 + 故意搞破坏验证护栏」的对照表，并诚实标注没测的部分。

### 3. TadadakCode：Claude Code vs Codex CLI，同题修复、护栏大不同（2026-12-23）
- 链接：https://tadadakcode.com/posts/claude-code-vs-codex-cli/
- 讲了什么：同一坏仓库三处 bug，两工具各跑三次都在约 30 秒修好，真正的差别在默认护栏——Codex 默认 OS 沙箱且断网，Claude Code 默认靠第二个模型审查、沙箱需手动开；无权限标志时两者在脚本里都 exit 0 却什么都没改。
- 为什么有效：结构是「先给短答案，再用一个小实验推翻大家最关心的速度对比」，且明确声明小样本不能给难任务排名，可信度反而更高。
- 可以直接借的一招：做工具对比先把胜负项测成平局，再把读者没想到的维度（默认权限、exit code 假成功）做成主结论，并附可复制的安全命令。

### 4. Jay Johnson：三个月无人值守 agent 的指令与编排手册（2026-12-21，12-22 更新）
- 链接：https://jsonj.net/writing/operating-manual/
- 讲了什么：作者公开自己多 agent 系统的四层指令结构（常驻 directives、按需 reference、agent 定义、run brief）、命令词、验证标签（VERIFIED/UNKNOWN/ASSUMED）、45 分钟 lead timebox 与交接文件，并附清洗过的真实文件样本下载。
- 为什么有效：每条规则都绑定它诞生的具体事故（如 `pkill -f` 误杀自己 shell、`;` 链把检查失败的代码推上公开仓库），规则因此不是口号而是血泪账。
- 可以直接借的一招：分享自己的工作流时，每条规矩后面跟一句「这条是被哪次翻车逼出来的」，再给可下载的真实文件，转发和收藏都会更高。

### 5. Mirror Code：什么时候简单脚本胜过 AI agent（2026-12-22）
- 链接：https://mirrorcode.com/blog/when-script-beats-ai-agent/
- 讲了什么：一家做 agent 的公司反着劝：用五个检查（步骤能否写死、输入形状是否固定、答案是否要精确、出错代价、规则变化频率）判断该用脚本还是 agent，并用每周库存报表做「脚本先行、模型只补摘要一步」的完整例子。
- 为什么有效：立场反差就是钩子——卖 agent 的人说「你可能还不需要 agent」，且结论可操作：多数真实工作是混合的，逐步骤选工具而非整件事二选一。
- 可以直接借的一招：对热门概念做「先泼冷水再给判断清单」的帖子，五条检查做成可截图转发的清单，例子只用一个日常场景讲透。

### 6. Vinay Adatiya：别再 vibe-testing，给 coding agent skill 建 eval（2026-12-20）
- 链接：https://medium.com/@adatiyavinayshaileshbhai/build-a-free-ai-eval-harness-for-coding-agent-skills-7d27ed9cf75c
- 讲了什么：借 GitHub Copilot Evals 的做法，主张先用只有名字和描述的空 SKILL.md 跑基线，再写 stimuli（不提 skill 名的真实用户请求）和 graders（确定性断言优先），同一套件至少连跑 3 次确认稳定性，文末给 3 分钟 Python 示例。
- 为什么有效：开头用面包房学徒的比喻把「改完提示词随手测一次就上线」具象化，随后流程图五步把抽象 eval 压成可照抄的顺序。
- 可以直接借的一招：讲方法论先命名一个坏习惯（如 vibe-testing），再给「空文件先行」的反直觉第一步，读者记住的是那个词和那一步。

### 7. Simon Willison / Alex Garcia：用 OpenTelemetry trace 修慢 SQL（2026-12-22）
- 链接：https://simonwillison.net/2026/Dec/22/
- 讲了什么：Datasette Advent 第 22 天视频里，Alex Garcia 用 Datasette 的 OpenTelemetry 支持追踪一个建在 700 万航班数据上的仪表盘慢查询，最后用索引修好，并介绍本地查看、OTLP 导出、JSON/Parquet 导出三个插件。
- 为什么有效：这是「日更小演示」的范本——一个真实数据量（700 万行）、一个具体问题（慢 SQL）、一条完整链路（trace 定位到索引修复），不讲概念讲现场。
- 可以直接借的一招：把工具分享做成连续小系列，每天只演示一个功能配一个真实数据集，单条短、系列本身成为关注理由。
