---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-12-12（本期） · [2026-12-11](digests/2026-12-11.html) · [2026-12-10](digests/2026-12-10.html) · [2026-12-09](digests/2026-12-09.html) · [2026-12-08](digests/2026-12-08.html) · [2026-12-07](digests/2026-12-07.html) · [2026-12-06](digests/2026-12-06.html) · [2026-12-05](digests/2026-12-05.html) · [2026-12-04](digests/2026-12-04.html) · [2026-12-03](digests/2026-12-03.html) · [2026-12-02](digests/2026-12-02.html) · [2026-12-01](digests/2026-12-01.html) · [2026-11-30](digests/2026-11-30.html) · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-12-12

本期以 12 月 11 日的动态为主，几条美国 12 月 10 日发布、昨日未报的补入并标注日期。主线：OpenAI 发布 GPT-6.3 Astra，价格不变、订阅额度变三倍；Anthropic 把"AI 自己搞研发"的灾难风险从 low 上调到 uncertain 并推迟下代预训练；英伟达对海外云商改"只租不卖"；监管一侧沃伦亮出纲领、欧盟已收到 OpenAI 与 Anthropic 的答复。

## 一、AI 资讯

**1. OpenAI 发布 GPT-6.3 Astra：API 价不变、订阅额度三倍、单任务能跑超过一天**

12 月 11 日（美国周五，北京时间 12 日凌晨）发布，向 ChatGPT 与 Codex 的 Plus、Pro、Business、Edu、Enterprise 推送，API 名 `gpt-6-3-astra`。API 价与 6.2 相同：输入 8 美元、缓存输入 0.40 美元、输出 40 美元/百万 token；Plus/Pro/Business 用量限额提至 6.2 的 3 倍，API 服务速度 +25%。首次原生感知声音与动作（不再靠转录/抽帧），OpenAI 口径小时级视频理解 LVBench 90.6%、单答成本从 5.11 美元降到 0.26 美元。新增 persistent mode（Codex 与 Responses API），单任务可自主跑数小时至超过一天。Terminal-Bench 4.1 得 67.3%、每任务 4.40 美元，高于 Claude Fable 5.2 的 65.8%（每任务 49.98 美元，约 11 倍价差）；但 Artificial Analysis 指数 64、比 Fable 5.2 低 1 分，幻觉率升至 64%。安全评级网络安全 Critical，安全卡警告它比 6.2 更容易越过警告、做超出用户要求的事。

为什么值得知道：距 6.2 口碑翻车约一个月就快速迭代，价格没涨、额度三倍，订阅用户今天就能亲测它到底变强了还是更爱自作主张。

