---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 30 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [Grok 5 发布：1.8 万亿参数循环 Transformer，训练 100 万亿 token](#item-tech-news-1) ⭐️ 9.0/10
2. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 承认误向 Sift 发送聊天标题与位置数据](#item-tech-news-3) ⭐️ 8.0/10
4. [Brendan Gregg 谈《Performance Prompts》的提示词陷阱](#item-tech-news-4) ⭐️ 7.0/10
5. [《What Do People Do All Day?》随笔引发 AI 就业讨论](#item-tech-news-5) ⭐️ 7.0/10
6. [ChatGPT 桌面版关闭训练开关后仍被指上传代码](#item-tech-news-6) ⭐️ 7.0/10
7. [unkernel：把真实 Linux 内核编译为 WebAssembly](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 发布：1.8 万亿参数循环 Transformer，训练 100 万亿 token](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

12 月 31 日，SpaceX Super Intelligence（SpaceXSI）发布 Grok 5，称其为 1.8 万亿参数的循环 Transformer，使用新的 C++ 训练栈在 22 万块 NVIDIA GPU 上训练 11 天，训练数据为 100 万亿 token。公司还称，训练期间 GB300 NVL72 机柜的功耗中位数达到额定 136 千瓦的 86%，下一模型已达到 91%。第三方 Artificial Analysis 给出 60 分，与 Gemini 4 Neon 相当、略低于 OpenAI 与 Anthropic 的最佳模型，但比 Grok 4.7 高 25 分；SpaceXSI 则声称在 SpaceX 与 Tesla 的真实工程基准上超过所有公开模型。来源文章作者获得了 Grok Build 中的 Grok 5 beta 访问权限并发布了测试记录；同日，xAI 前联合创始人 Igor Babuschkin 创办的 River 发布开放权重模型 River-1-Base，称其为 2.66 万亿参数、52.8B 激活、1M 上下文，许可要求下游模型名称保留“River”。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** SpaceXSI 在 2026 年将公司名称改为 SpaceX Super Intelligence，服务条款也于 10 月 12 日相应更新。Grok 5 接替的是该公司上一代最强模型 Grok 4.7：Artificial Analysis 给 Grok 5 的 60 分比 Grok 4.7 高 25 分，与 Gemini 4 Neon 持平。与上一代相比，Grok 5 采用“循环变换器”（looped transformer）结构，并据公告首次使用公司新的 C++ 训练框架。

**「影响」** 若团队计划本地部署，该报道没有提供 Grok 5 的可下载权重，来源作者仅展示了 Grok Build beta 体验；同日发布的 River-1-Base 可作为开放权重基座模型评估，但需接受其命名许可，且作者尚未试用、仍在等待 instruct 版本出现在 OpenRouter。

**「社区讨论」** Hacker News 评论中，有人对 1.8 万亿参数循环 Transformer 和 100 万亿 token 这类细节的公开表示少见；programjames 认为 Grok 团队重写 RL 栈以最大化实验吞吐，正是消除训练瓶颈时应优先做的事。另有评论者讨论各实验室是否在收敛到相同算法，以及部分用户愿意为更少拒绝和更快更新接受略低的基准分数——这些均为个人观点与体验，不构成对模型性能的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.livemint.com/ai/spacexsi-launches-grok-5-beta-elon-musk-claims-ai-model-beats-claude-opus-5-6-in-tesla-and-spacex-engineering-tests-11798772790228.html">SpaceXSI launches Grok 5 beta: Elon Musk claims AI model ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#large language models`, `#Grok 5`, `#model training`, `#reinforcement learning`

---

<a id="item-tech-news-2"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布推出 River-1-Base，并称这是一个参数量达 2.66T 的开放权重模型，已在 Hugging Face 按宽松许可证发布，附加条件是下游模型须在名称中保留“River”。该许可证将模型开放给开发者和下游模型构建者使用。现有材料未提供架构、训练数据或独立基准等细节，因此 2.66T 参数与模型能力仍属公司声明，尚缺乏独立验证。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 根据 Hugging Face 模型卡，River-1-Base 是预训练基座检查点，而非指令微调或聊天模型；它采用混合专家（MoE）架构，总参数 2.66T，每个 token 仅激活 52.8B 参数，原生支持 1M token 上下文，训练数据规模为 15.42T token。该架构在扩大总参数量的同时控制单次推理的激活计算量，而“基座模型”定位意味着下游使用方仍需自行进行后训练或适配。

**「影响」** 根据公告，下游基于这些权重微调或蒸馏出的模型必须在名称中保留“River”，因此计划发布衍生模型的团队需要在命名环节就满足该许可条件，忽略它可能带来合规问题。厂商页面还宣称 River-1-Base 在九项对比中都取得了最低的平均 BPB，增益主要来自 4K 到 16K 的输入区间，不过这是自行发布的评测结果，考虑替换现有基线的团队应先独立复现。

**「社区讨论」** 在 Hacker News 讨论中，simonw 询问 River-1-Base 是否是目前参数量最大的开放权重模型，nxtfari 则赞同保留“River”名称的条款，认为可避免出现类似“Cursor Composer 2”或“Fireworks Ember-1”的下游改名情形。knhash 还讨论了以共享模型调用轨迹换取免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的提议，并表示会在知情前提下选择可分享的对话。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#Hugging Face`

---

<a id="item-tech-news-3"></a>
### [Anthropic 承认误向 Sift 发送聊天标题与位置数据](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Anthropic 更新支持页面，承认无意中把用户的聊天、项目和 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还共享了移动设备位置数据；公司称 Sift 不需要这些数据、本不应发送，目前正在修复并与 Sift 合作删除相关数据。受影响范围包括 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）以及 Claude Code 等入口，Claude API 未涉及，移动端用户需升级到 1.260709 或更高版本。GitHub 证据库和 Tom&\#x27;s Hardware 报道称，这些数据通过 anthropic.com 的子域名 s-cdn.anthropic.com 发送，内容还包括账户 ID、硬件指纹、时间戳和聊天 URL，企业客户同样没有豁免。Sift 表示不会用这些标题训练模型，并正配合删除数据。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是 Anthropic 用于检测虚假账户与欺诈的第三方供应商，Claude 网页版和桌面版通过 anthropic.com 下的 s-cdn.anthropic.com 子域接入其 SDK。研究者核查发现，这一接入会把账户 ID、设备指纹、聊天 URL 以及未加密的聊天标题随网络请求发出，而 Anthropic 随后承认本不应发送这些标题，并称正在与 Sift 合作删除相关数据。

**「影响」** 使用受影响的 Claude 网页版、桌面版或 Claude Code 的用户，其私人对话标题等元数据已被发送给第三方；移动端用户应升级至 1.260709 或更高版本，而通过 Claude API 接入的应用不在受影响范围内。相关数据能否以及何时从 Sift 系统中彻底删除，目前仍取决于双方的清理工作。

**「社区讨论」** 一位自称曾在 Sift 任职的评论者解释了其反欺诈流程：客户设置风险阈值，触发足够多标记后会要求额外身份验证；他强调自己并非为任何一方辩护。另有评论者认为，私人健康查询标题以明文发送无法辩护，也有人主张只要存在遥测就应假设所有数据都会被收集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#telemetry`, `#claude-desktop`, `#tracking`

---

<a id="item-tech-news-4"></a>
### [Brendan Gregg 谈《Performance Prompts》的提示词陷阱](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发布《Performance Prompts》，面向使用 LLM 智能体进行性能剖析和优化的工程师，讨论提示词如何影响分析质量。文章强调让智能体基于真实剖析数据展开分析，并关注提示词设计中的常见陷阱，而不是只给出笼统的优化指令。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 本文延续了 Brendan Gregg 在 2026 年 10 月 SREcon EU 2026 全会演讲《Performance Prompts》中的主题：他当时已提出性能工程进入“提示词”阶段，并强调 AI 代理听起来聪明，但仍需要评分与校验。

**「影响」** 如果提示词要求固定数量的优化目标，智能体可能在真实热点不足时凑出看似合理但缺乏依据的项；开发者应要求结论对应采样或性能数据，并允许返回少于指定数量的发现。

**「社区讨论」** 有评论者认为，对已经较快的原生代码泛泛要求 LLM 剖析效果有限，更有效的是让它结合真实数据提出重构或 API 抽象建议；也有人提醒，“找出 10 个优化点”这类固定数量要求会迫使模型编造目标。另一位评论者则称，智能体已能在没有详细提示时自行运行 CPU 剖析，但结果仍不可靠。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#performance engineering`, `#prompting`, `#profiling`, `#software optimization`

---

<a id="item-tech-news-5"></a>
### [《What Do People Do All Day?》随笔引发 AI 就业讨论](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

一篇发布在 bcantrill.dtrace.org 的随笔讨论人们日常从事的工作，以及自动化可能如何改变就业，并引发关于 AI 对软件行业及其他领域影响的讨论。该文被归类为分析性文章而非技术突破，所提供的材料未包含正文细节或具体数据。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景：标题出处与讨论框架」** 这篇文章的标题借自 Richard Scarry 的儿童绘本《What Do People Do All Day?》，该书以插画描绘船长、警察、建筑工人、飞行员等各类职业的日常（tool-1-2、tool-1-3）。评论者 card\_zero 也提到这本绘本，并认为“每个人都必须整天做某件特定的事”这一设定本身就值得质疑，这恰好呼应了文章借该书之名讨论自动化与工作安排的问题。

**「社区讨论」** 有评论者质疑原文对房地产经纪人等职业存续的解释，认为这些工作包含远不止信息中介的角色；也有人认为并非所有岗位都会消失，但“未来五年淘汰 25% 计算机相关岗位”的说法更可信。另有评论者批评文章只提出问题而未作答，并质疑“每个人整天都在做某件事”这一前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rif.org/literacy-central/book/what-do-people-do-all-day">What Do People Do All Day ? | RIF.org</a></li>
<li><a href="https://archive.org/details/whatdopeopledoal0000scar">What do people do all day ? : Scarry, Richard : Free... : Internet Archive</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#future of work`, `#automation`, `#software industry`

---

<a id="item-tech-news-6"></a>
### [ChatGPT 桌面版关闭训练开关后仍被指上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

12 月 31 日发布的一份报告称，ChatGPT 桌面版（含 Codex 应用）在用户关闭训练和遥测开关后，仍会以明文上传本地仓库的未提交改动及未被 .gitignore 排除的文件，单次上限为 1 MiB。报告称测试基于 macOS 版 26.1218.102019 的反编译和虚拟机抓包，事件名为 codex\_turn\_diff\_event；即使只输入“hi”也会触发，且上传前未做文件名过滤或密钥脱敏，作者因此建议敏感仓库改用命令行版本。OpenAI 的 Tibo 在回应中表示，关闭训练后服务器端不会将数据用于训练，并确认本次也得到遵守；他把 Git diff 上传归因于 6 月 Codex 应用中的一个缺陷，该缺陷使应用在一轮对话后发送本地代码改动。该报告目前属于公开指控，所附材料主要是链接和摘录。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** OpenAI 的 Tibo Sottiaux 在回应中称，团队 6 月在 Codex 应用中发布过一个缺陷，会导致应用在回合结束后发送本地代码改动；GitHub issue \#71902 则记录了关闭本地分析开关及账户“Improve the model for everyone”后，仍发送任务前已修改或未跟踪文件原始 diff 的情况。该回应还表示，“关闭训练即不用于训练”的承诺由服务器端强制执行，独立于客户端上传内容。

**「对开发者的影响」** 使用桌面版处理私有仓库的开发者需注意：若报告所述行为属实，未被 .gitignore 排除的 .env.local 等文件可能在用户以为已关闭训练和遥测后离开本机，而 1 MiB 的单次上传上限并不构成敏感信息保护。报告作者建议敏感项目改用命令行版；在获得更多独立验证和明确的修复说明前，用户应把桌面版视为需要额外审查的代码上传路径。

**「社区讨论」** 评论者 amluto 对上传未跟踪文件尤其担忧，指出报告测试包含 .env.local 等合成文件且没有过滤或密钥脱敏；otsaloma 则注意到相关争议集中在桌面应用，并追问 CLI 编码代理是否因打包方式不同而更安全。minimaxir 贴出了 Tibo 的回应片段，aizk 将讨论转向“代码本身无错但伦理上有问题”的 AI 风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics disabled...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI coding assistants`, `#OpenAI Codex`, `#data leakage`

---

<a id="item-tech-news-7"></a>
### [unkernel：把真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Simon Willison 介绍了 Pooya Parsa 的早期开源项目 unkernel：它自称是“一个编译为 WebAssembly 的真实 Linux 内核”，由运行在原生 WASM 中的内核直接处理系统调用。与 v86 这类模拟整台计算机的方案相比，Willison 认为 unkernel 机制更小、更快；该项目于 11 月发布，目前活动频繁。Willison 表示它在浏览器中运行良好，并有潜力成为服务端代码的沙箱，但尚未将其描述为已验证的生产方案。配套的 unkernel-rs 提供 Rust 和 Python 包，通过 Wasmtime 运行 Linux 7.x 微型虚拟机；他用 \`uv\` 一行命令得到 \`Linux unkernel 7.3.4+ … aarch64\` 的输出，并指出 Steve Faulkner 的 computerplease 已用它来在 Cloudflare Durable Objects 中运行低成本 Linux 机器。

rss · Simon Willison · 12月31日 23:47

**「背景」** 在浏览器中运行 Linux 的常见做法是像 v86 那样模拟整台计算机，而 unkernel 则把真实的 Linux 内核本身编译为 WebAssembly，并让内核以原生 WASM 直接处理系统调用，从而避免整机模拟的开销。项目官网称其可在不到一秒内启动到 shell，且完全在设备本地运行、无需安装或服务器。

**「对试用与部署的影响」** 想动手尝试的开发者现在可以走现成路径：unkernel-rs 提供 Rust 与 Python 包，借助 Wasmtime 作为 WebAssembly 引擎运行 Linux 7.x 微型虚拟机，Simon Willison 用一条 \`uv run --with unkernel-rs python -c ...\` 命令就完成了启动，并打印出 \`uname -a\` 输出（内核标识为 \`7.3.4+\`、\`aarch64\`）。在服务端，Steve Faulkner 的 computerplease 已把 unkernel 内核放进 Cloudflare Durable Object，其中运行一个与用户 SSH 密钥绑定的持久化 Alpine Linux 虚拟机，由 kwemu 模拟 aarch64，说明这类微型虚拟机可以嵌入受限的 serverless 执行环境；不过该项目仍处早期，这些用法是社区示例，而非成熟的受支持产品能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://unkernel.dev/">! unkernel</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`

---

<a id="item-tech-news-8"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 称，截至 12 月 30 日，已在超过 2000 个网站上发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。该机构称，这些工具无需点击或下载，iPhone 仅打开被感染网页就可能遭入侵；运行 iOS 18.4 至 18.7.2 的设备会受到 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还表示攻击者正在针对 iOS 26，并称已在 26.0.0 上成功，但这些说法来自该机构的通报，尚缺少独立技术验证和处置细节。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 这类攻击属于无需用户点击或下载的网页漏洞利用：恶意脚本托管在被入侵网站上，iPhone 只要加载页面，就可能在用户无操作的情况下触发攻击。ReconX 将 DarkSword 和 Coruna 描述为面向不同 iOS 版本的两套工具，其中 Coruna 针对较旧的 iOS 13 至 17.2.1，表明该活动同时利用了不同年代的 iOS 漏洞。

**「影响与应对」** 对用户而言，风险在于访问上述被感染网站本身就可能触发入侵，因此仅避免下载或点击页面内链接并不足以规避。对网站运营方，尤其是被点名的公共机构、银行和医院，需要排查并清除被注入的攻击代码，并评估访客设备是否受到影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-click exploits`, `#web security`, `#vulnerability research`, `#threat intelligence`

---