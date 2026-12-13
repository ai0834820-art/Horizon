---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 22 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [OpenAI 的 abc 猜想预印本引发 Lean 形式化讨论](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek AP 驱动曝 WPA2/WPA3 绕过及 SAE 密钥恢复漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant 2026.12.2 发布关键安全更新](#item-tech-news-3) ⭐️ 8.0/10
4. [用一块 GPU 筛查阿尔茨海默病论文中的重复图像](#item-tech-news-4) ⭐️ 7.0/10
5. [日本 SECOM 因随机种子缺陷签发约 101 万张证书](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 的 abc 猜想预印本引发 Lean 形式化讨论](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 在 GitHub 的 openai/math 仓库发布了一篇标注日期为 2026 年 12 月 11 日的 abc 猜想预印本。当前可见材料只有条目和 Hacker News 讨论，没有论文正文、同行评审或独立验证，因此这应被理解为一项待检验的公开主张，而不是已确认的数学结果。讨论还称同一批材料包含扩展黎曼猜想的 Lean 证明，并引用约 10 万行形式化代码，但这些说法同样尚未经过核验。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中与 Vojta 猜想相关的未决问题，讨论满足 a+b=c 的整数三元组。Lean 是用于机器检查数学证明的交互式定理证明器；相关列表提到 Lean 形式化，并将独立专家验证列为待定项，而形式化本身并不等同于同行评审。

**「影响」** 对关注 AI for math 和形式化验证的读者来说，接下来关键的是能否在 Lean 中复现构建、检查公理依赖并经过同行评审；在这些条件满足前，不应把 abc 猜想或黎曼猜想视为已被证明。

**「社区讨论」** 评论者 pelican0 认为这批材料还给出了与 Alpöge 此前工作独立的扩展黎曼猜想证明，并称三周内出现了两条 RH 证明路线；Tiberium 则称 Lean 证明总计约 10 万行，其中 ABC 约 2.7 万行、Transcendence 约 7 万行，不含 mathlib。另有评论质疑 Alpöge 预先宣布却未发布结果，并列出本批次还包括 Schanuel 猜想，这些均为讨论者说法，尚未见论文或独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence">List of mathematical discoveries made with artificial... - Wikipedia</a></li>
<li><a href="https://www.datacamp.com/blog/abc-and-vojta-conjectures-claudes-new-proof-claims">ABC and Vojta Conjectures : Claude&#x27;s New Proof Claims | DataCamp</a></li>

</ul>
</details>

**标签**: `#abc-conjecture`, `#lean`, `#formal-verification`, `#ai-for-math`, `#number-theory`

---

<a id="item-tech-news-2"></a>
### [MediaTek AP 驱动曝 WPA2/WPA3 绕过及 SAE 密钥恢复漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

12 月 12 日，oss-security 邮件列表披露联发科 AP 的 mt\_wifi 驱动存在多项 Wi-Fi 安全缺陷：可绕过 WPA2/WPA3 认证、恢复 WPA3 SAE 密钥，并可在认证前触发拒绝服务或路由器重启。研究人员 Mohammed al-Ramadany 称，他在 GL.iNet GL-MT6000 上测试发现无需密码即可接入 WPA2 或 WPA3 网络，且其检查过的固件均未修复上述问题。该信息来自邮件列表披露和研究人员陈述，尚不能据此推断所有采用联发科 Wi-Fi SoC 的设备都受影响，具体型号、利用条件与修复状态需以厂商公告为准。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** MediaTek 的 mt\_wifi 是用于接入点的 Wi-Fi 驱动；与 mt76 不同，它不依赖 hostapd，而是在内核中完成认证、四次握手、SAE 和 WPS。此次披露称，相关问题是在 GL.iNet GL-MT6000 的 4.11.4 固件（mt\_wifi 7.6.7.1）上通过空口测试复现的。

**「影响与应对」** 使用联发科 Wi-Fi 芯片的路由器和接入点（包括研究人员测试的 GL.iNet GL-MT6000 以及运行 OpenWrt 的设备）面临未授权接入 WPA2/WPA3 网络、WPA3 会话密钥被恢复以及认证前路由器重启的风险。研究者称其检查过的固件均未修复，因此在厂商发布补丁前，受影响设备不能把 WPA2/WPA3 口令当作充分的接入防护，运营者应关注厂商固件更新并限制无线接口的暴露。

**「社区讨论」** 评论者把此事与历史上“WPS 在配置中显示已关闭却仍可被绕过”的旧漏洞以及 Broadcom 家用路由器 Wi-Fi 栈的类似问题相提并论，提醒关闭 WPS 不一定等于消除攻击面。也有人指出 MediaTek 的 Wi-Fi SoC 在路由器和 OpenWrt 设备中覆盖面很广，因此实际暴露的设备范围值得关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1132">MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 ...</a></li>

</ul>
</details>

**标签**: `#MediaTek`, `#Wi-Fi security`, `#WPA3`, `#authentication bypass`, `#OpenWrt`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 2026.12.2 发布关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 12 月 11 日发布 2026.12.2，官方博客将其定性为一次关键安全更新（critical security update）。不过所给材料只包含指向该公告的链接，没有给出漏洞编号、受影响版本范围、触发条件或修复方式等技术细节，因此目前无法判断问题的严重程度与适用范围。社区讨论把这次更新与 Trail of Bits 12 月 10 日发布的 orjson“未修补严重漏洞”一文联系起来，但现有材料并未说明 Home Assistant 的修复是否直接针对该问题。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 与此次更新相关的讨论指向流行的 Python JSON 处理库 orjson：Trail of Bits 在 12 月 10 日披露其多个未修复的严重漏洞，称攻击者可借此提升权限、访问敏感信息并执行任意代码；该机构还发布了修补后的分支 meteorjson，计划维护至 2027 年 5 月 31 日，并建议开发者改用 pydantic\_core 或 Python 内置 json。

**「升级影响与远程访问」** 仍停留在 2026.12.1 或更早版本的用户，其 Nabu Casa Link 远程访问已被切断，需升级到 2026.12.2 才能恢复；该版本以 meteorjson 替换了未打补丁的 orjson。同样依赖 orjson 的 ESPHome 和 Music Assistant 也需要相应更新，否则仍暴露于同一漏洞。

**「社区讨论」** 一位用户报告，他从 2026.9 升级（Docker、外部配置目录）后丢失了所有设备名称，并怀疑自己的配置不属于官方“名称将被迁移”说明所覆盖的场景；另一位用户则表示，升级只需在设置中点击一次并自动备份，自己从未遇到问题，并称 Home Assistant 是最容易升级的软件之一。还有用户表示自己只通过 WireGuard 访问实例，认为此前受攻击的风险较小。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://nrb.bg/en/trail-of-bits-and-openai-expose-five-unpatched-python-flaws/">Trail of Bits and OpenAI expose five unpatched Python flaws — NRB</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/">Unpatched critical orjson Python library flaws allow code execution</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://www.howtogeek.com/home-assistant-cuts-off-remote-access-for-older-versions-heres-why/">Home Assistant urges users to update immediately or lose remote...</a></li>

</ul>
</details>

**标签**: `#Home Assistant`, `#security vulnerability`, `#orjson`, `#open source`, `#software updates`

---

<a id="item-tech-news-4"></a>
### [用一块 GPU 筛查阿尔茨海默病论文中的重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 在其博客 science.caseyhandmer.com 发布一项计算分析，称在阿尔茨海默病研究论文中发现图像区域被重复使用：他用 GPU 将同一研究者的每个图像区域与其他所有图像区域逐一比对，匹配时允许裁剪、缩放、旋转、镜像、重新着色和对比度反转。讨论中引述的规模是成本低于 100 美元、单块 GPU 数天即可完成。需要说明的是，这是个人博客上的分析而非同行评审论文，本次抓取没有获得原文，因此涉及论文的具体数量、所属期刊及后续处理都无法核实。该方法以作者为范围过滤图像，尚未扩展到全部论文之间的两两比对。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 论文图像完整性检查的难点在于，重复使用的图区常经过裁剪、缩放、旋转、镜像、换色或对比度反转，肉眼和简单哈希都难以可靠识别。社区评论还提到，阿尔茨海默病论文的图像复用此前已有相关报道，因此这次分析被放在既有的科研诚信争议中看待；不过当前材料没有给出旧报道的具体结论。

**「影响」** 该分析在单块 GPU 上耗时数天、成本低于 100 美元，就完成了同一研究者全部论文图像区域的两两比对，这意味着期刊在技术上完全可以把同类筛查纳入投稿流程；市面上已有 Proofig 这类面向出版商的自动化图像查重服务（据其官网介绍），说明瓶颈更可能在采纳意愿而非工具能力。回溯性筛查则受制于图件是否可得：文章指出被撤稿论文会丢失图件文件，许多 NIH 作者手稿也从未提交过图件，因此该方法更易用于在版论文而非历史清理。

**「社区讨论」** 一位自述为阿尔茨海默病研究者（h-index 35）的评论者 nswizzle31 反驳了 HN 上常见的说法——少数造假论文把整个领域引上了“淀粉样蛋白”的歧路，他认为淀粉样蛋白作为致病驱动因素的证据是医学中重复验证最多的发现之一。另有评论者追问，既然单人用一块 GPU 就能在数天内完成，期刊为何不在每篇投稿上运行这类筛查，并指出被撤稿论文的图片文件往往已经丢失，使全库比对更难；也有人批评文章正文带有明显的 AI 生成痕迹，读起来吃力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.proofig.com/">Image Integrity &amp; Image Plagiarism Checker for Research | Proofig AI</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#image-analysis`, `#GPU-computing`, `#scientific-publishing`, `#Alzheimers-research`

---

<a id="item-tech-news-5"></a>
### [日本 SECOM 因随机种子缺陷签发约 101 万张证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 在 Bugzilla 通报，日本 CA 运营商 SECOM Trust Systems 的部分签发环境以启动时间作为随机数生成器的种子来生成证书序列号，导致约 101 万张证书的序列号不够随机、可被复现。问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日通报；SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响。截至 11 月 30 日，仍有 143,179 张受影响证书有效；现有信息只表明序列号可预测，并未表明私钥因此泄露。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 证书序列号是 CA 在签发时分配给每张证书的标识，依赖方用它在吊销查询、日志审计等环节区分和追踪证书。序列号本身不是私钥，因此生成过程随机性不足会削弱证书管理的可追踪性，但不直接等同于证书私钥或签名已被攻破。

**「影响」** 11 月 5 日的修复只覆盖之后签发的证书，不能消除存量证书已带有的可复现序列号；截至 11 月 30 日仍有 143,179 张这类证书有效。

**标签**: `#TLS certificates`, `#CA security`, `#random number generation`, `#Mozilla`, `#PKI`

---