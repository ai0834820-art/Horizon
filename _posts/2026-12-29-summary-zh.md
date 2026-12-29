---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 33 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：密集修复并回应密码学不确定性](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库遭入侵，12 月 7 日后下载的集合须校验完整性](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案提请人大初审](#item-tech-news-3) ⭐️ 8.0/10
4. [莫里斯蠕虫原始源代码在 38 年后被追回](#item-tech-news-4) ⭐️ 7.0/10
5. [Starlink 用户终端破解演讲：同日修复说法](#item-tech-news-5) ⭐️ 7.0/10
6. [用脚本自查 Claude Desktop 是否执行了隐藏设备检查](#item-tech-news-6) ⭐️ 7.0/10
7. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-7) ⭐️ 7.0/10
8. [Cacti 严重漏洞：特定 nginx 配置下可免登录建管理员](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 对 MAGI-2 的 Day-0 支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：面向多硬件的高效可靠 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：密集修复并回应密码学不确定性](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。发行说明称，此版本包含数量空前的缺陷修复，其中一些具有安全影响，并称在 10.6 到 10.7 之间约 2.5 个月内提交的变更数量超过整个 2025 年。该项目还将 10.7 描述为对经典密码学日益增长的不确定性的初步回应，尤其涉及有限域密码学和 256 位素数域上的椭圆曲线密码学。当前可用材料未列出全部具体修复，因此管理员应查阅完整发行说明以评估升级影响。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是 SSH 2.0 协议的完整实现，包含 sftp 客户端和服务器支持；OpenSSH 团队此前已表示收到大量安全缺陷报告，其中不少来自 AI 模型或借助 AI 辅助发现 \[tool-1-1\]。10.6 到 10.7 仅相隔约 2.5 个月，而 10.7 将 ssh-keygen 的默认密钥类型改为 P-384，并新增后量子签名类型，作为对经典有限域密码学和椭圆曲线密码学不确定性的初始回应 \[tool-1-2\]\[tool-1-3\]。

**「影响」** 运行 OpenSSH 的管理员应优先查阅 10.7 的发布说明并安排升级，因为上游明确提示部分修复涉及安全影响；在项目开始回应经典有限域与椭圆曲线密码学的不确定性之际，也应复核现有配置和密钥的长期兼容性。

**「社区讨论」** 有评论者欢迎在这一层移除压缩，认为这符合关注点分离原则，并称压缩曾带来不利的密码学影响；另有评论者讨论转向 ECDSA 后的 nonce 重用、虚拟机随机数初始化等运维问题，并提及 Ubuntu 24.04 的 OpenSSH 后量子密码预预览包。也有人询问是否存在仅保留现代密码与认证协议、无向后兼容负担的精简 OpenSSH 能力集，以便缩小暴露面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH: Release Notes</a></li>
<li><a href="https://news.lavx.hu/article/openssh-10-7-ships-unprecedented-bug-fixes-and-post-quantum-defaults">OpenSSH 10.7 ships unprecedented bug fixes and post-quantum ...</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库遭入侵，12 月 7 日后下载的集合须校验完整性](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据报 Ansible 官方 Galaxy 仓库遭入侵，事件被指向 12 月 7 日发生的攻击。受影响的是在此之后直接从 Galaxy 下载集合的组织，以及通过镜像或缓存间接获取这些集合的组织；这些组织应校验已下载集合的完整性。目前公开信息有限，攻击范围、被篡改的具体集合以及是否已修复都未得到确认。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景：Galaxy 与完整性核验」** Ansible Galaxy 是 Ansible 的官方内容分发库，collection 和 role 通常经由客户端、镜像或缓存下载，并直接在自动化任务中运行。锁定版本号只能确定包名和版本，无法证明文件未被替换；因此完整性核验需要与可信副本比对，或对已签名 collection 使用自己信任的密钥验证其清单。

**「影响与应对」** 对在 12 月 7 日后从 Ansible Galaxy（含镜像或缓存）下载过 collections 的团队，直接后果是需立即盘点已安装内容与来源、校验完整性，并评估 Galaxy 凭据及用户 GitHub OAuth 令牌是否暴露；第三方分析称攻击者的目标包括这些凭据。由于 Galaxy 在事件后处于离线状态，相关团队还需准备不依赖它的安装、同步或发布替代路径，以免自动化流水线中断。

**「社区讨论」** 有评论者称其此前的查询方法已经失效，因此把内容重新发布到 Ansible 论坛，说明如何查看系统上已安装的集合、角色及其版本、路径、来源和日期，以便执行校验。另有评论者认为包管理器仓库当前风险最高。还有人表示，受此类事件影响，打算在假期把对外暴露的自建服务统一移入 VPN。

<details><summary>参考链接</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy breach: how to check your collections - Sulat AI &amp; Tech News</li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#devops`, `#open-source`, `#security-incident`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案提请人大初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。这是中国首部人工智能法草案，目前尚处初审阶段，未正式通过。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系。草案还为各行业应用发展预留制度空间，并对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 在此之前，中国在人工智能治理上主要依据国务院部门规章和规范性文件，尚未出台覆盖人工智能的基础性法律，草案被称为“首部”即指向这一立法层级。按全国人大的立法程序，法律案通常需经过多次常委会会议审议后才能交付表决，因此当前的 6 章 81 条仍属初次审议的框架性文本，具体义务和法律责任条款在后续审议中仍可能调整。

**「影响」** 若按草案方向立法，提供或使用人工智能的企业和组织需依据分级分类要求识别安全义务，并应对动态调整的监管规则；由于条文仍可能在后续审议中修改，具体合规范围和责任认定尚待最终文本确认。

**标签**: `#AI regulation`, `#China tech policy`, `#AI governance`, `#risk management`, `#legislation`

---

<a id="item-tech-news-4"></a>
### [莫里斯蠕虫原始源代码在 38 年后被追回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

StratosphereIPS 的一篇调查报道记录了在 1988 年莫里斯蠕虫事件 38 年后追回其原始源代码的过程。报道称，作者通过档案调查寻找可能仍保存代码的人和相关历史材料。不过，现有材料没有说明找到的具体代码版本、保存者身份或真实性验证方式。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫（Morris Worm）是 1988 年的早期互联网蠕虫事件，其原始代码长期未被完整公开。此次找回的源代码与二进制文件来自存档的审判材料，并由研究人员首次一并发布，为理解这一早期恶意代码提供了原始材料。

**「对研究者的影响」** 评论中有人贴出 Internet Archive 上的“Morris worm source code release”页面，供研究这段历史的人查阅。讨论同时指出，档案的来源链条以及作者为何无法透露来源仍不清楚。

**「社区讨论」** 有评论者追问作者是否联系过罗伯特·莫里斯本人，以及是否曾向美国相关机构提交信息公开申请；另有人质疑作者为何不能说明档案来源。还有评论补充，罗伯特·莫里斯后来与保罗·格雷厄姆共同创办了 ViaWeb 和 Y Combinator。

<details><summary>参考链接</summary>
<ul>
<li>The recovery of the Morris Worm&#x27;s original source code, after 38 years — Stratosphere Laboratory</li>
<li>Researcher recovers original 1988 Morris Worm source code after 38 years | MLQ.ai</li>
<li>The recovery of the Morris Worm&#x27;s original source code… | TLDR</li>

</ul>
</details>

**标签**: `#cybersecurity-history`, `#source-code-archaeology`, `#Morris-Worm`, `#malware-analysis`, `#archival-research`

---

<a id="item-tech-news-5"></a>
### [Starlink 用户终端破解演讲：同日修复说法](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

CCC 2026 大会收录了一场题为“A SpaceX Odyssey: Hacking the Starlink User Terminal”的演讲，主题是针对 Starlink 用户终端的硬件与嵌入式安全研究；提交条目本身只有演讲录像链接，未给出具体漏洞细节。评论区称，研究者向 SpaceX 提交报告后，公司当天修复了终端上的 TFTP 守护进程，并在后续加固中采用 PAC、MDWE 和 seccomp，还据称支付 10 万美元并邀请两名学生前往雷德蒙德。上述修复、赏金和加固细节均来自评论者叙述，未经独立证实。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 这项研究由维也纳工业大学（TU Wien）的 Georg Felber 和 Johannes Berndorfer 完成：他们在汉堡的会议上演示了如何从 Starlink 用户终端所连接的本地网络入手攻破该终端。据 TU Wien 与媒体报道，SpaceX 当天修复了漏洞，向两人支付 10 万美元赏金，并邀请他们前往雷德蒙德介绍发现。

**「影响」** 对使用 Starlink 用户终端的个人和组织而言，若评论所述同日修复属实，相关 TFTP 守护进程问题已在报告当天得到处理；实际关注点是及时应用厂商固件更新，并核实终端是否包含该修复及后续加固措施。

**「社区讨论」** 有评论者赞赏 SpaceX 同日修复并支付赏金，认为多数 IoT 和路由器厂商的响应速度远不及此；也有人质疑为何只向 SpaceX 披露而不告知乌克兰方面。评论中的修复时间、赏金和加固措施均为转述，并非独立验证的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $100,000 for a Starlink flaw it fixed ...</a></li>
<li><a href="https://informatics.tuwien.ac.at/news/3301">Starlink hacked: TU Wien Students take control of the ...</a></li>
<li><a href="https://interestingengineering.com/space/musks-starlink-hacked-by-students">Starlink security flaw lets students hijack its dish via ...</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#hardware hacking`, `#vulnerability disclosure`, `#embedded security`, `#conference talk`

---

<a id="item-tech-news-6"></a>
### [用脚本自查 Claude Desktop 是否执行了隐藏设备检查](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 项目 Umber-Finch-check（作者 LayoutXML）提供了一种方法，让用户检查 Claude Desktop 是否在本机运行过据称存在的“隐藏设备检查”。该项目被发布在 Hacker News 上，定位为一个小型检测工具；但按现有材料，这一设备检查本身的性质、收集范围和触发条件都未经证实，也没有给出 Claude Desktop 的版本或平台范围。Anthropic 是否在隐私政策中披露了该行为，同样没有被该条目确认，相关判断目前只来自评论者的推测。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 据 The Next Web 和 ShiftDelete 报道，Claude Desktop 中被称为 umber-finch 的检查以加密文件 umber-finch.bin 为核心，解密密钥仅在检查启动时由 Anthropic 服务器下发，因此仅凭应用本身无法读取其内部程序；Anthropic 后来先关闭、随后移除了该检查。

**「影响」** Anthropic 已停用 Umber Finch 设备检查组件（据 Tom&\#x27;s Hardware 报道，该组件本可生成含 136 个字段的报告，并可能统计按键、检查开放端口和扫描硬件）。但另一份报道指出，设备检查关闭后其他数据收集仍然存在，且 2026 年 12 月 10 日生效的隐私政策仍涵盖设备类型、操作系统、时区和 IP 地址。因此，Claude Desktop 用户可用该脚本核查此检查是否曾在本机运行，但不应将停用等同于所有设备遥测都已停止；有合规需求的组织应结合端点日志和隐私政策进一步审查。

**「社区讨论」** 有评论者认为，隐私政策既然没有提到该项检查，这种做法很可能不合法；也有人反问它与其它应用常见的回传遥测有何区别，还有人对 Anthropic 对用户的“家长式”态度表示反感；这些均为个人观点，并非已确立的事实。另有评论者主张，此类内容不应只提供一个供下载的脚本，而应公开所涉及的步骤和受影响的系统位置，让用户自行审阅或交给大模型生成脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes hidden Claude Desktop device check after criticism</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>
<li>Claude Desktop device check is off, but other data collection remains</li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#claude-desktop`, `#security`, `#open-source-tools`

---

<a id="item-tech-news-7"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据 Hacker News 收录的帖子，Linux man-pages 项目因缺乏资金已不再维护，受影响的直接对象是依赖 man 手册查询系统调用、库函数和命令行工具行为的 Linux 开发者与系统管理员。现有材料未给出停止维护的具体时间、剩余维护范围或接替安排，因此这是一则关于项目维护状态中断的消息，而非已发布替代方案的技术更新。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Man page（手册页）是 Unix 及类 Unix 系统标准的软件文档形式；Linux man-pages 项目维护 Linux 内核与 C 库接口的手册页，man7.org 等站点提供其 HTML 版本。据 Hacker News 讨论中的说法，Michael Kerrisk 从 2004 年维护该项目至 2021 年，之后完成交接，而他的继任者也已退出维护。

**「影响」** 对依赖 man 手册核对接口和行为的开发者而言，失去持续维护意味着文档可能与内核及用户态工具的实际变化脱节，排错和采用新功能时需要更多转向上游源码、项目自带文档或其他资料。若没有新的维护者或资助，使用者还可能需要自行维护关键页面，以降低文档长期过时的风险。

**「社区讨论」** 评论中，SEJeff 回顾该项目由 Michael Kerrisk 从 2004 年维护至 2021 年，随后交接，并对继任者也停止维护表示痛惜。关于 AI 能否填补文档维护缺口，wqtz 认为文档工程岗位已受到 AI 冲击，而 NordSteve 则报告用 Claude 生成文档时得到有用信息、低质量内容、过度解释以及把 bug 写成功能，仍需大量人工指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**标签**: `#linux`, `#open-source-maintenance`, `#documentation`, `#funding`, `#community-discussion`

---

<a id="item-tech-news-8"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具存在一个严重漏洞：当 nginx 未先检查文件是否存在、直接将请求转交 PHP-FPM 时，未经身份验证的攻击者可创建永久管理员账户。公告将 1.2.0 至 1.2.31 列为受影响版本，评分 9.8，目前没有修复版本，且概念验证代码已公开；研究人员已在实验室复现，并给出三种可阻断攻击的配置。该问题以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号，也没有确认的实际利用报告。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞的技术前提是 nginx 在将请求转发给 PHP-FPM 时未先检查目标文件是否存在，使特定路径请求能够进入 PHP 处理流程。漏洞由 GitHub 安全公告 GHSA-qpc4-4j9q-wc9g 跟踪；相关报道指出，公告给出的 CVSS v3.1 评分为 9.8，但在 nginx 条件复杂度较高时评分为 8.1。

**「影响与处置」** 管理员应立即限制 Cacti 的访问范围，并为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，同时审查现有账户与 SNMP 字符串，排查是否存在未授权创建的管理员账户或弱配置。

<details><summary>参考链接</summary>
<ul>
<li>Cacti Authentication Bypass: Exposure and Fix (Video) - Phoenix Security</li>
<li>Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g) | Ostorlab</li>
<li>Critical Login Bypass Exposes Cacti Admin Access on nginx | TMC Insight</li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-9"></a>
### [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 于 12 月 28 日表示，用户现在可以在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用，无需配置 Xcode；该消息由 Telegram 频道转述。按转述内容，用户可在桌面端或移动端描述目标应用，并在对话旁查看实时预览、继续迭代。演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift 并新增可在半空中点按的 Flip 按钮。目前没有官方页面或独立验证，也没有公布支持版本、限制或可用范围。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统上，构建和预览 iOS 应用需要在 Mac 上安装 Xcode 并配置本地开发工具。此次 Codex Cloud 把构建与预览放到云端，并通过 ChatGPT 提供试做 iPhone 或 iPad 应用的能力；不过 9to5Mac 的报道提示，部分场景仍需使用 Mac。

**「影响」** 若该流程按所述提供，无法随时使用 Mac 或 Xcode 的开发者可在 iPhone 上完成描述、修改和预览的循环。不过，在 OpenAI 公布系统要求、构建与导出方式前，不应假定现有 Xcode 项目能直接在手机上构建或发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://www.digitaltrends.com/computing/openai-codex-build-iphone-apps-on-iphone/">ChatGPT now lets you build iPhone apps right on your trusty ...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#iOS development`, `#Codex Cloud`, `#mobile development`, `#developer tools`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 对 MAGI-2 的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，可联合生成视频与立体声，vLLM-Omni 需为其提供 Day-0 分布式推理支持。

**「方案」** 模型中间 36 层采用多头潜在 MoE，16 个路由头各从 256 个专家中选 top-8；团队按路由头切分专家，8 卡 Ulysses 下每 worker 负责两个头及 512 个专家，并以两次 all-to-all 在专家选择前发送激活、规约后返回，使单 token 每头每方向仅传 512 维向量。FlashInfer 按专家分组批处理，NVFP4 将峰值显存从 BF16 的 173.42 GiB 降至 89.41 GiB，耗时 113.36→111.58 秒，但 RGB 误差升至 7.23；作者只测一次，不认为 1.78 秒加速可复现。Sol-Attn 以 64 token 块做稀疏注意力，同时保持音频、文本和参考块稠密，在 93,795 token 上约 3.55×/3.31×（RTX PRO 6000/5090），但属随机输入的算子级结果。Offload 上，B200 的 22 层常驻比 8 层每步少传 43.6%，却只省 16.9ms 而初始拷贝多 608.7ms，作者称三步剖面不足以判断总请求快慢。

**「启示」** 作者表明，大型 MoE 扩散模型的 Day-0 服务是专家分片、精度、稀疏注意力和 offload 的联合权衡，收益需结合输出误差与测量边界谨慎解读。

**标签**: `#mixture-of-experts`, `#diffusion-models`, `#inference-optimization`, `#quantization`, `#distributed-inference`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：面向多硬件的高效可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** RL 训练需要在生成采样与策略更新之间反复切换；当模型和 rollout 集群扩大后，请求调度、权重同步和长序列重算会成为瓶颈，长任务也容易因故障中断。

**「方案」** vime v0.4.0 将全异步 rollout 扩展到多节点：Ray worker 并行调度、打分和过滤请求，全局调度器汇总已完成样本组；PipelineRL 在权重同步时保留 KV cache，使生成可在同步后继续而不必重算前缀。团队报告在 2×16 NPU 上运行 GRPO/Qwen3.5-35B-A3B，每步 rollout 时间缩短 15.15%，端到端吞吐提升 19.22%。权重更新接入 vLLM 原生 Weight Transfer 框架，并新增稀疏 delta：各 Megatron worker 按位比较本地权重快照，只发送变化值和索引；在 Qwen3-30B-A3B 上，平均更新载荷从 56.87 GiB 降至 0.38 GiB（−99.33%），同步时间从 31.63 s 降至 12.58 s（−60.2%），且团队验证其输出与完整 checkpoint 一致。在线投机解码使 DSpark/EAGLE3 草稿模型随策略在线训练并热发布到运行中的 vLLM 引擎；在 30 轮 GRPO 中，DSpark 将平均 rollout 时间从 93.1 s 降至 46.0 s，而整步训练从 178.3 s 降至 147.0 s（1.21×）。发布版还以 Weight Checker、Trace Replay 和 Score Centering 诊断训练-rollout 不一致，加入请求级恢复、引擎故障重启和检查点回滚，并扩展到 Ascend NPU 与 ROCm。

**「启示」** 团队认为，异步调度、稀疏同步与在线投机解码能显著压缩 RL 训练中的 rollout 和同步开销，一致性诊断与恢复机制则让这些优化在更大集群上更可用；不过这些收益仍来自第一方选定基准，尚待独立复现。

**标签**: `#reinforcement learning`, `#vLLM`, `#asynchronous rollout`, `#speculative decoding`, `#weight synchronization`

---