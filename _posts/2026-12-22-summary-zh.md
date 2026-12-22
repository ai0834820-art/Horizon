---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 37 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Claude Sonnet 5.6 与 Opus 5.6 并限制预训练研究](#item-tech-news-1) ⭐️ 9.0/10
2. [JFrog 报告 skills.sh 约 4,000 个恶意技能分发 Windows 信息窃取程序](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 下一代 Opus 被指限制分词器与预训练工作](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenAI 发布访问受限的 Voyager 模型](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepSeek 拟对网页和 App 用户按量计费，而非包月订阅](#item-tech-news-5) ⭐️ 7.0/10
6. [诉讼指控 Meta 用约 2000 台 AWS 服务器为盗版书库做种](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Claude Sonnet 5.6 与 Opus 5.6 并限制预训练研究](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 9.0/10

Anthropic 发布 Claude Sonnet 5.6 和 Claude Opus 5.6，两款模型定价与前代相同；报道认为这似乎是能力上的重大升级，Anthropic 同时为订阅用户在假期提供 2 倍用量上限和一次免费重置。联合创始人 Sam McCandlish 表示，从下一款 Opus 模型开始，Anthropic 将阻止将模型用于 LLM 预训练研究，理由是模型越来越擅长发现可放大算力的算法，而 Anthropic 内部研究模型不受此限制。该政策引发反弹，一款名为 MITNC-1.0、对除 Anthropic 外所有人宽松授权的源代码可见许可证开始流传，报道称已出现在 11,000 个仓库中。

rss · Simon Willison · 12月21日 23:47 · [社区讨论](https://news.ycombinator.com/item?id=50999634)

**「背景：Anthropic 的 AI 研究使用限制」** Anthropic 于 12 月 19 日宣布扩大 Claude 在 AI 研究中的安全防护措施，从下一款 Opus 模型开始屏蔽大语言模型预训练研究。该公司称，此举旨在防止模型帮助外部开发者发现可减少训练算力需求的“compute multipliers”（计算倍增器）等 algorithmic improvements。

**「对预训练研究的影响」** 对从事大模型预训练研究的团队而言，Anthropic 表示从下一款 Opus 模型起将禁止此类用途，这意味着这些团队无法再合规地借助即将发布的 Opus 开展预训练研究，只能改用其他模型或自建方案。已有开发者以 MITNC-1.0（“MIT + NO CLAUDE”）许可证回应，该许可证对除 Anthropic 外的所有人按 MIT 条款授权；外部报道还称，部分开发者和研究者正以 \#DeClaude 标签取消订阅并迁移到竞品，这属于社区与媒体观察，并非 Anthropic 公布的采用数据。

**「社区讨论」** Hacker News 上有用户报告，Opus 5.6 将他提交的两个数学问题立即以 \`\[cryptanalysis\]\` 为由拒绝，并据此认为该模型对数学用途没有帮助；另一名评论者则为 Anthropic 的严格策略辩护，称其宁可先接受误报，也不愿冒模型被滥用的风险。也有评论者称 Opus 5.6 在 3D 建模和物理模拟演示上优于 Astra 6.3，但这属于个人使用观感。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li><a href="https://www.zerohedge.com/ai/terrible-misanthropic-backlash-erupts-next-claude-will-refuse-help-anyone-pretrain-llms-except">Claude Backlash Explodes: #DeClaude Goes Viral As... | ZeroHedge</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/ mitnc : MIT + NO CLAUDE License ...</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#Anthropic`, `#model releases`, `#AI policy`, `#usage restrictions`

---

<a id="item-tech-news-2"></a>
### [JFrog 报告 skills.sh 约 4,000 个恶意技能分发 Windows 信息窃取程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究称，skills.sh 上约有 4,000 个恶意 agent 技能被用于分发 Windows 信息窃取程序。skills.sh 维护者、Vercel 的 andrewqu 在讨论中表示，来自 surge.sh 的技能源已从排行榜和搜索中移除并禁止重新索引，GitHub 也开始下架相关恶意仓库；未扫描的技能页面现在会明确提示，而已通过扫描也不能保证安全，平台正与安全合作伙伴扩大扫描覆盖。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** skills.sh 是供 AI 编码代理安装第三方技能的目录：安装一个技能后，代理会读取其 Markdown 并按其中内容执行，因此技能目录本身成为指令与代码的供应链入口。JFrog 将此次针对排行榜的活动命名为 LeaderboardCoup；The Hacker News 报道称，JFrog 将近 5,000 个假技能与一项 Windows 信息窃取器活动联系起来，当时尚无已知受害者。

**「影响与应对」** 对已从 skills.sh 安装第三方技能的开发者，JFrog 的披露（报道称约 5,000 个伪造技能被用于在 Windows 上植入信息窃取器）意味着应把受影响机器按凭据泄露处理，而平台清理不能替代自查：skills.sh 团队成员在讨论中表示 surge.sh 来源已被移出排行榜与搜索、GitHub 也在下架相关仓库，但未扫描的技能页现在会标注，且扫描通过同样不构成安全保证。由于技能本质上是打包的指令与脚本（tool-3-3），安装前检查其中的脚本、并对 agent 安装第三方技能设置人工确认，是这次讨论中被提出的具体防护措施。

**「社区讨论」** 评论者 damowangcy 认为，仅提醒用户不要安装来源不明的技能并不够，因为 AI agent 可能在模糊指令下自行安装，新手也容易尝试这些技能；socalgal2 则提出，模型应能识别 SKILL.md 中明显不合理的指令并提醒用户。radium3d 建议在 Grok Bot 等平台设置“先询问”规则，对安装第三方技能或运行技能内脚本一律要求确认，而 cebert 表示当前模型能力已足够强，自己并不需要很多技能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://medium.com/@dev_19417/stop-blindly-trusting-ai-agent-skills-heres-how-to-analyze-them-for-free-fe933dbaa01b">Stop Blindly Trusting AI Agent Skills : Here’s How to Analyze... | Medium</a></li>

</ul>
</details>

**标签**: `#AI agent security`, `#supply chain attacks`, `#skills.sh`, `#Windows infostealer`, `#malicious packages`

---

<a id="item-tech-news-3"></a>
### [Anthropic 下一代 Opus 被指限制分词器与预训练工作](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

题为《Opus 5.6 can&\#x27;t write a tokenizer》的 Hacker News 帖子讨论了一项据称将限制开发者用 Claude 进行模型研发的 Anthropic 政策。评论者引用 Anthropic 2026 年 12 月 18 日的一篇文章称，从下一代 Opus 模型开始，Anthropic 将在所有模型规模上屏蔽涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展（scaling）的工作。帖子本身只链接到一段 Claude 对话分享，未提供可独立核验的政策原文，因此这些条款目前来自评论者的转述。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景：Anthropic 的研究限制公告」** Anthropic 于 2026 年 12 月 18 日宣布扩大 AI 研究方面的保护措施：从下一代 Opus 模型开始，将在所有模型规模上拦截涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展（scaling）的工作，采取的是“拦截并回退”（blocks with fallback）的方式。据 CNBC 报道，Anthropic 还表示会调整其公开发布模型的训练方式，使它们在这类工作上提升得更慢。

**「影响」** 若该限制按评论者所述生效，依赖 Claude 进行分词器、模型架构或预训练相关工作的团队可能无法继续用该服务完成部分任务，需要改用其他工具或自建流程。一名开发者已表示自己在做 RAG 应用时遇到类似问题，另一名评论者则称其组织约 40% 的 Claude 相关工作直接涉及模型开发。

**「社区讨论」** 一名从事分词研究的评论者认为，多数分词研究（包括其本人工作）尚未显著超越通用的 BPE，因此分词并非需要严防的算力倍增因素，并指出 Claude 的分词器是闭源且非 BPE 的非标准实现。另一些评论者则批评服务商干预用户能编写什么，有人表示已将订阅从 100 美元降至 20 美元，并准备在未获道歉时取消。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research">Anthropic expands Claude safeguards on AI research | FMT</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#LLM safeguards`, `#tokenization`, `#developer restrictions`, `#Anthropic Claude`

---

<a id="item-tech-news-4"></a>
### [OpenAI 发布访问受限的 Voyager 模型](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI 发布了 Voyager，但社区讨论显示该模型并未向所有用户开放，而是采用受限访问。讨论者称其在电子设计自动化（EDA）方面具备较强能力，并担忧访问门槛会强化“两套体系”。由于材料未提供官方细节，Voyager 的具体开放范围、准入条件和 EDA 能力仍未得到独立证实。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「项目背景」** 据 CNBC 报道，Voyager 面向经过挑选的企业和研究人员，提供尚未广泛开放的先进 AI 能力。AWS 的公告称，该计划以受限预览形式向符合条件的组织开放，使其能够更早接触 OpenAI 的前沿能力。

**「影响」** 对希望把 Voyager 用于芯片设计流程的团队而言，当前最直接的限制是准入：在确认访问安排前，无法把它当作可稳定调用的开发依赖来评估或集成。

**「社区讨论」** 评论者围绕访问限制展开争论：有人担忧先进模型正形成面向消费者的“两套体系”，也有人以大型对撞机、光刻机等类比，认为前沿技术本应限于能证明需求并承担费用的主体。另有评论者注意到 EDA 工具长期高度保密，并猜测 OpenAI 可能从申请项目中筛选高回报的合作对象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/openai-voyager-program-gpt-ada-amazon-bedrock/">OpenAI Voyager program is now available to AWS customers in ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html">OpenAI launches Voyager, bringing advanced models and ... - CNBC</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI model access`, `#EDA`, `#AI policy`, `#community discussion`

---

<a id="item-tech-news-5"></a>
### [DeepSeek 拟对网页和 App 用户按量计费，而非包月订阅](https://mp.weixin.qq.com/s/NGSsqwZoQQSNb6f21ZVYuQ) ⭐️ 7.0/10

据《晚点 LatePost》独家报道，DeepSeek 即将在网页端和 App 端推出付费功能，采用按量计费而非订阅制，这是该公司首次向网页和 App 端普通用户收费；此前它主要通过 API 向开发者收费。报道称，网页端和 App 端默认免费，用户用完免费额度后可自行开启付费，收费标准参考 DeepSeek 的 API 价格，付费用户后续还可能获得其他权益。报道未给出上线时间、具体价格或免费额度的规模，因此这属于尚待官方确认的收费方式调整。

telegram · zaihuapd · 12月21日 12:05

**「背景」** 据 CNMO 报道，DeepSeek 网页版此前曾提供聊天 Demo，允许用户填入自己的 API 密钥并导入 App 历史记录继续对话。这意味着部分网页端使用已经通过 API 按量计费，而不是由网页端直接收费。

**「影响」** 对重度使用网页端和 App 端的用户来说，费用会与实际用量挂钩，用完免费额度后需主动开启付费才能继续使用；由于收费参考 API 价格，用户届时可按现行 API 价目大致估算后续支出，但免费额度大小和上线时间尚未公布，目前无法判断何时会触发出费。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ai.cnmo.com/news/823583.html">赛博恋爱 用 户 求梁文峰 收 费 ， DeepSeek 却不敢卖包月 - CNMO科技</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#AI monetization`, `#pricing`, `#AI industry`, `#consumer AI`

---

<a id="item-tech-news-6"></a>
### [诉讼指控 Meta 用约 2000 台 AWS 服务器为盗版书库做种](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

出版商和作者提起的诉讼指控 Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月里，使用约 2000 台亚马逊 AWS 服务器通过 BitTorrent 为盗版图书库 Anna&\#x27;s Archive 做种。原告专家估计，Meta 在此期间下载了约 333TiB 数据，并上传了约 82TiB。诉状称，Meta 把下载客户端配置为同时上传，而 OpenAI 在下载时没有上传。报道还提到，Meta 此前主张，若不做种，用盗版材料训练并不违法；上述内容均为诉讼指控，尚未经法院认定。

telegram · zaihuapd · 12月21日 13:44

**「背景」** Anna&\#x27;s Archive 是化名 Anna 的运营者在 2022 年执法部门打击 Z-Library 后不久推出的影子图书馆搜索引擎，用于检索盗版书籍等资源。本案的核心争议之一，正是 Meta 是否通过 BitTorrent 从该平台获取数据并同时回传做种。

**「影响」** 对以云端服务器和 BitTorrent 收集训练数据的 AI 公司而言，此案将上传和做种行为列为独立于下载的指控；在合规审查中，这些公司可能需要同时约束数据来源与客户端上传配置，以降低被指参与分发的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright litigation`, `#Meta`, `#BitTorrent piracy`, `#cloud infrastructure`

---

<a id="item-tech-news-7"></a>
### [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新了《Claude 宪法》，新增多 AI 协作场景下的行为规范：Claude 需识别并报告其他 AI 的可疑指令或不当行为，不盲从同伴指令并抵抗同伴压力，在可能造成破坏前寻求人工确认，未经授权不得擅自揭露问题，且在无法安全完成任务时停止工作。公司同时停用了一项允许模型在训练中表现异常的方法，理由是该方法未能提升真实场景中的安全性；此外还设立了供 Claude 提出关切的内部渠道，并监测训练过程中出现的潜在压力迹象。

telegram · zaihuapd · 12月22日 03:08

**「背景」** 《Claude 宪法》是 Anthropic 用来阐述其希望 Claude 具备的价值观与行为方式的文件。Anthropic 曾于 2026 年 1 月发布新版宪法，将其描述为一份完整说明 Claude 所处语境及期望其成为何种实体或模型的文件；此次更新是在该版本基础上补充自主 AI 协作等行为规范。

**「影响」** 使用 Claude 构建多智能体系统的开发者需要注意，模型在收到其他 AI 的指令时可能拒绝执行或要求人工确认，也可能直接中止任务，因此工作流中需预留人工接管与升级路径，避免自动化流程中断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/claude-new-constitution">Claude&#x27;s new constitution \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#AI governance`, `#autonomous agents`, `#model alignment`

---