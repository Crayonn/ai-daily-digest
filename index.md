---
layout: home
title: AI 每日资讯
---

每天一条 AI 早报，一个文件存一天。

**往期：** 2026-11-30（本期） · [2026-11-29](digests/2026-11-29.html) · [2026-11-28](digests/2026-11-28.html) · [2026-11-27](digests/2026-11-27.html) · [2026-11-26](digests/2026-11-26.html) · [2026-11-25](digests/2026-11-25.html) · [2026-11-24](digests/2026-11-24.html) · [2026-11-23](digests/2026-11-23.html) · [2026-11-22](digests/2026-11-22.html) · [2026-11-21](digests/2026-11-21.html) · [2026-11-20](digests/2026-11-20.html) · [2026-11-19](digests/2026-11-19.html) · [2026-11-18](digests/2026-11-18.html) · [2026-11-17](digests/2026-11-17.html) · [2026-11-16](digests/2026-11-16.html) · [2026-11-15](digests/2026-11-15.html) · [2026-11-14](digests/2026-11-14.html) · [2026-11-13](digests/2026-11-13.html) · [2026-11-12](digests/2026-11-12.html) · [2026-11-11](digests/2026-11-11.html) · [2026-11-10](digests/2026-11-10.html) · [2026-11-09](digests/2026-11-09.html) · [2026-11-08](digests/2026-11-08.html) · [2026-11-07](digests/2026-11-07.html) · [2026-11-06](digests/2026-11-06.html) · [2026-11-05](digests/2026-11-05.html) · [2026-11-04](digests/2026-11-04.html) · [2026-11-03](digests/2026-11-03.html) · [2026-11-02](digests/2026-11-02.html) · [2026-11-01](digests/2026-11-01.html) · [2026-10-31](digests/2026-10-31.html) · [2026-10-30](digests/2026-10-30.html) · [2026-10-29](digests/2026-10-29.html) · [2026-10-28](digests/2026-10-28.html) · [2026-10-27](digests/2026-10-27.html) · [2026-10-26](digests/2026-10-26.html) · [2026-10-25](digests/2026-10-25.html) · [2026-10-24](digests/2026-10-24.html) · [2026-10-23](digests/2026-10-23.html) · [2026-10-22](digests/2026-10-22.html) · [2026-10-21](digests/2026-10-21.html) · [2026-10-20](digests/2026-10-20.html) · [2026-10-19](digests/2026-10-19.html) · [2026-10-18](digests/2026-10-18.html) · [2026-10-17](digests/2026-10-17.html) · [2026-10-16](digests/2026-10-16.html) · [2026-10-15](digests/2026-10-15.html) · [2026-10-14](digests/2026-10-14.html)

---

# AI 早报 2026-11-30

本期以 11 月 29 日（周日）的动态为主，另补录上周未及收录的几条。主线：密码学恐慌、两款开源大模型、亚马逊 75 亿美元交易待官宣。

## 一、AI 资讯

**1. "AI 破解 RSA"恐慌：一张没有正文的链接帖，21 位密码学家连夜成立审查小组**

Anthropic 安全工程师 Steve Weis 11 月 29 日（周日）在 X 上只发了一个链接：cirg.org——21 位顶级密码学家新成立的"密码学事件审查小组"（Cryptography Incident Review Group），宗旨是审查密码分析进展、建议如何披露与应对。恐慌迅速发酵：9 月 Weis 曾用 Claude 把 CADO-NFS 移植到 GPU、调动最多 2,048 张卡 10 天分解了 896 位的 RSA-896（约 30 GPU-years）；11 月 20 日 Anthropic 数学家 Levent Alpöge 又宣布与 Claude 做出黎曼猜想证明；计算机科学家 Scott Aaronson 还称 AI 实验室可能握有未公布的密码学突破。Weis 当天澄清：CIRG 是独立学术组织、与 Anthropic 无关，发帖不是在预告什么；马斯克则确认自己"听说过 RSA-2048 传闻"。截至 11 月 29 日，没有任何公开证据表明 RSA-2048 或主流加密已被攻破（CyberScoop、CoinDesk 口径）。

