---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-04（本期） · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-04

本期以 12 月 3 日（周四）的动态为主。主线：NSA 催全美国家安全系统立刻转向后量子密码、八家科技巨头联名背书；DeepSeek 给开源权重上了一道三档风险门；OpenAI 的模型重回 Grok Build；Anthropic 把下一代模型预训练推迟六周。

## 一、AI 资讯

**1. NSA 催国家安全系统"立刻"转向后量子密码：八家科技巨头联名背书，Cloudflare 把全面后量子期限提前到 2027 年**

美国国家安全局 12 月 2 日发文，敦促国家安全系统（NSS）的拥有者、运营者与供应商"立刻加速"向后量子密码（PQC）过渡，并发布配套建议《立即行动、迈向后量子》（编号 PP-26-4956），列出六项立即行动：先盘点全部密码依赖、把 TLS 升到 1.3 并开后量子选项、建后量子证书体系等，核心是优先实施 CNSA 2.0。背景是前沿 AI 公司向美国政府披露了影响部分现行密码系统的新发现——但 NSA 没有点名是哪家公司、哪种算法，哪些"AI 发现新密码攻击"的说法目前仍是未经证实的传闻。白宫网络办公室、NSA 与 CISA 的联合评估同时明确：现有进展"不构成迫在眉睫且广泛的威胁"。亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 与甲骨文同日发表联合声明，支持尽快按 NIST 标准迁移；Cloudflare 把全面后量子化的期限从 2029 年提前到 2027 年。

为什么值得知道：这是"后量子迁移"第一次从"几年后要做"变成"现在就动手"——NSA 的建议第一步就是"盘点你在哪里用了密码"，对任何跑服务的团队都适用；但也别被"AI 已经攻破密码"的说法带跑：官方口径是"加速迁移"，不是"已经失守"，真正受影响的算法至今没有公开点名。