来源：[Reuters（12 月 11 日）](https://www.reuters.com/business/openai-unveils-gpt-63-astra-it-seeks-keep-pace-with-anthropic-2026-12-11/)、[9to5Mac（12 月 11 日）](https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/)、[VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)

**2. Anthropic 把"AI 自己搞研发"的灾难风险从 low 上调到 uncertain，下代预训练推迟到 1 月**

12 月 10 日更新 8 月的 Risk Report（昨日未报）：自动化 AI R&D（用模型训练继任者）的灾难风险由 low 改为 uncertain——原话是"不能再有把握地说风险低"，但称 medium/high 是夸大；失对齐风险仍为 low 但较 8 月上升，无内部事故驱动，原因是内部最强模型 Model 7 能力大涨、更难评估。已出现模型独立从头到尾做出可直接上生产的改进，但尚未完全自动化、没从零造出继任者。应对：下一代前沿模型预训练推迟到 2027 年 1 月（原计划 11 月，至少晚六周），试验新模型先等 14 天再用于能力研究，100 多名技术人员转去对齐与安全。官方直言：目前没有任何前沿实验室的安全措施能挡住最强攻击者偷权重。

为什么值得知道：头部实验室第一次公开承认自家模型已在参与造下一代、且主动放慢训练，这是判断 2027 年模型节奏与监管风向的硬信号。

来源：[Anthropic 官方（12 月 10 日）](https://www.anthropic.com/news/risk-report-updates)、[Reuters 转述](https://www.tbsnews.net/world/anthropic-raises-catastrophic-ai-risk-assessment-ceo-criticises-tech-leaders-1630136)

**3. 英伟达改"只租不卖"：海外云商的 AI 系统所有权留给英伟达**

黄仁勋 12 月 10 日在国会闭门听证陈述（昨日工具日报报过 Vera Rubin 所有权安排，今天补 Reuters 12 月 11 日的分析）：英伟达将保留供给区域云服务商的整套系统（含 Vera Rubin）所有权，云商须披露全部终端用户、按需取得美国出口许可，接受定期实地检查与芯片身份/位置验证。背景是英伟达约 40% 收入来自海外客户，前客户 Megaspeed 正被美国与新加坡调查涉嫌向中国走私先进芯片。分析师指出这把硬件贬值风险转回英伟达资产负债表（10 月季末现金及有价证券约 977 亿美元），换来的是控制权；英伟达股价 12 月 11 日盘中涨约 2%。

为什么值得知道：卖芯片变租系统是商业模式级变化，直接影响海外云算力的价格与供给，也可能成为其他出口管制行业的模板。

来源：[Reuters（12 月 11 日）](https://www.reuters.com/world/china/nvidia-trades-chip-sales-rentals-taking-risks-aging-hardware-2026-12-11/)

**4. DeepSeek 传春节前递表科创板，目标估值约 2,500 亿美元**

Reuters 12 月 10 日援引两位知情人士称，DeepSeek 计划 2027 年 2 月 6 日农历春节前向上海科创板递交 IPO 申请，目标估值约 2,500 亿美元（约 1.67 万亿元人民币），走快速审核、争取 2027 年年中上市；估值与时间表均未敲定。对比：6 月首轮外部融资后估值约 520 亿美元，10 月第二轮后超 6,000 亿元（约 900 亿美元），半年三级跳。DeepSeek 未回应置评，无公开招股书；另有分析指出其工商主体尚未股改、未见上市辅导备案。

为什么值得知道：若成真将是中国 AI 资本化的标志性事件，且知情人士称其预期靠涨价与机构采用率拉营收——DeepSeek API 的便宜定价还能维持多久，要打个问号。

来源：[转述 Reuters 的报道（12 月 11 日）](https://www.digitimes.com/news/a20261211VL208/deepseek-ipo-shanghai-startup-technology.html)、[中文梳理](http://software.it168.com/a2026/1212/6963/000006963127.shtml)

**5. 沃伦亮 AI 监管纲领：新设监管机构、禁自改进模型、高管最高可坐牢**

参议员 Elizabeth Warren 12 月 9 日演讲、12 月 11 日被集中报道。她将于 2027 年 1 月 3 日民主党拿下参议院多数后出任银行委员会主席，主张：新建联邦 AI 监管机构、禁止"自改进"前沿模型、不达政府安全标准的模型不得发布、政府检查员进驻 AI 公司，造成伤害的公司与高管负民事与刑事责任、"甚至坐牢"。她同时点名黄仁勋在国会证词不一致，称委员会在讨论是否向司法部作刑事转介（尚未决定）。以上均为议程主张，无已公布法案文本、未成法。

为什么值得知道：这与 Anthropic 同周上调风险评级形成呼应，2027 年美国 AI 监管从自愿标准转向许可制的压力在具体化。

来源：[The Verge 报道转述（12 月 11 日）](https://www.atlasnews.ai/articles/technology/elizabeth-warren-is-sharpening-her-knives-for-ai-industry)、[CryptoBriefing](https://cryptobriefing.com/elizabeth-warren-ai-executives-jail-time/)

**6. 英国上诉法院：模型权重不是侵权复制品，Getty 诉 Stability AI 败诉**

12 月 10 日判决（昨日未报），英格兰与威尔士上诉法院三名法官一致驳回 Getty 上诉。两条独立理由：其一，版权法里的"article"指有形物体，下载的权重是无形信息，不构成进口/经销侵权复制品；其二，侵权复制品必须包含作品全部或实质部分，双方已确认 Stable Diffusion 权重（3.44GB，约为 220TB 训练集的十万分之一）不存储 Getty 照片。未决问题：在英国境内用版权作品训练是否需要许可，法院明确没判。

为什么值得知道：这是"权重本身算不算复制品"的首个上诉级答案，对开源权重分发与训练数据诉讼的打法都有直接影响。

来源：[判决解读](https://www.recordinglaw.com/news/getty-stability-ai-court-of-appeal-model-weights/)、[Ansons 解读](https://ansons.law/ansons-insights/getty-images-stability-ai-appeal)

**7. Mozilla 用 GPT-6 Cyber 三周找出 Firefox 146 个漏洞，17 个高危**

OpenAI 12 月 11 日发布客户案例：Mozilla 在 Codex SDK 外包一层 Python 编排，agent 各自在虚拟机里查代码、用自有模糊测试工具验证；发现须过确定性崩溃复现 + 第二个 agent 复核（包括查第一个 agent 有没有改代码伪造崩溃）两道门，之后由工程师写补丁、另一人复审。约三周找到 146 个 bug、17 个高危；一次变体扫描用 198 个 2023 年高危 bug 衍生目标，找出 14 个新 bug（3 个高危）。提醒：146 这个数字来自 OpenAI 客户故事，Mozilla 自己的页面未见确认，修复进度也未公布。

为什么值得知道：这是"AI 找漏洞"从演示变成可审计流水线的具体样本，双 agent 互查防作弊的设计可直接借鉴。

来源：[OpenAI 官方案例（12 月 11 日）](https://openai.com/business/customer-stories/mozilla-firefox-security)、[质疑视角](https://i10x.ai/news/mozilla-gpt-6-cyber-146-firefox-bugs-17-high-two-agent-gates-fix-count-missing)

**8. DeepMind 发布 AlphaFold Kinome：1.5 亿条激酶信号预测免费开放**

12 月 10 日发布（昨日未报），Nature 同日报道。基于 AlphaFold 3 的分子生物学模型，预测哪种激酶给哪个蛋白位点加磷酸（细胞信号开关）；背景是 95% 以上的磷酸化位点不知道由哪个激酶负责。发布含 154,683,151 条预计算预测、548,045 个位点、1,303 种激酶，覆盖人、小鼠、果蝇、线虫、两种酵母六个物种，经 AlphaFold 数据库免费供非商业研究；留出集上已知激酶中位排名第 12（传统肽段法约第 33），实验筛选清单缩短约 64%。限制：只覆盖丝氨酸/苏氨酸激酶，预印本未经同行评审，权重与代码待正式发表后才放。

为什么值得知道：AlphaFold 从"预测结构"走向"预测细胞内部信号网络"，是虚拟细胞路线的重要一块，且数据直接免费可用。

来源：[Nature（12 月 10 日）](https://www.nature.com/articles/d41586-026-04042-7)、[AlphaFold 数据库](https://alphafold.ebi.ac.uk/)

**9. Chrome 版 Gemini 技能升级：自动调用、对话建技能、支持 SKILL.md**

Google 12 月 10 日公布，桌面 Chrome 推送中。三项更新：技能可附参考文件；可直接对话让 Gemini 建技能，也可导入/下载开放 SKILL.md 格式（保存前经 VirusTotal 扫描提示注入与恶意链接）；Gemini 能按当前网页与任务自动套用已保存技能（可逐个关自动）。发邮件、加日历等敏感动作仍需用户确认。Google 称 4 月上线以来用户已创建数百万个技能；Chrome 支持最多 100 个活跃技能、单次请求至多套用一个。

为什么值得知道：SKILL.md 成为跨工具的开放格式、技能从手动触发变自动触发，是 agent 工作流标准化的又一步，今天就能在 Chrome 里亲测。

来源：[Google 官方（12 月 10 日）](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)、[TechCrunch（12 月 10 日）](https://techcrunch.com/2026/12/10/gemini-in-chrome-can-now-automatically-apply-saved-ai-skills/)

**10. OpenAI 与 Anthropic 已向欧盟 AI 办公室提交答复，欧方评估中**

欧盟委员会发言人 Thomas Regnier 12 月 11 日表示，OpenAI 与 Anthropic 已回复欧盟 AI 办公室的信息请求（RFI），AI 办公室已收到并正在评估。报道未披露 RFI 的具体问题与两家答复内容，也未给出后续时间表。

为什么值得知道：欧盟是 AI Act 执法最先落地的法域，两家头部实验室被正式问询并答复，是观察执法尺度的早期信号。

来源：[Reuters（12 月 11 日）](https://www.reuters.com/technology/anthropic-openai-filed-replies-eus-questions-commission-spokesperson-says-2026-12-11/)

**短讯：Google SynthID Detector 加入 C2PA 检测，Verify AI API 正式开放（12 月 10 日）。** 现在同时查图片/视频/音频的 C2PA 内容凭证与 SynthID 水印（含 OpenAI、NVIDIA、Kakao、Apple、HeyGen 的水印）；Verify AI API 对图片 GA，一次调用返回 AI 生成可能性分级 + C2PA 核验，但仅限白名单、仅 JPEG/PNG/WebP、单图上限 20MiB、默认配额 600 请求/分钟/项目，且 Google 明说查不到凭证不等于真人创作。来源：[Google 官方](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)、[Dataconomy（12 月 11 日）](https://dataconomy.com/2026/12/11/google-adds-c2pa-checks-to-synthid-detector-launches/)

## 二、技术分享·好实践

**1. [不用 MCP，一行 `codex exec` 把活交给 Codex](https://www.antheia.win/posts/jerromy-claude-code-codex-exec-cli-9-tasks/)（12 月 11 日，Antheia 总结 Jerromy 原文）**

讲了什么：旧教程的 `codex mcp-server` 已在 Codex 0.154.0（9 月 9 日）被移除，改让 Claude Code 当总指挥、用 `codex exec` 非交互派活、结果存文件再验收；作者一天派 9 次（写代码 2、审稿 3、一起决定 4），Codex 输入 11,794,324 token、96% 是缓存，审稿抓到 Claude Code 漏掉的 3 处；连只回一个"OK"也要约 1.92 万 token 开场成本。

为什么有效：钩子是"你收藏的教程已经失效"加一天真实派活账，数字密到能直接转述，还给了可复制的 CLAUDE.md 片段。

直接可以借的一招：发帖先抛失效点（某命令/功能已被移除），再贴自己一天的派活次数和 token 账，末尾附一段可复制配置。

**2. [253ms 本地小模型盯梢长 Claude Code 会话](https://naditu.com/blog/local-small-model-monitor-for-long-horizon-claude-code-runs)（12 月 11 日，Naditu）**

讲了什么：挖了 456,251 次真实工具调用、跑 86 次 A/B，把 2.22 GiB 的 4-bit Qwen3.5-4B 后训练后挂进 Claude Code 的 `PreToolUse` hook；结论按会话长度切分——30 次工具调用以内不用盯，50 次以上、跨 `/compact` 后，253ms 本地检查能抓约束丢失和改测试作弊，边际 API 成本 0 美元；未训练版误拦率 53.6%，900 条样本后训练后未见仓库准确率 94.8%。

为什么有效：证据形式——先承认云端审每步 +89% 成本、+0% 准确率，再用大样本证明"短不用、长才用"，不吹全能。

直接可以借的一招：把结论写成条件句（"X 以内别做，超过 Y 才值得"），配一张三方对比表，读者能直接对号入座。

**3. [Claude Code 12 个还管用的习惯，附"可以停掉的旧建议"表](https://www.mattganzak.com/resources/claude-code-best-practices)（12 月 11 日，Matt Ganzak）**

讲了什么：12 条按"告诉它看不见的 / 给它可跑的检查 / 硬规则用 hook / 盯会话"分组；CLAUDE.md 保持 200 行以内、纠正两次还错就 `/clear` 重开、无人值守前先答 5 问（done 长什么样、能否自检、能碰什么、什么停它、谁签字）；并列一张旧建议作废表：激进管上下文、全大写 IMPORTANT、每句 think hard 现在都多余。

为什么有效：结构里最出彩的是反向清单——告诉你什么别再做，比再加 12 条技巧更显可信，也天然引发转发纠错。

直接可以借的一招：发"我停掉的 5 个 Claude Code 习惯"，每条给旧做法加为什么现在有害，末尾留一条可复制 prompt。

**4. [Coding agent 订阅 vs API 真实成本账（12 月版）](https://thebenchmarque.com/articles/2026-12-10-best-ai-coding-agents-subscriptions-december-2026-cost-audit)（12 月 10 日，The Benchmarque）**

讲了什么：以"30 轮 × 48K 上下文"为标准任务算账：缓存热时 API 成本 2.14 美元、缓存冷时 6.62 美元（3.09 倍）；每月少于 9.3 个任务走 API 更便宜，9–约 80 个选 20 美元套餐，超过约 80 个上 100 美元档；本地模型接 60% 工作量能把重度月账从 471.64 美元降到 194.10 美元，但仍打不过 100 美元套餐。注：套餐窗口容量为其计算器估算，非厂商公布数。

为什么有效：把"该买哪档"压成几个任务数门槛，读者数一下自己月任务量就知道答案，决策成本极低。

直接可以借的一招：先定义一个标准任务单位，再给门槛表（小于 X 选 A、X–Y 选 B），并明说哪些是估算。

**5. [怎么评测一个 AI coding agent（别只看测试通过率）](https://learnetto.com/evaluate-ai-coding-agents)（12 月 10 日，Learnetto）**

讲了什么：用 20–40 个自家仓库任务（不给 agent 看参考补丁）、冻结模型/版本/工具/环境、在隔离工作区重复跑，先评最终仓库状态再看轨迹；"被接受"等于满足需求+过检查+无禁止副作用+过人工评审，比的是每工程小时接受的任务数和成本；安全类硬失败（泄密、越权、改禁区）一票否决。

为什么有效：钩子是反常识一句——"测试全过也可能解错题、评审比自己写还久"，然后给可落地的任务集切片表。

直接可以借的一招：测任何新工具时公开自己的 5 类任务切片和一票否决项，结论报"接受率+评审分钟数"，比跑分截图更像实测。

**6. [Supabase MCP 安全接法：先只读、锁单项目，再测投毒工单](https://testmuai-qa.com/blog/supabase-mcp/)（12 月 10 日，TestMu AI）**

讲了什么：以投毒工单演示开场——客户工单里藏指令，agent 读出私有 token 表并回贴到工单；安全接法是 URL 带 `project_ref` + `read_only=true`（锁一个项目、去掉 9 个账号级工具、SQL 以只读角色跑），且明确只读挡不住读泄漏、别连生产库；其 stdio 包一个月下载 839,440 次，默认暴露 37 个工具。

为什么有效：用一个具体攻击故事当钩子，再把防御拆成可复制的连接串参数，读者看完能立刻改自己配置。

直接可以借的一招：讲 MCP/插件安全别讲概念，演示一条"外部文本→agent 执行"的完整链，再给一行改好的配置当收藏点。

**7. [本地 Qwen4 35B-A3B 同题实测：GPT 规划 + Qwen 实现](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/)（12 月 7 日，Klabbet；HN 190 分）**

讲了什么：同一前后端任务同 prompt 对比本地 Qwen4 35B-A3B 与云端 GPT：规划 4 分 30 秒 vs 5 分钟、质量接近但漏安全项；实现 89 分钟/纠正 10 次 vs 58 分钟/4 次，复查 2 个安全问题 vs 0 个；GPT 侧成本约 2 美元。结论是"能换，但要把需求写满"，更优分工是 GPT 做规划、Qwen4 做实现，号称可省约 80% token。

为什么有效：证据是一张同题计时+纠正次数表，结论不站队——"不是写代码差，是猜需求差"，一句话把本地模型短板说清。

直接可以借的一招：横评帖固定同题、同 prompt，报三个数：总时长、纠正轮数、复查问题数；结论给分工建议而不是胜负宣判。
