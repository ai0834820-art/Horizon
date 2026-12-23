---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 39 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [SGLang v1.0.1 发布，升级至 PyTorch 2.15 与 CUDA 13.4](#item-tech-news-1) ⭐️ 9.0/10
2. [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [Mistral 推出 Discovery 科研计划与紧凑型模型](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora Silicon 发布面向 M1–M6 Mac 的 Linux 测试版](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 的 crypto-notes 收录密码学笔记与 Claude 辅助下界探索](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 发布，为 3.0 铺路](#item-tech-news-7) ⭐️ 7.0/10
8. [堪萨斯州失业系统遭袭进入紧急状态](#item-tech-news-8) ⭐️ 7.0/10
9. [SemiAnalysis：内蒙古数据中心承诺 34GW，已交付约 4GW](#item-tech-news-9) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 发布，升级至 PyTorch 2.15 与 CUDA 13.4](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 9.0/10

SGLang 发布 v1.0.1，要求 PyTorch 2.15 与 CUDA 13.4，版本涵盖 2,256 个 PR、485 名贡献者，并新增 Qwen4-35B-A3B、Mistral-Large-4 等 LLM/VLM 以及扩散、VLA 模型支持。该版本加入无需重训的 \`--training-free-loop\`，允许模型中间层在推理时重复执行；发布说明称 gpt-oss-20b 在低推理强度下 AIME 2025 得分提高 7.6 分，但推理 token 增加约 40%。升级需使用 \`--prerelease=allow\` 和 PyTorch cu134 额外索引，Docker 仓库也按平台拆分，nightly 与正式版分离。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 通过 Python 包和 Docker 镜像为不同加速硬件提供模型推理服务，用户通常需按 CUDA、ROCm、XPU 或 CPU 平台选择对应构建。1.0.1 之前，Docker Hub 上的 nightly 构建与正式版本混在一起；本版已将正式版和各平台的 nightly 镜像拆分到不同仓库。

**「影响」** 使用 Docker 部署的用户需要改用拆分后的平台仓库，例如 AMD 镜像改为 \`lmsysorg/sglang-rocm\`，nightly 镜像分别位于 \`lmsysorg/sglang-nightly\` 和 \`lmsysorg/sglang-rocm-nightly\`；源码安装则必须按发布说明补充 CUDA 13.4 的 PyTorch 索引并使用 prerelease 选项。

**标签**: `#SGLang`, `#LLM inference`, `#Open source`, `#Model support`, `#Release notes`

---

<a id="item-tech-news-2"></a>
### [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布了 4.25.4、4.24.11 和 4.23.15 版，修复编号为 CVE-2026-125632、CVSS 评分为 9.8 的漏洞，该漏洞影响 3.4.0 以来的所有版本。攻击者无需认证，每次请求最多可读取 8 KiB 服务器内存，从而可能窃取密码哈希，甚至接管域控制器。需要注意，已经泄露的密码在升级后依然有效，管理员在打补丁之外还需更换相关凭据。

telegram · zaihuapd · 12月22日 06:31

**「漏洞所涉及的接口与历史结构」** 该漏洞位于 Samba 的 svcctl RPC 服务控制接口；公告指出，匿名客户端可通过 QueryServiceStatusEx 调用触发越界读取，而读取越过缓冲区末尾时还可能使 rpcd\_classic 崩溃，并中断其服务的所有客户端连接。在 4.16.0 之前的版本中，svcctl 服务默认运行在处理攻击者自身连接的 smbd 进程内。

**「影响」** 升级并不能撤销已经泄露的凭据，因此疑似被攻击的管理员在更新到修复版本后仍需重置相关密码。设置“restrict anonymous = 2”只是缓解措施，只能阻止匿名发起的攻击，不能替代安装修复版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://1275.ru/vulnerability/samba-zakryla-15-uyazvimostey-dve-kriticheskie-zahvat-domena-i-kod-na-servere_62563">Samba закрыла 15 уязвимостей, две критические - захват домена...</a></li>

</ul>
</details>

**标签**: `#samba`, `#security vulnerability`, `#CVE`, `#memory disclosure`, `#open source`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 发布 25.12.7，修复 uhttpd 中 CVSS 评分为 9.8 的高危漏洞：能够访问路由器网页界面的人无需登录，即可以 root 身份执行命令。项目称相关代码可追溯到 2013 年，所有带有 uhttpd-mod-ubus 的版本都受影响，目前仅在一个构建上演示了 root 执行。默认防火墙禁止从互联网访问该服务，攻击者需位于能访问网页界面的网络；已停止支持的 24.10 没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是承载 OpenWrt 路由器网页管理界面的 Web 服务组件，公告指出带 uhttpd-mod-ubus 的版本均受此次漏洞影响。25.12.7 是 OpenWrt 25.12 稳定系列的第七个服务版本，修复随该版本发布。

**「影响与应对」** 由于默认防火墙不允许从互联网访问该服务，受影响用户的主要风险在于允许不可信设备访问 LuCI/uhttpd 的管理网络；在升级到 25.12.7 之前，可通过防火墙规则将网页界面限制到可信主机或管理地址以缩小暴露面。已停止支持的 24.10 分支没有专门修复，仍启用 uhttpd-mod-ubus 的设备需要迁移或额外限制访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000092.html">OpenWrt 25 . 12 . 7 - Service Release</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>
<li>OpenWrt uhttpd Unauthenticated RCE Fixed in 25.12.7</li>
<li>OpenWrt 25.12.7 patches CVSS 9.8 unauthenticated uhttpd remote code execution flaw | ForeThreat</li>

</ul>
</details>

**标签**: `#OpenWrt`, `#uhttpd`, `#安全漏洞`, `#远程命令执行`, `#路由器固件`

---

<a id="item-tech-news-4"></a>
### [Mistral 推出 Discovery 科研计划与紧凑型模型](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral AI 宣布推出面向科研的 Mistral Discovery 计划，并公布一款紧凑型模型。Mistral 表示，将与 CNRS、INRIA、多所大学、CERN、ASML 和三星合作，为科学与工业领域构建研究工具，同时把合作伙伴最难的问题反馈到自身研究中。现有材料未给出该模型的参数规模、基准测试或独立评测结果，因此其实际性能仍无法从这些材料判断。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** 面向科学的 AI 计划通常让前沿模型进入科研流程，再把研究者最难的问题反馈回模型研发，形成闭环；评论者引述的 Mistral 公告正是这一思路，合作方包括 CNRS、INRIA、多所大学、CERN、ASML 和三星。Mistral 此前主要以开放权重模型系列为人所知，在社区讨论中常被视为美国与中国两大阵营之外的欧洲选项，这也是其科学计划受到额外关注的部分原因。

**「科研用户影响」** 对研究机构而言，Mistral Discovery 与 CNRS、Inria、CERN、ASML 和三星等合作，意味着这些机构可将科学和工业中的高难度问题直接反馈进 Mistral 的研发流程。在 OpenAI 限制 Voyager 和 GPT-Ada 访问范围的背景下，依赖开放访问的科研用户需要核实 Mistral Discovery 的权重开放范围、许可条款和基准数据，而目前材料未提供这些细节。

**「社区讨论」** 评论者将 Mistral Discovery 与 OpenAI 的 Voyager 计划相比较，认为两者目标相似，差别更多在公众信任，实际成效仍待观察。多位用户表示正在测试该紧凑模型，并把它视为 Qwen 以及美国、中国 AI 阵营之外的开放权重选项；这些属于个人使用体验，而非独立基准结论。

<details><summary>参考链接</summary>
<ul>
<li>Mistral launches Discovery open-science AI team to rival closed labs</li>
<li>Mistral Discovery launches with open AI science ambitions | Magica</li>

</ul>
</details>

**标签**: `#Mistral AI`, `#AI for Science`, `#Open-weight Models`, `#Research Partnerships`, `#Model Release`

---

<a id="item-tech-news-5"></a>
### [Aurora Silicon 发布面向 M1–M6 Mac 的 Linux 测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 发布了面向 Apple Silicon M1 至 M6 的 Linux Beta 版，该项目以 Omarchy 为基础。公开信息主要是发布公告和社区反馈，尚未给出内核版本、安装方式或逐机型兼容性细节。部分用户报告称已有日常可用体验，但这些说法尚未经过独立验证。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** 在 Apple Silicon Mac 上原生运行 Linux 需要针对苹果自有硬件做逆向工程，并补齐内核与驱动；Asahi Linux 是该方向的先行项目，使这类设备今天能够运行 Linux。Aurora Silicon 则提供面向多个 Linux 发行版的安装器，并适配内核和驱动以支持 Mac 的显示屏、扬声器和 Wi‑Fi。

**「影响」** 对于希望在新款 Mac 上使用 Linux 的用户，该测试版提供了一个可试用的选项，但社区反馈将 M3 机型的游戏表现列为明显短板，并显示以 Omarchy 为基础会让部分用户直接排除该项目；有意尝试者应按具体芯片型号核实兼容性。

**「社区讨论」** 有用户报告在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行 alpha 版本约两个月，整体流畅、电池表现好、深度睡眠可用，并认为已达到日常可用水平，但指出 M3 机型的游戏表现仍有待优化；也有人明确表示不愿使用 Omarchy 作为基础，打算等待支持 M5 的替代分支。另有评论者认为 Omarchy 提升了 ARM 硬件支持的标准，并批评 Asahi Linux 禁止 LLM 代码的政策会让其落后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://itsfoss.com/news/asahi-linux-drops-mit-for-gpl/">Asahi Linux Drops MIT and Goes Full GPL After AI Tools Were ...</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#ARM`, `#hardware support`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Anthropic 的 crypto-notes 收录密码学笔记与 Claude 辅助下界探索](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 的 GitHub 仓库 crypto-notes 汇集了 221 篇密码学笔记，其中包括借助 Claude 探索可验证下界的内容。仓库中引用的一项定理声称，存在一种使用需要 n 个门、破解需要超过 n\(log n\)^c 个门的公钥加密方案。相关讨论明确指出，这个例子对实际密码学而言仍然过弱，因此该仓库更适合作为问题整理和探索记录，而不是可作为突破或实用方案来看待。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「研究背景」** 公钥密码的安全性通常依赖尚未获得证明的计算困难假设，而可验证的下界正是用来界定破解所需计算量的理论工具。Horizon 此前的日报曾报道 Anthropic 将这批密码学与复杂性研究笔记发布到 GitHub，其中包含针对若干公开问题的证明声明；本次讨论的仓库同样聚焦于相关笔记及 Claude 辅助探索可验证下界的工作。

**「影响」** 寻找可直接部署的密码学构造的读者不能把这一定理当作实用方案；目前可从中获得的主要是问题梳理和 AI 辅助探索的过程记录。

**「社区讨论」** 评论中，samuelknight 引用仓库内容强调该下界示例对密码学仍然太弱。madars 表示仓库自带的索引较简陋，因此用 Gemini 另建了可全文搜索的索引；alexcarterhq 则称用 6.3 Astra 对 221 篇笔记中的 187 篇做了摘要。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic Quietly Dumps 222 Cryptography Research Notes On GitHub, Including Claimed Proofs Of Decades-Old Open Problems</li>

</ul>
</details>

**标签**: `#cryptography`, `#AI-assisted research`, `#complexity theory`, `#open-source repository`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 发布，为 3.0 铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布，包含 707 个非合并提交，改进了向大型仓库推送的速度以及通过 alternates 共享对象时的仓库性能，并为 git history 新增 squash 子命令。版本号从 2.56.1 直接跳到 2.98，意在提示 Git 3.0 临近。按现有计划，2.99 之后将发布 3.0，新仓库将默认使用 SHA-256 和 reftable，从源码构建将需要 Rust，但具体时间尚未确定。

telegram · zaihuapd · 12月22日 05:53

**「背景」** Git 3.0 的变更方向在此前版本周期中已经公开：2026 年 9 月 11 日发布的 Git 2.56-rc0 已被视为通向 3.0 的版本，后者计划让新仓库默认使用 SHA-256 对象格式和 reftable 引用存储，并将 Rust 设为从源码构建的必需依赖。不过截至 2026 年 9 月下旬，Git 3.0 仍没有确定发布日期，SHA-256 也尚未成为默认值。

**「影响」** 由于 3.0 计划要求从源码构建时使用 Rust，并改变新仓库的默认哈希与引用存储格式，自行构建 Git 或维护仓库基础设施的团队需要提前评估工具链和兼容性；这些变更尚属未来计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/techaiwire/git-30-will-default-to-sha-256-and-require-rust-3h8n">Git 3.0 will default to SHA-256 and require Rust</a></li>
<li><a href="https://www.deployhq.com/blog/git-3-0-on-the-horizon-what-git-users-need-to-know-about-the-next-major-release">Git 3.0: Release Date, Features, and What Developers Need to Know</a></li>

</ul>
</details>

**标签**: `#Git`, `#open source`, `#release`, `#performance`, `#Git 3.0`

---

<a id="item-tech-news-8"></a>
### [堪萨斯州失业系统遭袭进入紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布，因失业保险系统遭到网络攻击，该州进入灾难紧急状态，并签署行政令临时放宽失业金补报期限。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄；攻击已得到控制，但系统全面恢复时间尚未确定。行政令称，30 多个州的失业保险系统受到此类攻击影响。转述报道将此事称为“AI 网络攻击”，但未提供攻击技术细节或支持这一定性的证据。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 此次事件并非孤立发生：据《洛杉矶时报》12 月 11 日报道，马里兰州已成为首个因针对政府机构的网络攻击而宣布紧急状态的州，并动员国民警卫队网络安全专家应对全国范围内的政府门户中断。TKC Group 的报道也指出，堪萨斯州劳工部的在线失业保险系统在协调性网络攻击后完全离线，这类攻击波及其他政府的民生保障系统。

**「对受影响申领人的实际影响」** 在 2018 年 7 月 1 日至 2026 年 12 月 9 日期间提交过失业金申请的堪萨斯州申领人，其社会安全号码和银行账户信息可能已经外泄，因此应将这些信息视为已泄露，并按身份盗用防护流程检查异常申领、税务记录和账户变动。行政令临时放宽了补报期限，使系统下线期间没能按时申报的人有机会补交；但全面恢复时间尚未确定，具体延长到何时仍须以州劳工部的后续通知为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.latimes.com/world-nation/story/2026-12-11/maryland-becomes-first-state-to-declare-emergency-over-cyberattacks-targeting-government-agencies">Maryland becomes first state to declare emergency over...</a></li>
<li><a href="https://tkcgroup.co/insights/kansas-unemployment-portal-down-cyberattack">Kansas Unemployment Portal Down After Cyberattacks | TKC Group</a></li>
<li>Governor Laura Kelly Issues Disaster Declaration, Executive Order in Response to Cyberattack, KDOL Provides Update On AI Cyberattack Impacts | Press Releases | Kansas Office of the Governor</li>
<li>Kansas governor issues disaster declaration after AI-driven cyberattack</li>

</ul>
</details>

**标签**: `#网络安全`, `#AI`, `#政府系统`, `#数据泄露`, `#失业保险`

---

<a id="item-tech-news-9"></a>
### [SemiAnalysis：内蒙古数据中心承诺 34GW，已交付约 4GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 报告估算，截至 11 月，内蒙古数据中心承诺容量约 34GW，其中乌兰察布约 25GW；这是承诺规模，并非已建成产能。全区已交付和在建容量各约 4GW，报告预计 2026 年至 2028 年在运容量将增至三倍。报告将电力输送列为主要瓶颈：当地发电充足，但难以送达园区，预计 2027 年供电偏紧，规划中的专用电力设施仅可支撑 7.6GW 负载，不足以覆盖全部承诺容量。

telegram · zaihuapd · 12月22日 13:43

**「背景」** 内蒙古被视为中国数据中心扩张的“西部得州”，乌兰察布是其中的主要承载地。SemiAnalysis 的数据显示，乌兰察布的承诺容量已从 2025 年的 10GW 增至 2026 年 11 月的 25GW，一年内承诺规模显著扩大，这也让配套电力设施能否同步跟进成为关键。

**「影响」** 对计划在内蒙古部署数据中心的运营商而言，承诺容量与可实际并网供电之间存在明显缺口；在专用电力设施仅覆盖 7.6GW 负载的情况下，项目排期和扩容节奏需要以实际供电进度为准，而不能按 34GW 承诺容量规划。

<details><summary>参考链接</summary>
<ul>
<li>China’s West Texas: Inside Inner Mongolia’s 34GW Datacenter Market</li>

</ul>
</details>

**标签**: `#data centers`, `#AI infrastructure`, `#power constraints`, `#China`, `#industry analysis`

---