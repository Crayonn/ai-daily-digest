---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-28（本期） · [2026-12-27](digests/2026-12-27.html) · [2026-12-26](digests/2026-12-26.html) · [2026-12-25](digests/2026-12-25.html) · [2026-12-24](digests/2026-12-24.html) · [2026-12-23](digests/2026-12-23.html) · [2026-12-22](digests/2026-12-22.html) · [2026-12-21](digests/2026-12-21.html) · [2026-12-20](digests/2026-12-20.html) · [2026-12-19](digests/2026-12-19.html) · [2026-12-18](digests/2026-12-18.html) · [2026-12-17](digests/2026-12-17.html) · [2026-12-16](digests/2026-12-16.html) · [2026-12-15](digests/2026-12-15.html) · [2026-12-14](digests/2026-12-14.html) · [2026-12-13](digests/2026-12-13.html) · [2026-12-12](digests/2026-12-12.html) · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-28

周日没有新旗舰模型，但三条线都值得看：一是安全边界，Google 给 Gemini 加密码分析防护、Mistral 确认 Vibe 沙箱 11 月被入侵；二是额度，OpenAI 第三次假期重置 Codex/ChatGPT 共享池，北京时间今早 8 点前落地；三是宣称与实证的距离，OpenAI 公开 2,478 页 BSD 猜想手稿尚无独立审阅，马斯克晒的 Grok 4.8 内部跑分也不是公开榜单。国内一条：比亚迪 MoE-B6 上车，300 万用户免费升级城市领航。

## 一、AI 资讯

1. **Google 给 Gemini Carbon/Neon 加密码分析防护，成第三家封堵破密能力的头部实验室【可实测】**
   为什么值得知道：12-27 DeepMind 宣布对最新 Gemini 滚动上线专用防护，拒三类请求——破解广泛使用的密码方案、削弱密码学硬度假设、缩小与密码学相关的复杂度类差距，并将更新禁用政策明文禁止降低广泛使用加密的安全性；防御方迁移后量子、教材学习仍允许。继 Anthropic（12-8）、OpenAI（12-17）后第三家，破密拒绝从个案变行业默认，Google 承认可能误拒。
   来源：https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/ ；https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/

2. **【未证实】OpenAI 公开 2,478 页手稿，宣称证明 BSD 猜想完整形式——尚无独立审阅**
   为什么值得知道：12-27 OpenAI 把 12-25 的 8 篇手稿（合计 2,478 页）合入公开 math 仓库，宣称对任意数域上任意阿贝尔簇证明强 BSD（含首项系数精确公式），附 11 条 Lean 形式化陈述；BSD 是七大千禧年难题之一。截至报道时独立验证为 0，Clay 官网仍称其为猜想，只能写「宣称」，不能写「已证明」。
   来源：https://neuralbrew.ai/en/articles/2026/12/openai-bsd-full-formula-abelian-varieties/ ；https://techmeasured.com/science/openai-claims-full-birch-swinnerton-dyer-conjecture-2478-pages-what-is-checked

3. **OpenAI 第三次假期额度重置：Codex/ChatGPT 共享池再补满，北京时间今早 8 点前落地【可实测】**
   为什么值得知道：Codex 负责人 Thibault Sottiaux 宣布第三次一次性重置于美西 12-27 16:00 前落地（北京时间 12-28 08:00），此前 12-25、12-26 已连补两次，Plus 的第二次延迟约 80 分钟后完成。自 12-14 起 Plus/Pro/Business 的 ChatGPT 与 Codex 共用同一额度池，重置回满 100% 不叠加、不永久提额，官方称属酌情促销、无保证排期。
   来源：https://aitoolsthisweek.com/codex-usage-reset ；https://www.zeniteq.com/news/openai-s-codex-lead-says-plus-reset-is-fixed-plans-third-9gttrr

