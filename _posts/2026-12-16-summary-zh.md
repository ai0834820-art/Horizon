---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 40 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [OpenPilot 1.0 发布，端到端学习与安全记录受关注](#item-tech-news-1) ⭐️ 8.0/10
2. [研究者因苹果未回应而公开 iOS 零日漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 与 OpenAI Go SDK 使二进制增大 75 MB](#item-tech-news-3) ⭐️ 8.0/10
4. [Rtings 发现 LG 电视固件引用其名称并改变测试表现](#item-tech-news-4) ⭐️ 7.0/10
5. [谷歌推出 Gemini Decision 2 决策模型](#item-tech-news-5) ⭐️ 7.0/10
6. [AI 攻击工具放大技术债与攻防自动化落差](#item-tech-news-6) ⭐️ 7.0/10
7. [Go 项目要求贡献者先自查 LLM 辅助代码](#item-tech-news-7) ⭐️ 7.0/10
8. [iOS 27.3 重现 iCloud 私人中继 IP 泄露漏洞](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 内部平台同时运行约 4.3 万个智能体](#item-tech-news-9) ⭐️ 7.0/10
10. [免费 Gemini Mac 账户获后台 Computer Use](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [MI355X 多节点分离推理扩展 Kimi K3.1 Pro](#item-tech-blog-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenPilot 1.0 发布，端到端学习与安全记录受关注](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai 发布了 OpenPilot 1.0，这是面向受支持车型车主的开源驾驶辅助软件的重要版本更新。围绕该版本的讨论主要集中在其端到端学习驾驶模型、训练数据规模和真实道路安全记录；有评论引述发布材料称其从 1000 万分钟人类驾驶数据中端到端学习。由于材料未包含完整发布说明，1.0 的具体功能、支持车型和升级条件尚无法核实。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** comma.ai 的 openpilot 0.1 alpha 于十年前发布，此次 1.0 被公司描述为十年来首次让转向、油门和刹车全部由同一个端到端驾驶模型输出（该模型从 1000 万分钟人类驾驶数据中学习）。在此之前，美国国家公路交通安全管理局（NHTSA）已于 2026 年 9 月 21 日针对 comma.ai 的驾驶辅助设备启动初步评估 PE 26007，调查范围涵盖约 3 万台 comma three、comma 3X 和 comma four 设备以及 openpilot 软件。

**「影响」** 对已使用受支持车型的车主，社区反馈显示 OpenPilot 的实际价值主要出现在高速拥堵跟车和长途驾驶，可减轻原厂车道保持与自适应巡航的操作负担；但这些体验来自此前版本，1.0 的兼容车型与实际表现仍需按官方信息核实。

**「社区讨论」** 评论呈现明显分歧：长期用户称 OpenPilot 在走走停停的高速路况和长途驾驶中显著减轻负担，甚至表示只会购买受支持车型；另有评论引用美国 NHTSA 调查文件，担忧其安全记录并称已涉及至少两起事故和三人死亡，同时质疑 1000 万分钟训练数据不足以覆盖长尾场景。还有用户建议先将其作为提醒行人横穿的驾驶教练，而非直接用于自动驾驶。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://automotor.news/news/comma-ai-openpilot-device-crashes-investigation-pe26007/">comma . ai openpilot devices: NHTSA probe after five crashes</a></li>
<li><a href="https://www.cleverdude.com/content/nhtsa-investigates-comma-ai-driver-assistance-system-after-5-crashes-and-3-deaths/">NHTSA Investigates Comma . ai Driver-Assistance System After...</a></li>

</ul>
</details>

**标签**: `#openpilot`, `#autonomous driving`, `#open source`, `#end-to-end learning`, `#comma.ai`

---

<a id="item-tech-news-2"></a>
### [研究者因苹果未回应而公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

一名研究者公开了一个 iOS 零日漏洞，称在苹果未回应后选择披露。相关讨论称，该漏洞可能让任意应用无需权限或授权即可访问其他应用以及“照片”“文件”等系统应用的数据，且目前不清楚 App Store 审核能否阻止恶意应用利用。现有公开信息未说明受影响的 iOS 版本、修复状态或独立验证结果。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景」** iOS 通过沙箱机制把每个 App 的数据隔离在各自容器内，一个 App 若要读取其他 App 或系统自带 App 的文件，通常需要用户授权或具备相应权限、entitlement。据 AppleInsider 报道，研究者称他在通知 Apple 近五个月后才公开这个名为 Hotd0g 的缺陷；另一篇报道则指出报告日期为 7 月 24 日，公开时距报告约 140 天，研究者因此放弃了 Apple 的赏金。

**「影响」** 已安装的恶意应用可绕过沙盒读取或修改其他应用的本地文件，包括照片、文档和应用数据库，且无需额外权限；截至 12 月 14 日，iOS 27.2.1 和 iOS 27.3 测试版仍未修复。对处理敏感本地数据的开发者，Hacker News 讨论建议加密用户数据并在读取资源前校验其完整性，以降低数据被窃取或篡改的风险。

**「社区讨论」** 漏洞发布者 lostfnm 表示他没有反复跟进报告，认为苹果有足够资源加快漏洞赏金流程；其他评论者则强调该漏洞无需权限即可跨应用读取数据、审核能否拦截尚不明确，并批评苹果的沉默与响应能力。讨论还涉及研究者是否有义务持续催促厂商，以及苹果应如何处理此类披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd0g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://shattered.io/ios-zero-day-hotd0g-bounty-forfeited-140-days-after-apple-report-dec-16/">iOS Zero-Day hotd0g Posted 140 Days After Apple Report</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://news.ycombinator.com/item?id=50906571">Researcher releases iOS zero - day after no response... | Hacker News</a></li>
<li><a href="https://recomixtech.com/uyazvimost-ios-27-hotd0g/">Уязвимость iOS 27 открывает приложениям чужие файлы на...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day disclosure`, `#vulnerability research`, `#Apple bug bounty`, `#mobile privacy`

---

<a id="item-tech-news-3"></a>
### [Anthropic 与 OpenAI Go SDK 使二进制增大 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 8.0/10

一篇 Go 二进制体积调查称，同时使用 Anthropic 与 OpenAI 的 Go SDK 会使其程序体积增加约 75 MB，并把主要原因指向依赖膨胀和方法裁剪失效。OpenAI 的 API 工程师在 Hacker News 评论中表示，团队查看该文后已把 openai-go 的二进制大小削减 20%，还在研究进一步缩小体积的修复。该 20% 是 OpenAI 方面在评论中给出的说法，并非独立测量结果。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景」** Go 链接器在构建时会尝试删除不可达的代码和方法以缩小二进制，但这种裁剪取决于它能否确定相关类型和方法不会被间接使用。反射、接口转换或依赖包中的特定用法，可能让更多方法和实现保持可达，从而放大 SDK 引入的体积开销。

**「影响」** 对使用这些 SDK 的 Go 开发者，最终产物的分发体积可能因此增加数十 MB，发布前需要检查依赖图和二进制中的方法裁剪情况，再决定是否采用 SDK 或改为直接调用 HTTP API。

**「社区讨论」** 有评论者主张绕过官方 SDK：Alexander9 称其覆盖七家服务商（含流式调用）的 Go agent harness 仅增加约 0.2 MB，alerighi 和 bob1029 也分别批评 OpenAI 的 Python 包安装慢和 .NET SDK 功能滞后。julesrms 则报告，Juggler 桌面应用在包含 Anthropic、OpenAI 等 SDK 的情况下仍将多平台下载控制在约 30 MB，并称 html/template 只是四个阻断方法裁剪的因素之一。

**标签**: `#Go`, `#binary size`, `#OpenAI SDK`, `#Anthropic SDK`, `#dependency bloat`

---

<a id="item-tech-news-4"></a>
### [Rtings 发现 LG 电视固件引用其名称并改变测试表现](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings 发现部分 LG 电视固件包含对其名称的引用，并在检测到其测试内容时表现出不同行为。LG 随后发布 43.22.38 版固件；Rtings 测试后表示，该更新修复了真实内容播放时的抖动问题，并移除了抖动功能中的 RTINGS 引用。但 SDR 亮度和白平衡功能仍保留 RTINGS 引用，Rtings 称将复测抖动并更新相关评测。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**「背景」** 据 FlatpanelsHD 报道，Rtings 是在收到读者线索后，几个月前先在一台 LG 电视的固件里发现与其测试方法相关的引用；随后它反编译了 LG、三星、TCL 和海信等品牌电视的固件，并在多家厂商的固件中发现类似引用，其中一个实例同时出现了“Rtings”“judder”和“fix”。

**「影响」** 受影响 LG 电视的用户可安装 43.22.38 版固件以解决真实内容中的抖动问题；但由于 SDR 亮度和白平衡功能仍引用 RTINGS，依赖旧版评测结论的购买判断宜等待 Rtings 的复测结果。

**「社区讨论」** 评论者质疑这类测试是否合理：bawolff 认为，要求电视识别被放大到 4K 的 480p 内容再用另一算法处理并不合理，并怀疑厂商是在针对有缺陷的基准取巧。0cf8612b2e1e 追问这是否构成欺诈，或厂商能否辩称从未对第三方基准结果作出承诺；wodenokoto 则询问为何电视只在识别测试视频时才能处理 25 帧内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.flatpanelshd.com/news.php?subaction=showfull&amp;id=1797411620">TV brands caught building benchmark detection into firmware</a></li>

</ul>
</details>

**标签**: `#consumer-electronics`, `#benchmark-integrity`, `#firmware`, `#hardware-testing`, `#lg`

---

<a id="item-tech-news-5"></a>
### [谷歌推出 Gemini Decision 2 决策模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 7.0/10

谷歌发布了一款面向决策任务的 Gemini 模型 Gemini Decision 2，官方页面主要链接到 Artificial Analysis 的 Decision Index 评测，所提供的材料中没有给出模型版本细节、可用范围或定价信息。该公告在 Hacker News 上引发 425 分、122 条评论的讨论，多名用户报告了自行测试结果：一位用户用其在含 130 个候选年份的列表中标注硬币图像，年份与类型准确率约为 93%，但成本约为某个 gemini 系列模型的两倍；另一位用户称其相对某竞品准确率仅有小幅提升，而对方速度快 3.3 倍、成本低 60%。这些均为个人测试结果，并非独立评测或厂商确认的性能数据。

hackernews · ravenical · 12月15日 22:07 · [社区讨论](https://news.ycombinator.com/item?id=50911482)

**「背景」** Google 的决策模型不同于逐 token 生成回复的对话模型：它对文本、图像、音频和视频输入直接评分，用于在毫秒级回答复杂判断问题，并且不收取输出 token 费用。Gemini Decision 2 是 Google 决策 API 中 Gemini Decision 1 的继任版本，其模型页面称相较前代提升了准确率并降低了延迟。

**「影响」** 已有用户测试显示，该模型在特定图像分类任务上的准确率提升伴随着约两倍的单次调用成本，因此以“每次决策成本”而非单次准确率来比较模型，对预算敏感的应用更为关键。由于公开证据主要是个人任务上的样本，开发者在将其用于自有流程前，需要在自身分布外任务上做基准测试。

**「社区讨论」** 讨论的核心分歧是准确率与速度、成本之间的取舍：一位用户认为该模型在准确率上只是小幅领先，但速度与价格明显落后于名为 Jev 的竞品，另一位用户则判断 Jev 很可能是经过重度基准优化的 Qwen 3.5，因而在分布外任务上表现不佳。还有评论者提出谷歌长期积累的训练数据是其模型表现的核心优势，但这属于个人观点而非已证实结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2 : A frontier decision model</a></li>
<li><a href="https://openrouter.ai/google/gemini-decision-2">Gemini Decision 2 - API Pricing &amp; Benchmarks | OpenRouter</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#Google AI`, `#decision models`, `#LLM benchmarks`, `#model release`

---

<a id="item-tech-news-6"></a>
### [AI 攻击工具放大技术债与攻防自动化落差](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

一则分析指出，AI 攻击工具正在利用长期积累的技术债务扩大攻击面，而防御响应仍主要依靠人工，形成自动化进攻与手动防御之间的落差。现有材料未列出具体工具名称、版本或实测数据，相关判断属于趋势分析。Hacker News 讨论集中在防御自动化滞后、网络安全前沿模型多为闭源，以及是否应通过减少互联网暴露来收缩攻击面。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「背景：ARTEX 与自动化攻击工具的兴起」** ARTEX 是一款 2026 年 7 月首次在 GitHub 上发布的 AI 自主渗透测试工具。外部报道将其描述为一个为模型提供预置工具的框架，这些工具包括网络侦察、Web 应用测绘、WebShell 上传和浏览器攻击，每次探测结果都会自动驱动下一次决策，因此无需等待人工介入即可沿着线索继续攻击。2026 年 11 月底，微软与 TrustedSec 等机构先后发文提醒威胁行为者滥用该框架；12 月初，FBI 也加入多家安全公司之列，警告由 ARTEX 引发的自动化攻击出现激增。

**「影响」** 对运行大量遗留系统、仍以人工流程处置告警的组织而言，直接后果是事件响应速度成为瓶颈；评论中的从业者称，其组织已花费大量时间处置类似事件。若攻击工具能依据前一步反馈自动寻找下一个漏洞，手工响应和协调成本还会进一步上升。

**「社区讨论」** 评论者普遍关注攻防自动化不对称：一位从业者报告其组织曾为此投入大量时间灭火，另一位质疑为何没有类似 ARTEX 的自动化防御工具，并推测网络安全前沿模型多为闭源限制了防御研究。也有评论者担忧，若攻击面持续扩大，长期方案可能只能转向减少互联网暴露、隔离敏感系统或收紧对云和第三方服务的信任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/">What defenders need to know about ARTEX, the agentic AI ...</a></li>
<li><a href="https://cybersecuritynews.com/hackers-use-ai-powered-artex-framework/">Hackers Use AI-Powered ARTEX Framework to Automate ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#technical debt`, `#attack automation`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [Go 项目要求贡献者先自查 LLM 辅助代码](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 项目表示，今后将要求贡献者在请维护者审查代码或缺陷报告之前，先自行审查并充分理解自己的贡献，尤其针对借助大语言模型的改动。这一要求面向提交代码和问题报告的贡献者，核心是由作者对内容负责，而不是让维护者在其提交中补足理解。现有公开材料只给出这项流程期望，未说明具体的执行或处罚机制。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** Go 项目的代码审查依赖维护者在公开流程中处理贡献者提交的变更列表（CL）和问题报告，而维护者时间有限，审查必须在合入前完成。LLM 大幅降低了生成代码和缺陷报告的成本，也让未经作者理解的内容更容易进入待审队列，因此项目需要先明确作者在请求维护者审查前应承担的理解与自审责任。

**「对贡献者的影响」** 使用 LLM 的 Go 贡献者需要在提交前能够解释并核对生成内容；若作者本人无法说明某项改动，该提交就不符合项目设定的审查前提。这会提高作者侧的自查成本，并让“作者是否理解”成为进入维护者审查前的门槛。

**「社区讨论」** 多位评论者认为要求贡献者先理解并自查代码方向合理，但 flowerthoughts 和 theptip 质疑实际可执行性：维护者在善意审查中可能已经耗费时间，且缺少明确的执行或声誉机制来识别低质量 AI 生成代码。softwaredoug 则观察到，基础开源基础设施与大量面向用户的应用团队在 AI 代码上的做法正出现明显分化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Expectations of and policy for LLM - generated contributions to Go .</a></li>

</ul>
</details>

**标签**: `#open source`, `#Go`, `#AI-generated code`, `#maintainer policy`, `#community governance`

---

<a id="item-tech-news-8"></a>
### [iOS 27.3 重现 iCloud 私人中继 IP 泄露漏洞](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

安全研究团队 Mysk 称，iOS 27.3 重新引入了此前已修复的 iCloud 私人中继漏洞：WebTransport 连接会绕过中继直接建立，从而泄露用户 IP 地址。据 AppleInsider 报道，苹果此次改动原本是让 WebTransport 遵循代理配置，在没有兼容代理服务器时连接失败而非绕过代理，但该改动同样绕开了私人中继。Mysk 推测，部分原修复提交未进入处理代理改动的同一分支；苹果尚未回应，也没有 CVE 或安全公告，现有技术细节有限。

telegram · zaihuapd · 12月15日 13:39

**「此前修复与功能背景」** iCloud 私人中继是 Safari 的隐私功能，旨在通过中继转发流量来隐藏用户的真实 IP 地址。据技术媒体报道，WebTransport 绕过中继的问题此前已在 iOS 26.6.1 中修复，而 iOS 27.3 又让同类泄露重新出现。

**「潜在影响」** 依赖 iCloud 私人中继隐藏 IP 的用户，在使用 WebTransport 的网站或服务上可能暴露真实 IP。由于苹果尚未确认，也没有发布 CVE 或安全公告，受影响范围和修复时间目前都不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnet.com/tech/mobile/ios-27-3-icloud-private-relay-leak/">iOS 27.3 Springs a Familiar Leak: iCloud Private Relay Not ...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#iCloud Private Relay`, `#privacy`, `#WebTransport`, `#regression`

---

<a id="item-tech-news-9"></a>
### [Anthropic 内部平台同时运行约 4.3 万个智能体](https://www.anthropic.com/institute/scaling-agents) ⭐️ 7.0/10

Anthropic 在 12 月 15 日发布的报告中称，截至 2026 年 10 月，其最常用的内部智能体平台同时运行约 4.3 万个 Claude 智能体，约为同期约 5300 名员工的 8 倍，其中约四分之三的智能体以至少 10 个为一组协同工作。报告还称，从 3 月到 10 月，这些智能体成功处理复杂开放性工作的比例从 5% 升至 41%，并称其“仅用一个下午就能完成相当于整个 3 月份的工作量”。在一项模拟 AI 研发的测试中，20 个智能体组成的团队用约一半时间达到了 5 个智能体团队对模型训练步骤的加速效果；这些均为 Anthropic 公布的内部数据，当前来源未给出指标定义、方法细节或独立验证。

telegram · zaihuapd · 12月16日 03:55

**「背景」** 智能体（agent）是指由大模型驱动、可调用工具并在多步任务中自主执行操作的程序，Anthropic 的内部平台支持多个这类智能体组队协作完成任务。据 Cybersecurity News 报道，该平台 8 月的并发智能体数量约为 3 万个，到 10 月增至约 4.3 万个，此次报告反映的正是这一规模下的内部使用情况。

**「实际影响」** 对考虑部署多智能体系统的团队，报告显示的“至少 10 个一组”协作比例意味着评估需要覆盖并发调度、任务编排和协同成功率，而不能只测单个智能体；在 Anthropic 公布指标定义和可复现方法前，这些内部数字不应直接用作外部基准或采购依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybersecuritynews.com/anthropic-claude-ai-agents/">Anthropic has 43,000 Claude AI agents, Outnumbering Employees ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#multi-agent systems`, `#Anthropic`, `#AI productivity`, `#research report`

---

<a id="item-tech-news-10"></a>
### [免费 Gemini Mac 账户获后台 Computer Use](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 7.0/10

Google 宣布，Mac 和 Windows 版 Gemini 应用获得四项免费更新，其中 Mac 版 Computer Use 向免费账户开放。Computer Use 可在后台填写网页表单、比较运费报价或编辑照片，同时屏幕和鼠标仍可使用。Gemini 还可连接 Apple Mail、Notes 和 Calendar，并把笔记、CSV 或文件夹转换为文档、演示文稿和网页应用；Windows 版新增 Alt+G 迷你聊天及共享窗口功能。该更新有明确限制：文件夹访问在部分区域受限，Computer Use 的英文版仅限美国、印度、日本和韩国。

telegram · zaihuapd · 12月16日 05:43

**「背景：Computer Use 从付费功能到免费开放」** Gemini 在 Mac 上的 Computer Use 功能于 11 月 19 日首次上线，此前只对 Google 的付费 AI 订阅计划开放。据 The Decoder 等媒体报道，12 月 15 日发布的更新把这项能力扩展至美国、印度、日本和韩国的免费账户，但仍仅支持英文。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://adigitalboom.com/news/gemini-mac-computer-use-free/">Gemini for Mac Makes Computer Use Free: How to Turn It On</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#computer use`, `#Google Gemini`, `#macOS`, `#product update`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MI355X 多节点分离推理扩展 Kimi K3.1 Pro](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** Kimi K3.1 Pro 是 2.8T 参数、1M 上下文的混合 MoE 模型，每次会话同时绑定 DSA 稀疏注意力 KV、KDA 递归状态和 DSpark 滑窗 KV。单节点服务时，prefill 与 decode 被迫共用同一套 8 卡并行布局和 HBM 池：低并发时算力闲置，高并发多轮负载又迅速耗尽 KV 容量。

**「方案」** 作者将二者拆到独立 8 卡节点（xPyD）：prefill 固定 TP8/DCP8+EP8；decode 按交互性分档，低 ITL 用 DCP1、K=7，通过同轨 MoRI-IO 把 DCP8 KV 交给对应 decode rank 并广播为副本，省去每步跨卡上下文集合通信，高吞吐则用 DCP8、K=4 并调整 P:D 配比。存储上，每节点约 1.8 TB（2P3D 约 9 TB）主机 DRAM 组成共享 KV 层，在 c264 承接 62.2% 的查询 prefill token，配合最短未缓存后缀优先准入和 1 秒前缀亲和路由。计算侧，EP8 预填充最初慢 11%；复制共享专家和 latent 投影以移除 TP 集合通信、再改用 Large-M 4-bit MXFP4 后，128K 基准中位耗时降 14.7%，同时通过缓冲去重和工作区限界保住 44.73/72.60 GiB 的 P/D 可用 KV。结果上，2P3D c264 达 63.1M token/$（55.2 tok/s/user），1P2D c64 达 38.0M（104.5），1P1D c8 达 5.74M（335.3），重叠点较单节点高 21.9%–48.4%；作者注明这是每点 3600 秒的全栈运行，吞吐扫描用合成接受曲线，真实权重 GSM8K 为 97.88%–98.33%。

**「启示」** 作者的结论是，多轮 agent 服务的 TCO 瓶颈来自阶段错配、重复计算和 KV 容量，而非单一算力指标；按阶段配置并行、用主机 DRAM 承接历史 KV，并把集合通信优化与 HBM 回收协同设计，才能同时提高吞吐、交互性和 token/$。

**标签**: `#disaggregated inference`, `#vLLM`, `#AMD MI355X`, `#MoE serving`, `#KV cache`

---