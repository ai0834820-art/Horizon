---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 37 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [iOS 相机权限绕过漏洞 CVE-2026-86990 已修复](#item-tech-news-1) ⭐️ 8.0/10
2. [美国四州总检察长起诉多家 AI 公司，寻求强制独立安全监管](#item-tech-news-2) ⭐️ 8.0/10
3. [Oracle 修复潜伏 24 年的 XML DB 漏洞 Oracle24Shell，CVSS 9.8](#item-tech-news-3) ⭐️ 8.0/10
4. [中国团队在高压富氢化合物中观测到 270K 以上超导](#item-tech-news-4) ⭐️ 8.0/10
5. [加拿大据报通过 Bill C-22，Windscribe 将撤出](#item-tech-news-5) ⭐️ 7.0/10
6. [Redis 确认 26 个客户数据库备份遭窃](#item-tech-news-6) ⭐️ 7.0/10
7. [Google 推出受限访问的网络防御模型 Gemini Titanium](#item-tech-news-7) ⭐️ 7.0/10
8. [AI 偏向求解既定问题，忽视问题发现研究](#item-tech-news-8) ⭐️ 7.0/10
9. [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1](#item-tech-news-9) ⭐️ 7.0/10
10. [Opensky：OpenAI Skydive 的开源替代助手](#item-tech-news-10) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS 相机权限绕过漏洞 CVE-2026-86990 已修复](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

iOS 存在一个已披露的相机权限绕过漏洞 CVE-2026-86990：据文章所述，即使用户在权限提示中点击“不允许”，应用仍能访问摄像头。一名评论者引述文章内容称，Apple 已于 2026 年 10 月 26 日在 iOS 和 iPadOS 27.2、26.7.2、18.7.11，macOS 27.2 和 26.7.2，以及 visionOS 27.2 中修复该漏洞。当前提供的材料未包含漏洞利用细节或严重性评级。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** iOS 等系统通常要求应用在首次调用相机前弹出权限请求，用户点击“Don&\#x27;t Allow”后该系统即应阻止其采集画面。CVE-2026-86990 的公开描述将问题定位在负责媒体处理的 CoreMedia 组件，称 Apple 通过改进访问限制予以修复，并指出该缺陷影响 iOS、iPadOS、macOS 与 visionOS，而恶意应用可借此在未获用户许可的情况下访问摄像头。

**「影响与应对」** 运行未修复版本的 iOS、iPadOS、macOS 或 visionOS 设备上，恶意应用可能在未获得用户授权的情况下调用摄像头，因此实际防护取决于尽快升级到包含修复的版本。第三方漏洞库将该问题评为 CVSS 5.1 的中危等级，并称目前没有公开的利用代码，EPSS 估计未来 30 天被利用的概率约为 0.21%，表明尚无已知的在野利用报道。

**「社区讨论」** 评论区中，一名自称曾在 Apple FaceTime 团队工作的用户称，绿色摄像头指示点由拥有相机权限的进程控制，并非独立保证；另一名用户则惊讶于该指示点并非硬件驱动，并称据其了解只有 iPhone 18 和 Duo 通过 Secure Enclave 强制执行。还有评论者报告，即便拒绝权限，应用仍能打开 Amazon 链接，或在未授予定位权限时收到本地化服务通知，认为可能存在更广泛的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vulmon.com/vulnerabilitydetails?qid=CVE-2026-86990">CVE - 2026 - 86990 - Malicious App May Access Camera Without</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://everycve.com/CVE-2026-86990">CVE - 2026 - 86990 : An access issue was addressed with improved...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#privacy`, `#permission bypass`, `#CVE`, `#mobile OS`

---

<a id="item-tech-news-2"></a>
### [美国四州总检察长起诉多家 AI 公司，寻求强制独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉多家 AI 公司，指其在竞相开发更先进模型的同时未妥善处理既有安全问题。被告包括 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面和智谱。四州要求法院强制实施独立安全监管、认定公司须为模型造成的损害担责并保护举报人，同时申请初步禁令，要求在美国公司证明其系统足够安全前，禁止其训练或发布前沿模型。目前这些要求仍属诉讼请求，尚无法院裁决。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 这起诉讼由罗德岛、新墨西哥、肯塔基和新罕布什尔四州总检察长于周三提起，四人中包括两名共和党人和两名民主党人（Axios）。诉状同时点名 Anthropic、OpenAI、Meta、SpaceX、谷歌母公司 Alphabet 等美国公司，以及阿里巴巴、DeepSeek、月之暗面和智谱等中国公司（CNBC）。

**「潜在影响」** 若法院批准初步禁令，受影响的美国 AI 开发商在前沿模型训练或发布前将面临暂停，直至按法院要求证明系统安全；同时，诉讼还寻求确立公司对模型损害的担责机制并保护举报人。由于禁令尚未获批，这些约束目前尚未生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI , Anthropic , other top companies to halt frontier AI</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic , OpenAI , Meta , SpaceX sued over safety concerns</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#industry news`

---

<a id="item-tech-news-3"></a>
### [Oracle 修复潜伏 24 年的 XML DB 漏洞 Oracle24Shell，CVSS 9.8](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了 XML DB 组件的严重漏洞 CVE-2026-127507（代号 Oracle24Shell），该漏洞潜伏约 24 年，CVSS 评分 9.8，攻击者无需账号即可在服务器上执行系统命令。缺陷源于解析 HTTP 认证头时的整数下溢引发的越界写，除常规 Web 接口外还可经默认 1521 端口的数据库监听器触发，且不会留下常规登录失败审计记录。受影响版本为 19.3 至 19.32、21.3 至 21.24 及 23.4.0 至 23.26.3（含 Free 版）：19c 与 23ai 需分别升至 19.33 和 23.26.4 及以上，21c 需安装 12 月补丁。目前暂未发现明确在野利用，但已有技术分析与第三方利用代码流出，安全团队建议尽快更新并收紧 1521 端口访问范围；已停止支持的旧版本（如 9.2、10.2）同样存在同源底层缺陷却不再提供常规补丁，需升级至受支持版本或严格限制网络访问。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB（XDB）是数据库内置的 XML 存储与访问组件。除常规 SQL 访问外，它还通过内嵌 HTTP 服务器对外提供 Web 接口，因此认证请求头的解析逻辑会在确认用户身份之前就执行，这正是该漏洞属于“预认证”类缺陷的前提。Tenable 的漏洞库明确将 CVE-2026-127507 归为 Oracle Database Server 的 XML Database 组件缺陷，并指出成功利用可导致 XML DB 被接管（CVSS 3.1 基础分 9.8）。GitHub 上已有标注为针对 Oracle Database Free 23.26.3（Linux x86-64）的预认证 RCE 概念验证代码，Sploitus 也索引到 5 个已知利用。

**「影响与处置建议」** 对仍运行 19c、21c 或 23ai 的企业，未打补丁的实例一旦 1521 监听器可从外网访问，攻击者便可能在无需凭据的情况下执行系统命令，而常规登录失败审计不会留下痕迹，因此仅靠日志监控难以发现尝试。安全团队给出的处置门槛是 19c 升至 19.33、23ai 升至 23.26.4 以上、21c 安装 12 月补丁；由于第三方利用代码已流出，管理员在完成升级前应先收紧 1521 端口的网络访问范围。已停止支持的老版本（如 9.2、10.2）不再获得常规补丁，只能通过升级到受支持版本或严格限制网络暴露来处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tenable.com/cve/CVE-2026-127507">CVE - 2026 - 127507 | Tenable</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>
<li><a href="https://sploitus.com/cve/CVE-2026-127507">5 known exploits for CVE - 2026 - 127507</a></li>
<li><a href="https://adminkit.net/guides/is-port-1521-oracle-exposed/">Is Port 1521 (Oracle) Exposed? | AdminKit</a></li>
<li><a href="https://exposeguard.com/ports/1521-oracle">Port 1521 (Oracle): Is It Safe to Expose? | ExposeGuard</a></li>
<li><a href="https://tools.netconfig.io/ports/1521">Port 1521 (Oracle listener): what it is and is it safe?</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Oracle Database`, `#remote code execution`, `#CVE`, `#patch management`

---

<a id="item-tech-news-4"></a>
### [中国团队在高压富氢化合物中观测到 270K 以上超导](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队在高压氢基超导体系中分别独立观测到 270K 及以上的超导转变，两篇论文同期发表于《自然》。刘广韬团队依据马琰铭院士的设计思路和刘寒雨教授的理论预测，制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上超导转变；黄晓丽团队则证实立方结构 La-Sc-H 体系在高压下实现 270K 及以上超导，并通过氢氘同位素替换使转变温度降低约 72K，验证了氢原子振动的关键作用。上述结果均为高压条件下观测到的超导转变，并非常压超导材料。

telegram · zaihuapd · 12月17日 00:46

**「研究背景」** 此前，吉林大学物理团队已在《美国国家科学院院刊》上计算预测笼型氢化物 LaSc₂H₂₄，并随后在 195–266 GPa 的高压实验中制备并研究该材料（吉林大学物理学院 7 月 14 日消息）。La–Sc–H 体系由此成为高压富氢超导体的候选材料，本次两项独立研究正是在这一体系上报告 270 K 及以上的超导转变。

**「影响」** 对超导材料研究者而言，同位素替换实验为氢振动与高温超导的关联提供了直接证据，并指向通过调控氢笼结构探索更高转变温度材料的路径；但相关观测依赖高压条件，距离常压或器件级应用仍有明显限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phy.jlu.edu.cn/info/1017/7118.htm">JACS | 刘寒雨、钟鑫、刘广韬在高压强下La-Sc-H三元氢基超导体研究取...</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials science`, `#high-pressure physics`, `#hydrogen-rich compounds`, `#Nature`

---

<a id="item-tech-news-5"></a>
### [加拿大据报通过 Bill C-22，Windscribe 将撤出](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

据黑客新闻帖文及加拿大公民自由协会（CCLA）的介绍，加拿大据报已通过 Bill C-22；该法案允许政府在无司法授权、且可秘密执行的情况下，命令数字服务商在产品中内置监控能力，并可能要求其记录用户位置、交互对象和应用使用情况，最长保存六个月。加拿大 VPN 服务商 Windscribe 宣布不会遵守这些要求，并将撤出加拿大；帖文还称该法案遭到所有反对党反对。上述“已通过”状态和条款内容来自 CCLA、Windscribe 与帖文的说法，尚非独立确认。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** C-22 又名《合法访问法》。据 BetaKit 报道，该法案的适用范围涵盖在加拿大拥有订户的数字服务提供商，无论其总部位于哪个国家。众议院通过法案、将其提交参议院审议期间，Windscribe 与 Signal 曾表示，如果必须按照法案原文合规，就会把业务撤出加拿大；Tailscale 与 Windscribe 还联署公开信，要求联邦政府进一步修订该法案。据 ID Times 报道，CCLA 当时也在推动请愿，敦促参议员否决该法案。

**「实际影响」** 对加拿大用户而言，最直接的后果是服务可用性和信任受损：Windscribe 已宣布不遵守并撤出加拿大，表明服务商可能选择退出而非按要求内置监听能力，用户可能失去特定服务或被迫迁移。对仍在当地运营的服务商，评论者以 Salt Typhoon 曾利用美国 CALEA 监听系统为例，认为这类法定访问接口会扩大攻击面；这是社区提出的风险论证，并非对 C-22 已导致入侵的证实。

**「社区讨论」** Windscribe 联合创始人 Yegor 在评论中称，C-22 于今年 3 月提交，在几乎无人关注的媒体报道和公众讨论中走完众议院与参议院程序，并呼吁公众尽早关注立法；其他评论者则援引美国 CALEA 监听系统被 Salt Typhoon 利用的案例，认为强制访问要求会形成攻击面，并预计法案最严厉的部分将面临《权利与自由宪章》第 8 条挑战。也有用户担心，若 Signal 撤出加拿大将缺乏替代品，并称曾联系议员但未获回复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://id-times.com/news/canadians-are-running-out-of-time-to-oppose-bill-c-22/">Canadians Are Running Out Of Time To Oppose Bill C - 22 - ID Times</a></li>
<li><a href="https://betakit.com/tailscale-windscribe-co-sign-open-letter-asking-feds-to-further-amend-bill-c-22/">Tailscale, Windscribe co-sign open letter asking feds to... | BetaKit</a></li>
<li><a href="https://raisedtowalk.org/episode/ministry-wiretap-calea-dark-mark/">The Ministry Wiretap : CALEA Explained: The... | Raised to Walk</a></li>
<li><a href="https://shattered.io/fbi-dcnet-salt-typhoon-wiretap-breach-2026/">Salt Typhoon Stole 18 Months of FBI Wiretap Data [2026]</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#technology policy`, `#cybersecurity`, `#Canada`

---

<a id="item-tech-news-6"></a>
### [Redis 确认 26 个客户数据库备份遭窃](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 确认其开发系统发生安全事件，26 个客户数据库的备份被取走，总计 8.4 MB。Redis 在公告中披露了这一已确认的数据外泄范围；现有材料没有说明攻击者如何进入系统、具体哪些客户受影响，以及通知或补救安排。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「背景」** 据 The Hacker News 报道，此次事件涉及 Redis 开发系统，两名 Redis 工程师的 GitHub 账号被劫持；攻击者随后利用泄露的访问密钥读取了 26 个通过第三方服务购买的入门级 Redis 数据库的备份。Redis 表示已直接联系所有受影响数据库的所有者，泄露范围不涉及其他服务层级，并正在轮换 APT 签名密钥。

**「实际影响」** 对使用 Redis 托管服务的团队来说，需要核实自身是否属于受影响的 26 个客户，并审查备份的访问权限与保存范围；公告目前没有提供可直接比对的客户名单。

**「社区讨论」** 有评论者肯定 Redis 的披露清晰度，并点名希望 HashiCorp（现属 IBM）在安全事件中也能达到同样透明度。另一位评论者提出，访问令牌除读写权限和有效期外，还应限制可读取的数据量，避免为获取小部分数据而下载全部历史备份；也有人追问为何不自行托管 Redis。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack ...</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>

</ul>
</details>

**标签**: `#security incident`, `#Redis`, `#data breach`, `#cloud security`, `#access control`

---

<a id="item-tech-news-7"></a>
### [Google 推出受限访问的网络防御模型 Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google 宣布推出面向网络防御场景的前沿模型 Gemini Titanium，但该模型采用受限访问（gated access）。现有材料未提供基准测试、架构细节或独立评测，因此其实际能力仍无法验证。Hacker News 的讨论主要围绕哪些能力受到限制，以及申请审批式访问是否令中小团队难以受益。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景：首款专用模型与受限分发」** 据 TechCrunch 报道，Gemini Titanium 是 Google 首个专门面向网络安全的前沿级模型，Google 称其曾用于帮助研究人员在关键系统中发现零日漏洞。CNBC 则报道，Google 仅向少数合作伙伴开放该模型的访问权限，并计划通过其收购的网络安全公司向客户提供相关能力。

**「影响」** 由于 Gemini Titanium 采用申请与审核的受控访问方式，未被认定为「可信客户」的中小团队和独立开发者无法直接使用，日常安全审计仍只能依赖通用模型或等待开放。Google 随发布附带的评测材料显示，该模型的能力覆盖漏洞发现与补丁编写，也包含浏览器利用、二进制逆向、Web 渗透测试和自主后渗透等攻击性方向，这解释了访问限制的由来，也意味着有需求的团队需要提前准备资质申请。Google 还声称该模型帮助五名安全研究人员在 48 小时内发现了 100 多个此前未知的高危漏洞，但这属于厂商说法，尚无独立验证。

**「社区讨论」** 有评论者质疑将逆向工程视为比渗透测试更危险，认为快速解析恶意脚本或可执行文件对防御方至关重要；也有人指出这类模型均需申请和审核，似乎主要面向大型机构，小型初创团队难以判断是否值得投入。另有评论者担忧网络安全相关用途普遍触发封锁，使非企业开发者难以跟上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model - CNBC</a></li>
<li><a href="https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/">Google launches Titanium, its first dedicated frontier cyber ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_model_evaluation.pdf">Gemini Titanium Model Evaluation - storage.googleapis.com</a></li>
<li><a href="https://venturebeat.com/security/google-unveils-gemini-titanium-a-cybersecurity-ai-model-that-found-more-than-100-critical-vulnerabilities-in-48-hours">Google unveils Gemini Titanium, a cybersecurity AI model that ...</a></li>

</ul>
</details>

**标签**: `#AI models`, `#cybersecurity`, `#Google Gemini`, `#AI safety gating`, `#frontier AI`

---

<a id="item-tech-news-8"></a>
### [AI 偏向求解既定问题，忽视问题发现研究](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai 的一篇评论文章认为，当前 AI 模型及其使用方式偏向于处理边界清晰、约束明确的问题并直接给出解法，这可能削弱数十年有效问题解决研究强调的“问题发现”实践，即通过反复探索、调整和重构来识别真正值得解决的问题。文章属于观点论证而非新的技术结果或产品发布，其核心担忧是问题定义环节被低估。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景」** 这篇 fast.ai 文章讨论的核心区分是“解决问题”与“找出问题”：文章指出，多数问题最难的部分往往不是求解本身，而是求解之前确定该解决哪个问题，并引用生物学、艺术与工业设计领域数十年的问题解决研究作为依据（tool-1-1）。与之对照，当前 AI 模型被设计为接收边界清晰、约束明确的问题并输出解答，而不是在模糊情境中反复试探、调整和重新定义问题。不过，相关讨论中也有人指出，该文汇总的是关于人类如何解决问题的研究，并未系统检验 AI 在问题发现上的表现，因此其结论更多基于作者的判断而非实证比较（tool-1-2）。

**「社区讨论」** 有评论者认为标题与正文方向相反：文章实际是在说 AI 忽视了相关研究，而非这些研究被 AI 推翻，并提出如何更好利用尚未充分转化的研究。另有评论者表示，如果人类仍负责识别正确问题，AI 可凭广泛背景知识协助提出和检验假设；讨论还区分了自动化与协作两种使用方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50921804">AI undermines decades of research on effective problem solving</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLMs`, `#problem solving`, `#software engineering`, `#education`

---

<a id="item-tech-news-9"></a>
### [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出面向生产语音代理的 Gemini Live 1，以及面向实时语音和屏幕共享交互体验的 Gemini Live Duplex 1。根据公告，Gemini Live 1 可在 Google AI Studio 和 Gemini API 中以 gemini-live-1 使用，Gemini Live Duplex 1 则可通过 Live Interactions API 以 gemini-live-duplex-1 接入，并支持 WebRTC、WebSocket、异步工具调用和 Google Search grounding。当前可见材料以发布信息和早期用户试用为主，尚无独立技术评测。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** Gemini Live API 此前已提供低延迟的双向语音和视频交互能力。此次发布在此基础上将模型分为面向生产环境语音代理的 Gemini Live 1，以及运行在 Live Interactions API 上、支持全双工音视频交互的 Gemini Live Duplex 1。

**「影响」** 语音代理开发者现在可以在 Google AI Studio 和 Gemini API 中使用 gemini-live-1 升级生产语音代理，或通过 Live Interactions API 接入支持实时语音与屏幕共享的交互体验。由于早期试用已报告音频与转写不同步以及扬声器回声隔离问题，开发者在正式部署前应重点验证实时音频同步和回声处理。

**「社区讨论」** 有开发者在 AI Studio 试用 gemini-live-duplex-1 时报告，几分钟后音频开始落后于屏幕上的转写，并怀疑这是界面问题；另一名用户用 USB 麦克风和电脑扬声器测试 gemini-live-1 时，模型无法隔离自己的声音而出现“自问自答”。也有用户表示简单试用体验良好，因此这些反馈只反映早期试用中的具体问题，尚不能代表普遍表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/live-api">Gemini Live API reference | Gemini Enterprise Agent Platform ...</a></li>

</ul>
</details>

**标签**: `#Gemini Live`, `#voice agents`, `#real-time API`, `#multimodal AI`, `#Google AI`

---

<a id="item-tech-news-10"></a>
### [Opensky：OpenAI Skydive 的开源替代助手](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

Opensky 是一个定位为 OpenAI Skydive 开源替代品的 AI 助手项目，目前仍处于早期阶段。项目在约两天内累积了 356 次提交，评论者观察到这些提交并非都是琐碎改动，且来自多名贡献者。围绕能力边界，有评论者要求提供本地推理，也有人认为该项目至少允许接入本地模型；演示则被指出经过加速，文档称耗时 73 秒而视频只有 33 秒，并配有后期 AI 配音。另有评论者质疑其顺序式处理流程能否与直接处理音视频流的模型竞争，因为所宣称的毫秒级延迟仅针对转写。

hackernews · alfanick · 12月16日 15:19 · [社区讨论](https://news.ycombinator.com/item?id=50920909)

**「背景」** OpenAI 于 12 月 14 日推出 Skydive，作为 ChatGPT macOS 桌面应用中的新界面，让用户通过语音指示 ChatGPT 并实时观看其操作。OpenSky 正是作为这一闭源桌面助手的开源替代方案出现。

**「采用前需确认本地推理」** 对于希望用语音控制桌面、又不愿把设备数据全部交给云模型服务的用户，OpenSKY 提供了一个可审查的开源选择；其仓库说明支持通过 Ollama 和 Whisper 离线运行，但项目仍处于早期阶段，评论者也把本地推理视为必要条件，因此隐私敏感用户在实际采用前需确认离线链路是否已可用。

**「社区讨论」** 评论者一方面惊叹项目在约两天内获得 356 次提交且来自多名贡献者，另一方面对演示可信度和技术路线提出质疑：有人指出演示被加速、AI 配音为后期添加，并质疑顺序式流程难以与直接处理音视频流的模型竞争。支持者则强调避免把设备数据交给大型模型提供商、允许使用本地模型的价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pymnts.com/news/artificial-intelligence/2026/openais-skydive-lets-users-talk-ai-through-desktop-tasks/">PYMNTS | OpenAI ’s Skydive Lets Users Talk AI Through Desktop...</a></li>
<li><a href="https://github.com/saadkamal/opensky">GitHub - saadkamal/opensky: The best open-source alternative ...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#AI assistants`, `#speech-recognition`, `#local inference`, `#multimodal AI`

---