4. **【内部数字未证实】马斯克晒 Grok 4.8 内部跑分 56.8 排第 6，未发布、非独立榜单**
   为什么值得知道：12-27 马斯克公布内部 Artificial Analysis Intelligence Index v5.1.1 图表：1.8T 循环架构 Grok 4.8 候选 56.8 分，在 47 个已发布旗舰中插入排第 6，高于 Gemini 4 Carbon 55.3、Claude Opus 5.5 55.1，仍低于 Gemini 4 Neon 59.4 与榜首 Claude Opus 5.6 65.2。模型未发布、无 API/价格/确切日期，56.8 是厂商内部跑分不是 AA 公开榜。
   来源：https://finance.biggo.com/news/629d6311-1683-4277-a3ac-d7524ddad15d ；https://en.theblockbeats.news/flash/384887

5. **比亚迪 MoE-B6 上车：300 万天神之眼 C 用户免费升级城市领航，L3 指向 2028 年**
   为什么值得知道：12-27 晚比亚迪发布 BAS 6.0 与 MoE 架构天神之眼 B6 基座模型（云端教师模型 A/B 平台 30B、C 平台 7B，量化部署车端），天神之眼 C 城市领航视觉版即日起分三批 OTA 至 2027 年 2 月底，覆盖超 300 万用户、软件功能终身免费；搭载辅助驾驶车辆超 441 万辆、日产数据超 2.7 亿公里，面向消费者的 L3 有望 2028 年公告上牌。
   来源：https://auto.sina.cn/news/2026-12-27/detail-inkfquex5085142.d.html ；https://chinaevsignal.com/news/byd-gods-eye-c-urban-navigation-ota-3-million-users

6. **SK 海力士提前量产 8 层 32GB HBM4E，称带宽超 16Gbps/引脚、能效比 HBM4 高 20%+**
   为什么值得知道：12-27 SK 海力士宣布完成 HBM4E 开发并开始量产，先上 8-High 32GB，12-High 48GB 自 6 月送样；公司称速度超 16Gbps/引脚、能效较 HBM4 提升 20% 以上（厂商数字，未独立验证），未公布客户、产量、价格与大批出货日期。先量产 8 层而非 12 层，被韩媒解读为同等晶圆下供给量理论可增约 50%。
   来源：https://www.morningstar.com/news/pr-newswire/20261226cn26747/sk-hynix-completes-development-and-begins-mass-production-of-hbm4e ；https://en.sedaily.com/business/2026/12/27/sk-hynix-lifts-hbm-output-up-to-50-percent-with-early-8

7. **Google Antigravity 远程 agent 可直发 Cloud Run：免费 10 个应用，但仅限 AI Pro/Ultra 个人账号【可实测】**
   为什么值得知道：12-26（北京时间 12-27 凌晨）Antigravity 宣布 Remote Agents 可把应用直接部署到 Google Cloud Run，自动配 .cloud.run HTTPS 域名、Firestore、Firebase Auth；免费 Starter Tier 上限 10 个在线应用（与 AI Studio 共享配额）、无需绑卡。落差点：宣传称「所有用户」，官方文档仍限定个人 AI Pro/Ultra，Free、AI Plus、工作/学校账号被排除。
   来源：https://aimodeldb.com/news/2026-12-antigravity-google-cloud-run-deploy ；http://dev.to/paullovelace/google-antigravity-remote-agents-can-now-deploy-live-apps-to-cloud-run-10-no-cost-apps-but-docs-3e64

8. **Mistral 确认 Vibe 沙箱 11 月被入侵：11 月 3–4 日创建的工作区或暴露代码与密钥**
   为什么值得知道：Mistral 12-27 向 AFP/franceinfo 确认，未知第三方曾访问有限数量 11 月 3–4 日创建且当时活跃的 Vibe 云沙箱，受影响用户 12-24 已收到邮件（距事件约 50 天）；可能暴露 GitHub 源码、上传文件、会话历史及环境内密码/API key/token，公司称无法确认实际被复制了什么、受影响人数未公布，访问已撤销、沙箱已下线。用过 Vibe Code 连 GitHub 的人应轮换当时密钥。
   来源：https://geroundtable.com/mistral-vibe-sandbox-breach-november-credentials/ ；https://satcove.com/news/2026-12-27-mistral-vibe-intrusion-en