为什么值得知道：恐慌本身比事实跑得快——一个没有正文的链接转发就能让"AI 破解 RSA"上热搜；但 896 位到 2048 位之间还差 1,152 位，RSA-2048 仍安全，真正值得记的是 RSA-1024 已经扛不住数据中心级算力，老系统该迁移了。

来源：[NY Post（11 月 29 日）](https://nypost.com/2026/11/29/us-news/anthropic-engineer-sparks-ai-cybersecurity-panic-with-vague-cryptography-post/)、[ChainAIWire（11 月 29 日）](https://chainaiwire.com/cryptography-incident-review-group-cirg-ai/)、[Vanoirbeek（11 月 29 日）](https://www.vanoirbeek.com/en/blog/cirg-cryptography-incident-review-group)

**2. GigaChat 4 开源：708B 模型挂 MIT 协议，但长程工程任务落后 DeepSeek 近 40 个点**

俄罗斯 Sber（ai-sage 团队）11 月 26–27 日发布 GigaChat 4：708B MoE、每 token 激活 41B、100 万 token 上下文，旗舰权重 MIT 协议开源（37B 小模型是非商业协议）；Hugging Face 上架 FP8/BF16/GGUF/base 共 10 个仓库，FP8 部署需 16 张 H100（两节点）。自报分数：SWE-bench Verified 80.89（推理模式）、Terminal-Bench 2.1 69.66；但同一张表里 DeepSWE 只有 35.40%，DeepSeek V4.1 Flash 是 74.34%；Humanity's Last Exam 文本 23.91%，对 DeepSeek 的 43.42%。全部是厂商自报、7 小时超长超时跑出来的，无独立复核。

为什么值得知道：MIT 协议的 700B 级开源模型本身是今年最大的那一档，但这张表恰好说明"参数大 ≠ 全面强"——长程工程任务上它落后 DeepSeek 近 40 个点；另注意 Sber 是受美国制裁的俄国有银行，商用前先问法务。

来源：[ExplainX（11 月 27 日）](https://explainx.ai/blog/gigachat-4-708b-a41b-sber-open-weights-mit-1m-context-swe-bench-81-2026)、[TechTimes（11 月 27 日）](https://www.techtimes.com/articles/331654/20261127/sber-releases-gigachat-4-1m-token-window-lists-35-coding-test-where-deepseek-gets-74.htm)、[i10x（11 月 27 日）](https://i10x.ai/news/gigachat-4-open-weights-708b-mit-37b-noncommercial-license)

**3. Gemini 3.1 Pro 发布：ARC-AGI-2 77.1% 翻倍，价格没涨等于变相降价**

Google 11 月 26 日发布 Gemini 3.1 Pro：ARC-AGI-2 得分 77.1%，比 Gemini 3 Pro 翻倍还多，比 GPT-5.2 高约 24%、比 Claude Opus 4.6 高约 9%（均为 Google 自报）；价格与 Gemini 3 Pro 相同，$2 输入/$12 输出每百万 token（200K token 内）；Gemini 应用全量开放，Pro/Ultra 订阅有更高限额。

为什么值得知道：ARC-AGI-2 是最难"背题"的推理基准之一，翻倍意味着推理能力实打实的跃升；价格没涨等于变相降价——手里有推理难题的，今天就可以直接换模型对比。

来源：[GenZ NewZ（11 月 29 日）](https://genznewz.com/google-gemini-31-pro-doubles-reasoning-on-arc-agi-2-test)

**4. Evoken 再融近 2 亿美元：Liblib 母公司估值 32 亿美元，半年涨 56%（单一信源）**

据 LatePost 11 月 27 日独家报道：Liblib、Lovart、LibTV 母公司 Evoken（北京）完成近 2 亿美元新一轮融资，投后估值 32 亿美元，半年涨 56%（6 月 B+ 轮 20.5 亿美元、近 3 亿美元）；LibTV（3 月上线）已是最大收入来源，集团月收入数千万美元级别；还在谈更高估值的新一轮。投资方未披露，公司未置评——金额与估值目前只有 LatePost 一个信源，其余报道均为转引。

为什么值得知道：AI 创意工具里第一个靠视频产品把月收入做到"数千万美元"量级的中国公司；估值半年涨 56%，说明资本市场给"AI 视频变现"的定价还在往上走。

来源：[Dealroom（11 月 27 日）](https://dealroom.co/news/176687-evoken-raises-200m-valuation-climbs-56-to-3-2b-in-six-months/)、[SLOP TV（11 月 28 日）](https://sloptvnews.com/evoken-raises-200m-3-2b-valuation/)

**5. 中国电信开源 Xing4.1-Preview：285B 模型全程用 8,192 张华为 Ascend 910C 训出，不含英伟达**

中国电信 11 月 23 日开源 Xing4.1-Preview：285B MoE、每 token 激活约 17B、原生 100 万 token 上下文、Apache 2.0 协议；全程用 8,192 张华为 Ascend 910C + MindSpore 训练，架构针对国产卡协同设计（MLA + DeepSeek 稀疏注意力）；BF16 权重约 521GB，Hugging Face、ModelScope 均可下载，也提供 OpenAI 兼容 API。官方基准尚未公布，模型卡明确提醒别信第三方数字。

为什么值得知道：这是第一例"从芯片到框架到模型"全套国产栈训出的 285B 开源模型——意义不在跑分，而在证明不靠 CUDA 也能训出这个量级的模型。

来源：[Hugging Face 官方模型卡](https://huggingface.co/XingChen-AGI/Xing4.1-Preview)、[DEV（11 月 23 日）](https://dev.to/paullovelace/china-telecom-open-sourced-a-285b-model-no-nvidia-inside-5hee)

**6. 黎曼猜想形式化证明：76,000 行，20.6 万条陈述机器验证全过，但还没过同行评审**

Anthropic 数学家 Levent Alpöge 11 月 20 日宣布与 Claude 做出黎曼猜想的形式化证明：凝练为 76,000 行形式化证明，MIT 等机构用 6 个证明内核交叉验证 206,292 条形式化陈述、全部通过。注意：这是"形式化证明已完成机器验证"，不是数学界同行评审通过的定理证明，预印本待审。

为什么值得知道：167 年的数学难题第一次被 AI 深度参与的形式化工作推到"机器验证通过"这一步；无论最终审稿结果如何，数学研究的工作流已经变了——人出思路、AI 写证明、机器验算。

来源：[ChainAIWire（11 月 29 日）](https://chainaiwire.com/cryptography-incident-review-group-cirg-ai/)、[AITNT（11 月 30 日）](https://www.aitntnews.com/ainews/en)

**7. 亚马逊据报 75 亿美元拿下 Decart：买的不是视频模型，是"芯片可移植性"**

亚马逊据报 11 月 23 日已同意收购 Decart 的优化栈技术及创始人团队，价格约 75 亿美元（Bloomberg 口径；以色列媒体称含现金、股票与分期，创始人留任 5 年、部分款项第 5 年才到账）；亚马逊未确认价格，Decart 未置评。Decart 真正值钱的不是视频模型 Lucy/Oasis，而是让模型在英伟达 GPU、谷歌 TPU、亚马逊 Trainium 之间无缝迁移的优化软件（DOS）；AWS re:Invent 今天（11 月 30 日）开幕，Globes 预期交易将在会上官宣。

为什么值得知道：75 亿买的不是模型，是"芯片可移植性"——亚马逊要把 Trainium 卖给外部客户（计划 2027 年底），先得解决"离开英伟达就跑不动"的问题；今天 re:Invent 开幕即见分晓。

来源：[Motley Fool（11 月 29 日）](https://www.fool.com/investing/2026/11/29/what-amazon-is-really-buying-in-its-decart-deal/)、[DataFLOQ（11 月 23 日）](https://datafloq.com/amazons-decart-deal-why-a-chip-portability-startup-could-be-worth-7b-to-a-hyperscaler/)

**8. 腾讯 CraftBuddy 扩大内测：一句话生成游戏，100 万元创作者奖金开路**

腾讯 AI 游戏创作平台 CraftBuddy 扩大内测：一句话生成 2D/3D 游戏，支持 MCP，内置 4 万多个预制美术资产，设 100 万元创作者奖金；平台源自腾讯游戏生态研发团队，5 月以代号 Craft 亮相、9 月正式命名。另有消息称腾讯 7–9 月已在自家应用内推出约 8 款垂类 AI agent（从 CraftBuddy 到 MusicBuddy）。

为什么值得知道：一句话生成游戏正在从"演示"变成"平台 + 奖金 + 分发"的完整链条；腾讯一次推 8 个垂类 agent，说明大厂的打法已从"一个超级应用"转向"每个场景一个 agent"。

来源：[Pandaily](https://pandaily.com/tencent-vertical-ai-agents-craftbuddy-musicbuddy-lightvela-jul-sep-2026)、[AITNT（11 月 30 日）](https://www.aitntnews.com/ainews/en)

**9. Google 预告 12 月核心更新：11 月更新刚跑完，下一次又来了**

Google 11 月 24 日在搜索状态面板预告：12 月核心更新将于 12 月内发布，重点改进对更长、更复杂问题的理解与个性化结果；11 月核心更新同日完成（11 月 10 日启动、历时 14 天）。同周：沃尔玛向 Meta 的 Muse 开放黑五结账、Pinterest 接入微软广告并给家长 AI 内容开关。

为什么值得知道：做内容与 SEO 的人注意——11 月更新刚跑完、12 月又来一次，排名波动会连着来；对更长更复杂问题的理解能力提升，意味着 AI 概览与长尾问答的权重还在加大。

来源：[hubStudio（11 月 28 日）](https://www.hubstudio.ai/resources/insights/ai-news-december-core-update-november-2026)

## 二、技术分享·好实践

**1. Claude Code 工作流：从单会话到多 agent 扇出，核心是"给它一个能返回 pass/fail 的检查"**

[https://roughworks.ca/blog/claude-code-workflows/](https://roughworks.ca/blog/claude-code-workflows/)

讲了什么：把"Claude Code 工作流"拆成两件事：日常单会话的"计划—构建—验证"循环，和用脚本编排几十个子 agent 的动态工作流；最关键的一步是给 Claude 一个能返回 pass/fail 的检查（测试、构建退出码、linter、浏览器截图对照），否则"看起来做完了"就是它停下的唯一标准；扇出只适合"宽、独立、机械"到能一次描述清楚的任务，第二 agent 复核第一 agent 的结论是推荐的 pipeline 形状。

为什么有效：全文的骨架是一句反常识的判断——"验证世界，不只验证 diff"；证据是作者自己的失败故事（松散的单会话习惯被扇出放大），不是功能罗列，读者读完能直接对照自己的流程找漏。

可以直接借的一招：讲 agent 工作流时，别先讲"能并行多少个"，先讲"你的检查是什么"——一个 pass/fail 检查，比十个并行 agent 更能决定结果质量。

**2. Claude Maxxing：Anthropic 工程师真正用的 6 个习惯，来自 40 万次真实会话的研究**

[https://medium.com/@AdityaZ/claude-maxxing-4510b5c91e1b](https://medium.com/@AdityaZ/claude-maxxing-4510b5c91e1b)

讲了什么：作者摒弃"50 条 Claude 技巧"式帖子，转而依据 Anthropic 官方文档、Claude Code 建造者 Boris Cherny 的建议，以及 Anthropic 对约 40 万次真实 Claude Code 会话的研究，总结 6 个习惯：核心是把指令分成"Claude 决定"（提示词、CLAUDE.md、skill，模型通常会遵守）与"工具强制"（hook、拒绝规则、测试、CI，每次必执行）两类；以及"先让 Claude 采访你再写 SPEC.md"、"告诉它你看不见的东西"、"给它一个能跑的检查"等。

为什么有效：钩子是"Anthropic 自己人真正怎么做"这个信源优势，正文用"决定 vs 强制"的二分法一次讲清"提示词什么时候够用、什么时候必须上硬规则"，读者不用再猜"为什么我写了规则它还不听"。

可以直接借的一招：写技巧帖时，先给一个"什么情况下用什么手段"的二分框架，再往里填习惯——读者记住的是框架，不是第 3 条第 2 款。

**3. 七步从零做一个 Claude Code skill：description 是最重要的一行**

[https://medium.com/@ahadi3935/build-your-own-ai-skill-step-by-step-claude-code-skills-tutorial-a673b205c81a](https://medium.com/@ahadi3935/build-your-own-ai-skill-step-by-step-claude-code-skills-tutorial-a673b205c81a)

讲了什么：手把手做一个 release-notes skill：建文件夹、写 frontmatter（name + description）、写步骤、给实时数据（`!`git log``）、测试、传参 `$ARGUMENTS`、加 supporting files；强调 description 是最重要的一行——它是 Claude 决定是否调用这个 skill 的依据；还列了 5 个常见错误与 3 个下一步可做的 skill（PR 描述、代码评审清单、bug 报告格式化）。

为什么有效：教程的钩子是"十分钟、七步、一个真能用的 skill"，每一步都有可复制的代码块，读者照着做就能出成果；结尾的"3 个下一步"把一次阅读变成了三次练习，收藏率自然高。

可以直接借的一招：写教程时，第一步就给一个"十分钟后你能得到什么"的具体交付物，再把步骤拆到每步都有可粘贴的代码——读者是冲着交付物来的，不是冲着概念来的。

**4. Claude Code 完整教程：新会话默认 auto 模式，`/cost` 是 `/usage` 的别名**

[https://devhunt.org/blog/how-to-use-claude-code](https://devhunt.org/blog/how-to-use-claude-code)

讲了什么：11 月 9 日发布的 19 分钟教程，从安装、首次会话、权限模式与 plan 模式、CLAUDE.md、日常 bug 修复与 PR、CI headless 运行，到 Anthropic 最新推荐的最佳实践；点出两个今年变了的默认值：新会话现在默认 auto 模式（不再是处处审批），`/cost` 是 `/usage` 的别名；另附数据：企业用户每开发者每活跃日平均成本约 $13，90% 用户在 $30 以内。

为什么有效：钩子是"按 2026 年 11 月的文档逐条核对过"这个时效承诺——Claude Code 改得太快，旧教程的默认值全是错的；正文用"第一次会话五步"给新手一条直线，再把成本数字放在开头，读者先算账、再动手。

可以直接借的一招：写快速变化的工具教程时，开头先写"本文按某月文档核对"与"两个已变的默认值"，时效性本身就是转发理由。

**5. "AI 破解 RSA"辟谣范本：896 位到 2048 位之间，还差 1,152 位**

[https://fourweekmba.com/ai-broke-rsa-checked-ai-aided-records-1152-bits-short/](https://fourweekmba.com/ai-broke-rsa-checked-ai-aided-records-1152-bits-short/)

讲了什么：逐项核查"AI 破解加密"的说法：公开纪录是 896 位（RSA-896，9 月 Claude 协助分解），距 2048 位还差 1,152 位；Cognition 的 Devin 9 月 3 日分解了 862 位的 RSA-260（约 4,900 GPU-days）；Weis 本人写明"不影响已部署的 RSA-2048 密钥"；截至 11 月 29 日，没有任何实验室公布密码分析成果、没有任何监管机构确认。

为什么有效：钩子是一个减法（2048 − 896 = 1152）——一个数字就把恐慌的尺寸量出来了；证据形式是"每条说法—原始出处—状态"三栏对照，读者不用信作者，只用看算术。

可以直接借的一招：辟谣类帖子别写"别慌"，写一道减法——把"传闻的数字"与"实际的数字"并排，恐慌的尺寸自己会说话。

**6. DeepMind 工程师的 Gemini 4 Neon 用法：删冲突规则、按需加载 Skills**

[https://www.aitntnews.com/ainews/en](https://www.aitntnews.com/ainews/en)

讲了什么：Google DeepMind Staff Engineer Philipp Schmid 给 Gemini 4 Neon 用户的四条建议：删掉冲突与重复的规则、只在需要时加载 Skills、用 JSON Schema 定义工具、用 handoff 文件跨会话接续工作。

为什么有效：钩子是"模型建造者本人怎么用"的信源优势，正文只有四条、每条都是一个动作，没有一句正确的废话——读者读完立刻能打开自己的配置照着改。

可以直接借的一招：转述专家建议时，别扩写成文章——保留"人名 + 四个动作"的原样，越短越像内部消息，转发者越愿意当搬运工。
