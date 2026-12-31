---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 32 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [美五机构呼吁加速后量子密码迁移](#item-tech-news-1) ⭐️ 8.0/10
2. [40C3：用转义序列指纹识别终端仿真器](#item-tech-news-2) ⭐️ 8.0/10
3. [Ladybird 浏览器引擎发布 Windows Alpha 版](#item-tech-news-3) ⭐️ 7.0/10
4. [USB-C 兼容性背后的线缆与供电复杂性](#item-tech-news-4) ⭐️ 7.0/10
5. [L2 辅助驾驶首个强制性国标 2027 年实施](#item-tech-news-5) ⭐️ 7.0/10
6. [开源工具在 UEFI 阶段解锁 RTX 40 系屏蔽核心](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美五机构呼吁加速后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家政府机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移。美国国家标准与技术研究院（NIST）同日发布指南，将小于 384 位的椭圆曲线算法列为现已弃用、2027 年 12 月 31 日后禁用，并称 DSA、已弃用的 Diffie-Hellman 组和配对密码最为脆弱，需要立即缓解。指南还列出 P-256、Ed25519 等椭圆曲线算法，并规定 RSA 等算法在 2028 年底后弃用、2032 年底后拟全面禁用。

hackernews · ledoge · 12月30日 22:10 · [社区讨论](https://news.ycombinator.com/item?id=51125217)

**「背景」** 后量子密码迁移的核心，是用能抵御量子计算攻击的公钥算法替换现有体系中的传统算法；美国政府此前已就这一议题发布联合声明。此次五机构声明是该进程的后续文件，并明确要求相关系统依照 NSA 的 CSA 以及 NIST、CISA 的指南加快过渡。

**「对迁移与合规的影响」** 对联邦机构及其技术供应商而言，NIST IR 8547 的弃用与移除时间表将成为制定后量子迁移路线图的直接依据：NIST 表示高风险系统会更早迁移，相关报告面向联邦机构并可供技术提供方参考。开发者需要据此核查仍在使用的算法和加密库，并确认其 FIPS 合规路径如何与这些节点衔接；社区评论中已有人提出，NIST 800-171 与 CMMC 2.0 的 FIPS 加密要求将如何受此影响，目前尚无官方说明。

**「社区讨论」** 评论区中，LawnGnome 反驳“只是重复上次公告”的说法，认为此次对算法类别乃至具体算法给出了更明确的指引；jawns 则认为这是同一公告的再申明，只是语气更急，并推测相关弱点可能已被利用（属个人推断）。alhirzel 关注这些要求将如何影响 NIST 800-171 与 CMMC 2.0 中的 FIPS 加密要求。

<details><summary>参考链接</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | CISA</li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc">Migration to Post-Quantum Cryptography - NCCoE</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#elliptic-curve cryptography`, `#security migration`

---

<a id="item-tech-news-2"></a>
### [40C3：用转义序列指纹识别终端仿真器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

在 40C3 的一场演讲中，演讲者展示了如何用数 KB 精心构造的转义序列探测终端仿真器，并利用 Unicode 字符宽度测量和光标位置报告（CPR）的响应延迟等特征对其进行指纹识别。该分析关注终端在收到探测时会泄露哪些信息，面向重视远程会话隐私的用户以及需要判断终端能力的开发者，而非发布新产品或标准。由于没有提供演讲正文，具体测量结果和工具是否会公开尚不清楚。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器会自动响应特定的查询转义序列（例如设备属性查询、光标位置报告等），而响应内容与行为会因软件而异，这构成了终端指纹识别的技术前提：不同模拟器对 Unicode 字符宽度的测量结果存在差异，自动查询响应的延迟也各具特征。jquast 的 wcwidth 库为使用“遗留宽度”测量的终端提供修正，其 ttyscan 扫描工具在每次查询后检查光标位置报告，并可通过 TTYSCAN\_QUERY\_TIMEOUT 配置超时，用来识别不作响应的自动化终端；该工具要求 Python 3.6 及以上，也可作为独立脚本运行。

**「影响」** 对希望隐藏终端环境的用户来说，即便终端不主动自报身份，仿真器的响应特征仍可能被用于识别，因此仅依赖 \`TERM\` 等类型声明不足以保证匿名。开发者若考虑自动探测终端能力，nuc1e0n 等评论者认为这类启发式可能不可靠，并建议直接展示输出让用户确认。

**「社区讨论」** 评论中，jquast 分享了自己维护的 ttyscan 项目，称可通过 Unicode 宽度测量以及光标位置报告自动响应的延迟识别不主动自报身份的终端；piekvorst 则表示自己不用终端仿真器，而是在 9term 和 Acme 中经纯文本区域使用标准流，因而没有这类泄露。nuc1e0n 认为用不可靠的启发式自动探测 256 位或 24 位颜色能力本身是隐私侵犯，icecheese 则举出 ASCII 艺术编辑器 Durdraw 希望获知字体以准确导出 PNG 或 GIF 的正面用例；Bender 在称赞“客户端泄露”演示的同时，询问指纹识别代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/jquast/wcwidth">jquast /wcwidth: Python and C11 library that measures the width of...</a></li>
<li><a href="https://opendeer.net/en/repo/jquast/ttyscan">ttyscan · terminal capability scanner · OpenDeer</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-3"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立开发的浏览器引擎 Ladybird 已发布 Windows 版 Alpha，让 Windows 用户能够试用这一非 Chromium、从零构建的引擎。此次发布仍处于 Alpha 阶段，并非生产就绪版本。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是由 501\(c\)\(3\) 非营利组织 Ladybird Browser Initiative 从零开发的独立开源浏览器引擎，采用 BSD 2-Clause 许可证。与基于 Chromium 等现有引擎的项目不同，它由该组织专注于从底层实现浏览器，官方 alpha 版本面向 Windows、macOS 和 Linux。

**「对早期用户与嵌入开发者的影响」** 这是 Windows 平台的 alpha 版本，早期用户和开发者应将其当作测试构建，而非可直接替代现有浏览器的生产环境。对希望在桌面应用中嵌入独立引擎的开发者，Ladybird 仓库的嵌入式版本议题（\#4341）指出，Tauri 支持自定义运行时，因此可由独立适配层基于 LibWebView 接口实现集成，而无需 Ladybird 团队自行维护一个类似 Electron 的框架——该方案目前仍是议题中的提议，尚需在实际应用中验证并做基准测试。

**「社区讨论」** 有评论者认为，Ladybird 是首个真正适合嵌入的非 Chromium 引擎，看重其运行时体积、API 和许可证，并期待类似 Electron 或 Tauri 的项目采用它。也有用户报告，在 macOS 上测试时，复杂 canvas 和 WASM 场景比 Chrome 略慢；空载时占用约 112MB，播放 YouTube 视频时约 570MB，多开重型站点时约 1.5GB，但关闭这些站点后内存会迅速回落。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird/issues/4341">Embedded version of Ladybird · Issue #4341 · LadybirdBrowser ...</a></li>

</ul>
</details>

**标签**: `#browser engines`, `#open source`, `#Windows`, `#web browsers`, `#cross-platform`

---

<a id="item-tech-news-4"></a>
### [USB-C 兼容性背后的线缆与供电复杂性](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇面向硬件与系统读者的深度解析梳理了 USB-C 线缆、充电器和设备之间被隐藏的复杂性，以及由此产生的互操作性与合规问题。文章关注的重点不是某一款产品，而是同一接口外观下，不同线缆能力、供电协议和设备行为如何导致实际兼容性失败。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 把供电和数据传输收拢到同一接口，但供电能力并不由接口外形决定：设备需要读取配置通道（CC）上的电阻等标识来判断线缆和充电器能提供多大电流，再通过 USB Power Delivery 协商电压与功率。例如，旧式 USB-A 转 USB-C 线缆依靠 56 kΩ 上拉电阻表明默认供电能力，电阻缺失或不符合规范会让设备误判，表现为充电缓慢甚至不充电。像 WhatCable 这类 macOS 工具会读取系统已暴露的 USB-C 与 USB PD 信息，帮助判断瓶颈究竟在线缆、充电器还是主机。

**「对用户与合规的影响」** 对需要排查 USB-C 故障的用户，社区推荐的 whatcable（macOS）和 usbeehive（Linux，含 GNOME 扩展 usbee）可读取已插入线缆的实际能力；评论者指出，一些只配廉价 USB-C 口的设备因电阻配置不合规而无法从符合 PD 规范的充电器取电，其变通做法是随身携带一条 USB-A 转 USB-C 线。合规层面，据检索资料，欧盟指令 2022/2380 要求 12 类设备自 2024 年 12 月 28 日起提供 USB-C 接口（15 W 以上须支持 USB PD），笔记本电脑自 2026 年 4 月 28 日起适用，但强制统一接口并不保证具体配件之间可以互操作，选购线缆与充电器时仍需核对其实际规格。

**「社区讨论」** 有评论者认为，USB-C 把原本明显的物理不兼容变成了更难定位的静默故障，并称部分廉价 USB-C 设备无法由合规 PD 充电器供电，常用变通办法是用 USB-A 转 USB-C 线绕过；也有评论者推荐 whatcable 和 usbeehive 等工具来识别线缆能力。另有评论者持较正面的体验，认为经过逐项挑选后，可以用 USB-C 统一充电器和线缆，从而简化日常使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.whatcable.uk/">WhatCable: Know what your USB-C cable can really do</a></li>
<li><a href="https://www.raydingcable.com/usb-c-56k-resistor/">USB-C Cable 56kΩ Resistor Explained | RayDing Cable</a></li>
<li><a href="https://eztoolset.com/usb-c-gets-more-universal-in-the-eu-as-the-2026-laptop-mandate-takes-effect/">EU USB - C mandate explained: what changes for laptops and chargers</a></li>
<li><a href="https://safeguard.sh/resources/blog/charging-ports-evolution-usb-c-pd-qi2-and-juice-jacking">Charging Ports: USB - C , USB PD, Qi2, the EU Rule... | Safeguard Blog</a></li>

</ul>
</details>

**标签**: `#usb-c`, `#hardware`, `#standards`, `#interoperability`, `#diagnostics`

---

<a id="item-tech-news-5"></a>
### [L2 辅助驾驶首个强制性国标 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）作为我国 L2 级组合驾驶辅助首个强制性国家标准，将自 2027 年 1 月 1 日起实施。标准按功能把系统分为基础单车道、基础多车道和领航驾驶辅助三类，并明确驾驶员状态检测、人机交互要求，以厘清驾驶员与系统的责任边界。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景，同时对数据记录提出要求；公告未给出具体试验流程或判定阈值。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 该标准由工业和信息化部组织制定并归口，2026 年 6 月 27 日经市场监管总局、国家标准化管理委员会批准发布，拟于 2027 年 1 月 1 日起实施。更早的 2025 年 9 月，相关强制性国家标准曾发布征求意见稿及编制说明（计划号 20254323-Q-339），此次实施公告是这一制定流程的后续节点。

**「影响」** 对车企和供应商而言，2027 年 1 月 1 日前需让相关 L2 系统满足驾驶员状态监测、人机交互提示、数据记录及施工区、环岛场景验证等要求；由于公告未披露试验流程和判定阈值，具体合规设计仍需依据标准全文确定。

<details><summary>参考链接</summary>
<ul>
<li>《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</li>
<li>强制性国家标准 《智能网联汽车 组合驾驶辅助系统 安全要求》 （征求意见稿） 编制说明 2025年09月</li>

</ul>
</details>

**标签**: `#automotive`, `#standards-regulation`, `#ADAS`, `#driver-monitoring`, `#China`

---

<a id="item-tech-news-6"></a>
### [开源工具在 UEFI 阶段解锁 RTX 40 系屏蔽核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源项目 nv-uefi-unlocker 声称可在 UEFI 阶段修改临时寄存器，唤醒多款 RTX 40 系显卡中被软屏蔽的计算单元，无需硬件改装或刷写 VBIOS，断电后即恢复原厂状态。据引述 Tom&\#x27;s Hardware 的社区实测，RTX 4050 移动版核心数提升约 20% 至 3072 个、跑分提升约 13%，RTX 4080 解锁后核心规模接近 4080 Super，RTX 4090 可增至 16896 个核心。这些性能数字来自社区报告而未经独立验证，且该工具无法绕过物理熔断，显存规格也没有变化，使用时还需调整安全启动设置。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 所谓“开核”是指重新启用 GPU 上被屏蔽的计算单元；nv-uefi-unlocker 的仓库将其定位为 Windows UEFI 驱动加载前的 NVIDIA GPU 解锁器（M0–M4），发布页列出的技术路径包括 SEC2 scrubber、FWSEC/WPR2、已签名 Booter 和通用解锁。该仓库同时提到 RTX 3080 10GB 的 UEFI 实验以及 Turing 谱系的 boot-hook 研究，第三方 GPU 解锁项目目录也把 Windows 10/11 预启动 UEFI 解锁列为 RTX 20/30/40 的既有路线。

**「影响与注意事项」** 对希望榨取现有显卡性能的用户而言，这一方式提供了不刷写 VBIOS、重启断电即回退的临时调优途径，但仍需改动安全启动配置，且受物理熔断与显存规格限制，实际收益仅限于核心规模提升。它更适合愿意承担风险的硬核玩家尝鲜，不应被当作稳定或厂商认可的性能提升方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin / nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/releases">Releases · physicsdolphin / nv - uefi - unlocker · GitHub</a></li>
<li><a href="https://gpu-unlock.net/projects">GPU Unlock Projects on GitHub : Linux, Windows, NixOS, vGPU</a></li>

</ul>
</details>

**标签**: `#GPU`, `#hardware-modding`, `#RTX 40 series`, `#open-source`, `#UEFI`

---