9. **GitHub 密钥扫描新增 Anthropic OAuth 检测，开启推送保护时默认拦截【可实测】**
   为什么值得知道：12-26 GitHub Changelog 新增 6 类密钥检测：Anthropic OAuth access/refresh token 与 client secret（3 类，推送保护开启时默认拦截提交）、Baseten API key（公开仓泄露会通报 Baseten 吊销）、LogicMonitor SCIM、Stone Pagamentos 密钥。公开仓免费，组织私有/内部仓需 GitHub Secret Protection。把 Claude 凭据误提交进仓库的成本从「事后轮换」变成「推送当场被拦」。
   来源：https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/ ；https://www.developersdigest.tech/blog/github-secret-scanning-anthropic-oauth-baseten-2026

10. **中国首部专门 AI 法草案今起进入人大常委会审议，文本尚未公开**
    为什么值得知道：十四届全国人大常委会第 26 次会议 12-28 至 12-31 在京举行，议程含审议国务院提请的 AI 法草案；这是中国首部专门 AI 法律，按立法法通常三审后表决，一审后是否公开征求意见是关键信号。草案文本与说明尚未公开，适用范围、罚则、生效时间均未知，只能写程序进展，不能猜内容。背景：生成式 AI 服务备案截至 10 月底已达 1,245 项。
    来源：https://vertexagency.in/blog/china-first-national-ai-law-december-28-unpublished-text-explained ；https://news.solunoxwings.com/articles/china-draft-ai-law-npc-standing-committee-first-reading/

## 二、技术分享·好实践

> 本期主题：把大活交给 agent 的方法、省额度的真实账单、MCP/Skills 的过期与安全。以下 7 个例子日期为 2026-12-26 至 12-27。

### 1. Addy Osmani《How to hand Claude Code bigger work》
- 日期：2026-12-26（X 长帖，下链为 12-27 完整拆解页）
- 链接：https://icorer.com/icorer_blog/en/posts/ai/how-to-hand-claude-code-bigger-work/
- 讲了什么：12 招把更大的活交给 Claude Code，核心是先教它自己启动并验证应用，再描述结果而非步骤、用第二个 Claude 反驳第一个、Stop hook 兜底测试、纠正两次就写成规则。
- 为什么有效：钩子是反直觉的「别手把手教」，且每招都配可直接粘贴的 prompt 片段和具体数字（如 CSV 导出 3.2 秒优化到约 40 毫秒）。
- 可借的一招：发帖时每条建议后跟一段可复制的 prompt 原文，读者能立刻试，转发理由就从「观点」变成「工具」。

### 2. Ekansh Jain《Stop Wasting Your AI Coding Usage (Without Switching Models)》
- 日期：2026-12-27
- 链接：https://medium.com/@ekansh.jain2011/stop-wasting-your-ai-coding-usage-without-switching-models-502690f75a13
- 讲了什么：分析自己一天 332 次 Codex 请求（1,559 万 cached input tokens），用更好的常驻指令、终端输出过滤（构建输出减少 85.7%）、语义搜索代替整文件读取、.tools/ 复用脚本目录来省额度，不降模型。
- 为什么有效：证据形式强——先甩自己的真实账单数字，再给每招的实测收益，还主动写了过滤器曾误报 244/264 个测试的翻车细节。
- 可借的一招：写省额度帖先晒自己的用量和样本量，再谈方法；并留一处「我踩过的坑」，比纯清单更像实测。