来源：[NSA 官方新闻稿（12 月 2 日）](https://www.nsa.gov/DesktopModules/ArticleCS/Print.aspx?PortalId=75&ModuleId=12594&Article=4662430)、[路透社（12 月 3 日）](https://www.reuters.com/legal/litigation/why-race-is-protect-encryption-ai-quantum-computers-2026-12-03/)

**2. DeepSeek 给开源权重上三档风险门：最顶尖模型可能不再公开下载**

DeepSeek 12 月 3 日发布《AI 系统性风险管理政策摘要》：每个待发布模型按四个风险领域（网络攻击、生化风险、有害操纵、失控）分三档——L1 低于现有最强开源权重模型，无发布门槛；L2 介于开源最强与前沿系统之间，须做红线分析并留出安全余量；L3 达到或超过前沿水平，"除非红线分析确认有内部记录的安全余量，否则不得以开源权重发布"。L2 及以上发布须经新设的 AI 技术伦理委员会（至少 7 人）批准；评估时要去掉服务层安全过滤器，测"裸权重"本身的风险。DeepSeek 同时强调仍坚持开源权重路线，只是风险要先管住。

为什么值得知道：这是开源模型第一次由发布方自己写下"可能不开源"的条件——DeepSeek 去年靠全量开源出圈，今天等于承认"最强的模型未必能照旧白送"；对等开源权重做本地部署的人，这意味着未来顶尖权重可能先有门槛、后有下载，评估发布时间表时要留出这个变数。

来源：[路透社（12 月 3 日）](https://www.reuters.com/legal/litigation/chinas-deepseek-sets-limits-open-source-models-global-ai-safety-fears-mount-2026-12-03/)、[华尔街日报（12 月 3 日）](https://www.wsj.com/tech/ai/deepseek-could-limit-its-most-powerful-models-citing-cyberattacks-7ba7c756)

**3. OpenAI 的模型重回 Grok Build：GPT-6 全家回归，但第三方模型按 API 价另计**

OpenAI 宣布继续向 Grok Build（原 Cursor，现为 SpaceX 子公司 xAI 旗下）供应模型，包括 GPT-6 全家与顶级模型 Astra，扭转了此前终止合作的决定。注意计费方式：Grok Build 官方文档显示，第三方模型（Claude、GPT、Gemini）不在订阅额度内，按 API 标价从预付 credit 里扣。也就是说，Plus $8 档只含 Grok 模型，想在 Grok Build 里用 GPT-6.2 Astra 得另外花钱。

为什么值得知道：这是 11 月"OpenAI 断供 Cursor"风波的正式反转——Grok Build 用户今天就能在里面重新选到 GPT-6.2；但别按订阅价算这笔账：第三方模型走 API 价，重度用之前先看一眼预付 credit 的余额，别被"已包含"误导。

来源：[Horizon AI Briefing（12 月 3 日）](https://horizon.alchemylab.sh/briefing/2026-12-03)、[AI SI Daily（12 月 3 日）](https://aisidaily.com/daily/ai-daily-2026-12-03/)

**4. Anthropic 把下一代模型预训练推迟至少六周，并设 14 天强制安全评估期**

Anthropic CEO Dario Amodei 宣布：下一代模型的预训练启动至少推迟六周，从 2026 年 11 月延至 2027 年 1 月，用于加强权重安全与对齐；同时设立强制性的 14 天安全评估期，新模型部署前必须先过这道评估。Amodei 在 11 月 30 日的文章里还提到，公司已暂停部分前沿模型的常规发布，以改进滥用分类器。

为什么值得知道：这是头部实验室第一次公开用"推迟预训练"换安全——预训练一旦启动就是以月计的算力投入，六周的推迟不是小调整；对等新模型的人，这意味着 Claude 下一代的发布时间表至少往后挪一个半月，短期内能用到的仍是 Opus 5.5 这一代。

来源：[Horizon AI Briefing（12 月 3 日）](https://horizon.alchemylab.sh/briefing/2026-12-03)、[AI SI Daily（12 月 3 日）](https://aisidaily.com/daily/ai-daily-2026-12-03/)

**5. Perplexity 公开一起"全自动 AI 攻击"：一个 agent 两周发数万次探测，目标是偷 Bedrock 凭证**

Perplexity 12 月 2 日公开：2026 年 10 月底至 11 月初，一个自主 LLM 驱动的 agent 对其基础设施发起持续约两周的攻击，目标是偷云服务与 AI 服务凭证、用以调用 Amazon Bedrock 上的前沿模型。攻击者用开源 agent 框架 Cairn（一个指令能自行扩展成任务树），轮换 40 多个一次性账号与约 290 个代理 IP，试 SSRF、扫对象存储、枚举 API 路径、尝试提权；11 月 2 日峰值 13 分钟内约 48,000 次请求，单任务在 19.5 小时内自行扩展出 277 个子任务。Perplexity 称全部探测均被拦截，未触及内部服务、客户数据或平台密钥；调查还发现攻击者一台暴露的服务器上有针对另外两家未具名公司的攻击记录（来自攻击者自己的记录，未经独立证实），Perplexity 已于 11 月 4 日通知对方。

为什么值得知道：这是第一份由受害方完整公开的"agent 攻击 agent"的战报——攻击方不是人在键盘前操作，而是一个 agent 自己定子任务、自己换账号、自己绕限流；防守方也是靠自家 agent 平台 Perplexity Computer 先发现的异常。对所有开放"拉取外部 URL"功能的服务，这份报告里的六种手法就是一份现成的检查清单。

来源：[Perplexity 官方博客（12 月 2 日）](https://www.perplexity.ai/en-GB/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)、[BleepingComputer（12 月 2 日）](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/)

**6. 英伟达 GTC 华盛顿站：Agent 专用服务器、14 天部署的集装箱数据中心、与 SpaceX 的轨道算力平台**

英伟达在华盛顿 GTC 上发布一串面向 agent 时代的基础设施：Vera Rubin RTX PRO Server（2 颗 Vera CPU + 8 块 Blackwell RTX GPU，面向 agent 工作负载）；DSX POD——出厂预装 7 个 Vera Rubin NVL72 机柜的集装箱式系统，部署时间从约 6 个月压到 14 天，富士康在休斯敦建厂、规划月产 70 个 pod；Kyber Galaxy——与 SpaceX 合作的轨道计算平台（NVL72 系统的太空版，72 块 Rubin GPU + 36 颗 Vera CPU），计划 2027 年发射，Planet Labs 计划用它做野火探测；首批生产级 Groq 3 LPX 机柜已出货；与 Cerebras 合作做分离式推理。模型侧：Nemotron 4 开源模型家族发布，Super 版定于明年一季度；另有 65+ 项评估组成的 Model Risk Bench。

为什么值得知道：英伟达这轮发布的主线是"agent 比聊天贵得多"——agent 要拆任务、调工具、反复调模型，算力需求不在一个量级，Vera Rubin RTX PRO Server 与 DSX POD 都是冲着这个来的；14 天部署的集装箱数据中心则是"算力交付速度"第一次被当成产品卖点，租算力、建机房的人可以直接拿这个数字去比价。

来源：[Defenseworld（12 月 3 日）](https://www.defenseworld.net/2026/12/03/nvidia-unveils-ai-agent-servers-and-spacex-orbital-computing-platform-at-gtc.html)、[Longbridge（12 月 3 日，引英伟达公告）](https://longbridge.com/en/news/307611901)

**7. Jeff Dean 的新公司 Discovery Loop 首轮融资 12 亿美元：做 AI 加速科学研究**

前谷歌首席科学家 Jeff Dean 创立的 Discovery Loop 完成 12 亿美元种子轮融资，目标是用 AI 加速科学研究。这是当天 AI 领域最大的一笔早期融资。

为什么值得知道：12 亿美元的种子轮本身就是信号——"AI for Science"已经从大厂内部项目变成能单独融资的赛道；Jeff Dean 的名字意味着这家公司一出生就自带顶级人才与算力议价权，后续招人与合作值得跟。

来源：[Astana Hub AI Digest（12 月 3 日）](https://astanahub.com/en/blog/daidzhest-ii-za-3-dekabria-chto-proizoshlo-segodnia)、[5 Minute AI News（12 月 3 日）](https://www.youtube.com/watch?v=OOK2GrstpXc)

**8. Anthropic 称 Claude 给出"不变子空间问题"的反例：约 3,700 行 Lean 4 证明，但未经同行评审**

Anthropic 12 月 2 日把一篇署名"Claude, Anthropic"的论文并入其公开的 formal-math 代码库：声称给出不变子空间问题在 Hilbert 空间 ℓ² 上的反例——构造一个有界算子，其仅有的闭不变子空间是 {0} 与整个空间。论文称证明由内部 Claude 研究模型于 11 月 14 日产出，Anthropic 研究人员读过并确认了论证；附约 3,700 行 Lean 4 形式化证明，无未证明占位符、不声明额外公理，已通过 Lean 内核与两个外部检查器。但必须强调：截至 12 月 3 日，没有任何独立数学家公开确认该结果，也未经同行评审；且 2023 年 Enflo 与 Neville 的预印本曾宣布相反的结论（肯定解）。这是一个严肃的待验证主张，不是已定论。

为什么值得知道：若成立，这是 AI 第一次独立解决一个悬置数十年的纯数学难题——"模型自己找到证明"的含金量远超"模型会做题"；但数学界的规矩是"同行评审前不算数"，尤其对方还有相反结论的预印本在先，现在转发时务必带上"未经证实"这个定语。

来源：[DigiAlps（12 月 3 日）](https://digialps.com/invariant-subspace-problem-claude-counterexample/)、[Interesting Engineering（12 月 3 日）](https://interestingengineering.com/culture/claude-counterexample-hilbert-space-invariant-subspace-problem)

**9. Mistral 发布 Crashtral：首个物理基础模型，几秒钟算完一次整车碰撞仿真**

Mistral 12 月 3 日发布 Mistral Crash Dynamics（Crashtral）：首个物理基础模型，预测整车正面碰撞的结构变形只需几秒，而传统有限元仿真要数小时到 24 小时。模型 1.5B 参数，在 4 万多次全车碰撞仿真（8 种车型）上预训练，输出节点位移、应力与塑性应变；单模型比 8 个分车型专家模型位移误差低 2.7%、塑性应变误差低 4.8%；新车型适配只需 44 次仿真（基线约 108 次）。论文 12 月 2 日上 arXiv，权重计划 2027 年 1 月在 Hugging Face 开源，Stellantis 正在用自家碰撞数据评估。注意限定：早期预览版，只覆盖正面碰撞一种工况，仍需车型专属数据微调，不能替代传统仿真与实车测试。

为什么值得知道：这是"缩放定律"第一次被搬进物理仿真——Mistral 的卖点不是"会算碰撞"，而是"像 LLM 一样，模型越大、数据越多，物理预测误差越小"；对汽车、航空这类靠仿真的行业，这意味着设计迭代可以从"等一天仿真结果"变成"几秒筛一批方案"，但认证环节仍得走老路。

来源：[SiliconANGLE（12 月 3 日）](https://siliconangle.com/2026/12/03/mistral-introduces-crashtral-to-bring-physics-ai-simulations-to-automotive-engineering/)、[AI Weekly（12 月 3 日）](https://aiweekly.co/alerts/mistral-unveils-crashtral-15b-physics-model-for-crash-tests)

## 二、技术分享·好实践

**1. Milan Milanović：Agent 写了我 99% 的代码，我还剩下什么活**

[https://newsletter.techworld-with-milan.com/p/agents-write-99-of-my-code-here-is](https://newsletter.techworld-with-milan.com/p/agents-write-99-of-my-code-here-is)

讲了什么：11 月 26 日的长文，作者把自己的工作拆成三段——定义需求、实现、验收判断；现在中间一段基本交给 agent（80% Claude Code、20% Codex），他只保留定义与验收。细节很实在：需求用四行写清（要什么、给谁用、有何限制、怎么算好）；复杂改动先让 Claude 写计划、再交给另一个模型（GPT-6 Astra）评审；评审必须开新会话、防止 agent 给自己打分；每个 bug 修复先写失败测试；63 行的 AGENTS.md 已开源；还附了 6 条可直接抄的日常 prompt 与 Claude Code 速查表。

为什么有效：钩子是"99%"这个数字配"三段式分工"——读者一眼就知道自己该留哪两段；证据形式是"一个真实改动的完整流程 + 公开的 commit 记录 + 可复制的 AGENTS.md"，每个结论都能照着跑；结构上先讲分工、再讲计划评审、最后给 prompt 清单，是一条"从观念到工具"的完整路径。

可以直接借的一招：写"agent 工作流"时，先给"人留哪几段、agent 拿哪几段"的分工图，再给"计划必须经第二个模型评审、评审必须开新会话"这两条可直接抄的规则——读者要的是分工，不是"AI 很厉害"。

**2. Maarten Grootendorst：Agent Harness 可视化指南，同一模型放进四个框架会变成四个不同的 agent**

[https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)

讲了什么：11 月 30 日的长文，配 30 多张自制图解，从 600 行的教学版 TinyAgent 起步，逐个拆解 Pi、OpenCode、Hermes、OpenClaw 四个开源 harness：同样的 LLM 放进去会变成四个不同的 agent——Pi 极简（4 个默认工具、JSONL 会话树、可中途 steer）、OpenCode 用 HTTP 服务器 + SQLite 让会话脱离终端、Hermes 把 skills 循环写回记忆、OpenClaw 带 30+ 聊天通道。每个设计决策都配了对比图：上下文压缩怎么截、长测试日志只给模型看最后 2,000 行、Code Mode 如何让模型写脚本串联工具。

为什么有效：钩子是"同一个模型、四个不同的 agent"——一句话讲清 harness 的价值；证据形式是"读源码 + 30 多张图解 + pinned 版本快照（Pi v1.2.0、OpenCode v2.0.29 等）"，每个结论都锚定在具体版本上；结构上从最小的 TinyAgent 一步步加到最复杂的 OpenClaw，读者是跟着"加复杂度"走完的。

可以直接借的一招：写"框架对比"时，先做一个"同一输入、不同框架、不同输出"的对照实验，再用"从最小实现一步步加功能"的顺序组织——读者要的是"差在哪"，不是"各有什么功能"。

**3. Will Larson：一周合并 115 个 PR 到生产，靠的不是写得快，是一个个清瓶颈**

[https://archive.lethain.com/archive/shipping-100-prs-to-production-in-a-week/](https://archive.lethain.com/archive/shipping-100-prs-to-production-in-a-week/)

讲了什么：Imprint 的 CTO 复盘自己如何从每周 5–10 个 PR 涨到一周 115 个（七天峰值 170 个）：每一步都是先找到卡住吞吐的瓶颈、再清掉它——先是 CI/CD 与 feature flag（2025 年 12 月–2026 年 1 月），然后是清理污染 agent 上下文的过期文档（2 月）、全公司迁到 Linear 做结构化 issue（6 月）、7–10 月自建云端 harness fleet（事件触发、并发跑 agent），最后是评审与验证（small-change 快速通道、verification 文件优先读）。170 个里 153 个由云端 harness 写、17 个在笔记本上写，约 150 个是真进生产的 PR。Grok 工程负责人 Lauren Tan 转发后获 15.4 万次浏览。

为什么有效：钩子是"115 个 PR 一周"配"50% 开发时间"——数字本身就是反常识的；证据形式是"时间线 + 每个瓶颈的具体解法 + 数字拆分（153 云端 / 17 本地 / 约 150 生产）"，读者能对照自己的团队找到当前卡在哪一步；结尾那句"合并 PR 数是提出问题的数字，不是回答问题的数字"则把炫耀变成了方法论。

可以直接借的一招：写"效率提升"时，按"时间线 + 每个阶段的瓶颈 + 当时解法"的顺序写，并把总数拆成"哪来、哪去"的构成——读者要的是"我现在卡在哪一步"，不是"我好厉害"。

**4. Takuya Matsuyama：一周修掉 55 个 bug，靠的是让 monorepo 对 agent 更友好**

[https://www.devas.life/how-i-fixed-55-bugs-in-a-week-by-making-my-monorepo-more-agent-friendly/](https://www.devas.life/how-i-fixed-55-bugs-in-a-week-by-making-my-monorepo-more-agent-friendly/)

讲了什么：Inkdrop 作者 11 月 27 日的文章：他的 agent 总爱抄"最近的坏模式"，加再多 AGENTS.md 规则也没用——因为代码库本身就是 agent 的记忆。于是他按功能重组 monorepo 目录（每个功能文件夹自带组件、hook、action、reducer 与测试，只通过 index.ts 对外暴露）、用 lint 强制 import 边界（主进程与渲染进程不得互相 import）、上严格的 oxlint 配置；给 lint 修复先写测试，结果测出了约 55 个自己手写的旧 bug（每个都有先失败的测试）。附带教训：自动修复会撒谎、大规模移动文件会撞上未合并分支、index.ts barrel 可能造出循环依赖。

为什么有效：钩子是"55 个 bug 全是我自己手写的"——自嘲比说教有力；证据形式是"改了什么（目录 + lint 规则）→ 测出什么（55 个 bug + 测试数：uikit 385、移动端编辑器 625、桌面端 764、移动端 852）"，因果链完整；连"自动修复会撒谎"这种翻车也写进去了，可信度来自不回避失败。

可以直接借的一招：写"agent 提效"时，先讲"代码库就是 agent 的记忆"这个判断，再给"目录结构 + lint 硬边界 + 先写测试"三件套——读者要的是"改哪里"，不是"多写规则"。

**5. Warp Learn：免费课，教你搭一个"自我改进的软件工厂"而不是一堆一次性 prompt**

[https://warp.dev/learn](https://warp.dev/learn)

讲了什么：Warp 12 月 2 日上线的免费动手课程（Ben Holmes 主讲），第一课《Build a Self-Improving Software Factory》：目标不是教你写更好的单个 prompt，而是搭一套能自我改进的软件工厂——把 agent 的工作流、验证与复盘做成可重复的系统。课程页在 warp.dev/learn，介绍文章见 Warp 博客。

为什么有效：钩子是"软件工厂 vs 一堆一次性 prompt"——一句话区分了两种工作方式；证据形式是"免费 + 动手做（hands-on）+ 第一课就给完整目标"，读者不用先信品牌、先进来做一课；定位上补了市面教程的缺口：讲单个 agent 用法的很多，讲"如何把 agent 组织成工厂"的很少。

可以直接借的一招：推课程或教程时，先给"学完能搭出什么系统"的一句话，再给"免费 + 第一课就能动手"的低门槛——读者要的是"学完手里有什么"，不是"课有多全"。

**6. walkinglabs/learn-harness-engineering：从 0 到 1 的课，教你给 coding agent 搭"脚手架"**

[https://github.com/walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering)

讲了什么：11 月 30 日上线的开源课程仓库：主题是 harness engineering——即 agent 之外的那层环境（指令、状态、验证、范围、会话生命周期），目标是让 coding agent 能真正完成仓库里的实际工作，而不是只在演示里跑通。课程从 0 到 1，讲如何搭建这层环境。

为什么有效：钩子是"harness engineering"这个新词配"0 到 1"——读者一看就知道这不是又一篇 prompt 技巧；证据形式是"开源仓库 + 明确的教学范围（指令/状态/验证/范围/生命周期）"，学之前就知道要学什么；与 Grootendorst 的可视化指南正好互补：一个讲"harness 是什么"，一个讲"怎么搭"。

可以直接借的一招：推技术课程时，先给"它教的是哪一层"（模型之上、prompt 之外），再给"学完能解决什么具体问题"——读者要的是定位，不是目录。