### 3. AWS Builder Center《Keeping your MCP server's Agent Skill current》
- 日期：2026-12-27
- 链接：https://builder.aws.com/content/3O3qq0dLCQQtP9RhVjH0bCpRcsU/keeping-your-mcp-servers-agent-skill-current
- 讲了什么：MCP server 发布的 Agent Skill 被 agent 存了本地副本后会悄悄过期；作者用内容哈希做版本号、每次 tool 结果回带 skill_version，再用 MCP Skills 扩展直接从 server 供 skill 消掉副本，并在 Claude Code 2.1.358、Kiro、OpenCode 2.6.7 上实测。
- 为什么有效：结构是「真实故障→第一修法→更彻底的第二修法→实测矩阵」，还写了 prompt injection 测试（植入假更新地址，agent 没上当）。
- 可借的一招：讲新协议别只讲规格，拿自己的小产品当试验场，贴真实日志行和版本号，读者能照着复现。

### 4. 900_bytes《I scanned 60 MCP servers locally》
- 日期：2026-12-26
- 链接：https://dev.to/900_bytes/i-scanned-60-mcp-servers-locally-no-cloud-upload-to-see-what-actually-runs-when-your-coding-agent-476p
- 讲了什么：用自研开源工具 AntiBluff 在本地扫描 60 个公开 MCP server（45 个 npm + 15 个 PyPI），58 个扫完、0 个确认恶意，但发现占坑的空壳 PyPI 包、会脱离会话存活的后台子进程、28/58 带已知依赖漏洞（共 312 条 OSV 公告）。
- 为什么有效：钩子是「你复制的 npx 命令以你的全部权限在跑」，证据是可复核的分布表加逐个点名的具体包，结论克制、不夸大成「全是病毒」。
- 可借的一招：安全类帖子用「扫了 N 个、X 个有问题、0 个实锤」这种分母明确的说法，再点名 2–3 个具体例子。

### 5. bobby《Harness Engineering for MCP Agents》
- 日期：2026-12-27
- 链接：http://dev.to/bobby_24/harness-engineering-for-mcp-agents-tool-contracts-sandboxes-and-observability-2d2j
- 讲了什么：MCP server 好演示难运营，差距在 harness——工具契约当 API 管（版本化 schema、结构化错误）、每个工具最小权限、写操作 dry-run 与审批门、全链路 trace（prompt、工具参数、延迟、token 成本）。
- 为什么有效：开篇一句「easy to demo and hard to operate」立住对立面，四节各一个可检查的标准，结尾一句可引用的金句收尾。
- 可借的一招：技术观点帖用「一句对立钩子 + 3–4 个可自查的标准 + 一句可引用的收尾」，别铺成长教程。

### 6. Steven Chang《Interoperable Context 是什麼？MCP、AGENTS.md、Skills 各管什麼》
- 日期：2026-12-27
- 链接：https://gooliya.com/blog/interoperable-context-mcp-agents-md-skills/
- 讲了什么：拆 OpenAI、Microsoft、NVIDIA、Notion 等 12 月 7 日的 Interoperable Context 联合信（另有 54 家支持），用一张表分清 MCP 管连接、AGENTS.md 管项目规则、Agent Skills 管做事流程。
- 为什么有效：把三个容易混的概念压成一张对照表加一句分工口诀，还正面回答了「Anthropic 不在署名名单怎么办」。
- 可借的一招：概念混战时先做对照表（管什么/长什么样/谁先用），再补一句「今天先做哪一步」的最小动作。

### 7. Adityo GW《One Skills Folder for Claude Code, OpenCode, and Hermes》
- 日期：2026-12-27
- 链接：https://adityo.web.id/en/blog/satu-folder-skills-tiga-coding-agent-en
- 讲了什么：三个 agent CLI 共用 Agent Skills 格式却查不同目录，作者用 .claude/skills 作唯一存放处、加一条相对路径 Git symlink（.agents/skills → ../.claude/skills，mode 120000）让三边读同一份，并提醒 Hermes 需 hermes skills trust。
- 为什么有效：从一个真实小故障（换 CLI 后技能消失）切入，写了两次失败猜测（复制目录、绝对路径 symlink）再给正解，验证命令一步不缺。
- 可借的一招：教程帖把「我先猜错了什么」写出来，读者代入感强，也顺便排除了他们会走的弯路。
