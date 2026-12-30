---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 35 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [glibc 被指存在 26 年历史的提权漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Google 测试环境代码遭未授权外泄](#item-tech-news-3) ⭐️ 8.0/10
4. [Telegram 开源 TinyASR：75 种语言端侧语音识别](#item-tech-news-4) ⭐️ 7.0/10
5. [谷歌 TPU 产量预计 2027 年追平英伟达](#item-tech-news-5) ⭐️ 7.0/10
6. [字节跳动发布 SeedWorld 世界模型预览版，称五项基准居首](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

名为 ConfusedTCP 的 Linux 内核 TCP/IP 栈内存破坏漏洞已在 oss-security 邮件列表披露；分析摘要称，该漏洞在默认 TCP/IP 配置下可被远程利用。披露信息包含一项 iptables 缓解措施，但现有材料只部分说明了根因和补丁状态。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞编号为 CVE-2026-157840，代号 ConfusedTCP，于 2026 年 12 月 29 日在 oss-security 披露；公开的 oss-sec 索引将其影响范围追溯到 Linux 3.6（2012-09-30）以来的内核。技术背景在于 Linux 的 TCP/IP 栈同时承载 IPv4 与 IPv6，评论重点讨论 IPv4 映射 IPv6 socket 的处理，而公告提供的临时缓解是过滤特定 ICMP destination-unreachable 报文。

**「影响」** 受影响系统的管理员在补丁状态明确前可临时采用评论给出的 iptables 规则，丢弃相关 ICMP destination-unreachable 报文；评论者 jwilk 提醒，邮件列表归档中的命令因部分内容被识别为邮箱地址而损坏，并给出了修正后的命令：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`。材料没有验证该规则能否消除根因或适用于所有受影响配置。

**「社区讨论」** 评论中，wahern 提到 OpenBSD 已移除在 IPv6 socket 上使用 IPv4 的能力，认为这类功能可能增加内核复杂度；grey-area 则强调 7.4 不受影响，并质疑漏洞为何常在补丁发布后才披露。socketcluster 进一步表达了对大型代码库安全性的悲观看法，认为修补可能不断引入新缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">oss-sec: CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#tcp-ip`, `#ipv6`, `#memory-corruption`

---

<a id="item-tech-news-2"></a>
### [glibc 被指存在 26 年历史的提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一份报告声称，glibc 中一个可追溯约 26 年的本地权限提升缺陷允许攻击者在无密码情况下获取 root。评论中的技术分析指出，利用链涉及特权环境变量黑名单遗漏 \`OUTPUT\_CHARSET\`，并叠加字符集名称中的可编程替换规则、被忽略的未知选项及 NUL 分隔字符串处理。该说法目前来自报告与社区讨论，尚无独立复现或官方公告可供确认，漏洞影响范围与修复状态也不明确。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 在以 setuid 等方式提升权限的程序中会启用安全执行模式，清除可能劫持动态加载或字符集转换的环境变量，因此这类防护依赖一份完整的环境变量黑名单。与字符集转换相关的 \`OUTPUT\_CHARSET\` 于 1999 年 8 月引入 glibc，本次问题涉及这一长期存在的处理路径；外部报道将其编号为 CVE-2026-136270，并称其影响 Ubuntu、Debian 等系统，相关修复已提供。

**「实际影响」** 若该缺陷被证实并影响所用版本，具备本地立足点的攻击者可能直接获得 root；管理员应关注各 Linux 发行版的安全公告与补丁，而不应仅依赖未经复现的报告结论。

**「社区讨论」** 有评论者将根因归于字符串处理：黑名单漏掉 \`OUTPUT\_CHARSET\`，字符集名称却能携带替换规则，未知选项又被忽略，从而让字节被夹带；另有评论指出文章未提供 \`exploit.py\`，因此无法自行验证漏洞是否可用。这些属于社区的技术解读和复现诉求，并非已确认结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://cybersecuritynews.com/linux-glibc-privilege-escalation/">26-Year-Old Linux glibc Flaw Lets Users Gain Root Access ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Google 测试环境代码遭未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 披露其测试环境发生未授权外泄，称攻击者利用一名员工的凭据获取了两个广泛提供的 AI 模型版本的代码副本，并表示没有迹象显示其他模型被访问。现有材料未说明受影响模型的具体版本、外泄范围以及是否涉及用户数据，技术细节有限。这起事件引发了关于 AI 模型相关代码保护、凭据管理和测试环境访问控制的讨论。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** Google 用于托管 Gemini 模型的独立云端测试环境与生产服务分开，本次入侵发生在 2026 年 12 月 24 日至 25 日。Google 在 12 月 29 日提交给美国证券交易委员会（SEC）的 8-K 文件中披露，攻击者利用与员工凭证相关的漏洞，获取了两款已广泛提供的 Gemini 4 模型——Gemini 4 Hydrogen 和 Gemini 4 Carbon——的代码副本。

**「影响」** 对运营模型测试环境的企业而言，这起事件凸显员工凭据和最小权限需要纳入对模型代码访问的审计；社区评论认为，即便没有用户数据外泄，模型相关代码流失仍会对 Google 构成商业打击。

**「社区讨论」** 评论者对博客措辞感到困惑：有人指出，文中先说员工凭据被用于获取“代码”，随后又说没有迹象表明其他模型被访问，因此猜测外泄的可能是推理引擎等组件，而非模型权重。另有评论者质疑 Google 为何主动公开一起未涉及用户数据的入侵，并认为这与其一贯的安全记录形成反差。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#Gemini`, `#source code exfiltration`, `#cybersecurity`

---

<a id="item-tech-news-4"></a>
### [Telegram 开源 TinyASR：75 种语言端侧语音识别](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 和 Hugging Face 发布开源语音识别库 TinyASR，包含覆盖 75 种语言的 INT4 量化 Zipformer 模型，单个模型约 30–38 MiB。源内容称，这些模型可在手机、桌面电脑以及通过 WebAssembly 在浏览器中运行，任何人都可免费用于自己的项目。创始人 Pavel Durov 称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是这 75 种语言中最好的端侧语音转文字模型；相关说法来自发布方，源内容未提供基准测试或独立评测。

telegram · zaihuapd · 12月29日 16:11

**「Zipformer 与 INT4 量化」** TinyASR 采用 Zipformer 编码器架构，并把模型权重做 INT4 量化，即把参数精度压缩到 4 位来换取更小的下载体积和内存占用。其 Hugging Face 页面显示，这批约 30–38 MiB 的模型运行时占用约 100 MiB 内存，这使本地推理能够进入浏览器（WebAssembly）等资源受限的环境。

**「影响」** 对开发者而言，单个 30–38 MiB 的 INT4 模型及 WebAssembly 支持使 75 种语言的语音转文字可以直接在移动端、桌面端或浏览器本地运行，而不必依赖云端识别接口；但源内容未说明各平台的具体包、各语言的实际准确率或除“可免费使用”之外的许可条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open source models`, `#on-device AI`, `#model quantization`, `#multilingual NLP`

---

<a id="item-tech-news-5"></a>
### [谷歌 TPU 产量预计 2027 年追平英伟达](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户正越来越愿意讨论改用谷歌和 AMD 的芯片。报道预计谷歌 2027 年的芯片产量将追平英伟达，并称 Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。报道认为，这对英伟达的短期财务影响可能有限；英伟达则表示芯片供不应求，预计下一财年营收增长 75%。微软商业业务 CEO 称不希望受制于任何一家供应商，将继续自研芯片。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 这一动向建立在谷歌将自研 TPU 对外出租的既有计划之上。据路透社此前报道，Meta 与谷歌的数据中心 TPU 谈判针对 2027 年，谷歌云最早可能在 2026 年提供租赁，双方还在推进让 PyTorch 支持 TPU 的工作。

**「对算力采购的影响」** 对计划在 2027 年扩容的 AI 基础设施买方而言，谷歌 TPU 可成为与英伟达谈判的第二供应来源，但路透社称 Meta 已同意租用谷歌 2027 年大部分 TPU 产能，而谷歌与黑石的合资项目预计 2027 年才先上线 500MW 容量，其他客户近期可获得的增量可能有限，需尽早锁定合约并保留英伟达或 AMD 方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://diesignal.com/articles/meta-signs-multi-billion-dollar-google-tpu-rental-keeps-nvidia">Meta ’s Google TPU Rental Deal Keeps Nvidia in the Mix — Die Signal</a></li>
<li><a href="https://www.blackstone.com/news/press/blackstone-announces-joint-venture-with-google-to-create-new-tpu-cloud/">Blackstone Announces Joint Venture with Google to Create New ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/meta-eyes-massive-google-tpu-202612570.html?fr=sycsrp_catchall">Meta Eyes Massive Google TPU Capacity Through Crux AI And ...</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#Google TPU`, `#AI chips`, `#AMD`, `#AI infrastructure`

---

<a id="item-tech-news-6"></a>
### [字节跳动发布 SeedWorld 世界模型预览版，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld 的 1.0 Preview 版，称其可由提示词或图片生成可实时交互的虚拟世界，并同步生成声音。用户可分别控制视角、物体运动和事件，通过键鼠或文字指挥角色，也可拖动物体来指定轨迹。团队宣称该版本在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00、第二名为 55.10，并称其可用于机器人训练、提高真机任务成功率；但该次发布未提供论文或技术细节，上述成绩与效果均属团队自述，预览版目前仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型的目标是让模型学习环境中的物理规律与因果变化，从而生成可交互、能预测后续状态的虚拟场景。此前这类系统往往在真实感与可控性之间取舍：基于提示词的模型画面逼真但精细控制有限，代码式 3D 工具控制精确却依赖手工搭建。字节跳动 Seed 团队在官方博客中称，SeedWorld 将视角、物体运动、事件触发和原生音频作为独立控制项，并允许用户定义场景规则、用键鼠或自然语言指挥角色，以及拖动物体设定轨迹。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/blog/seedworld-%E4%B8%96%E7%95%8C%E6%A8%A1%E5%9E%8B%E5%8F%91%E5%B8%83">Seed News - ByteDance Seed Team</a></li>
<li><a href="https://xiaohu.ai/en/article/seedworld/">ByteDance Seed releases SeedWorld: #1 across five benchmarks ...</a></li>

</ul>
</details>

**标签**: `#world models`, `#ByteDance Seed`, `#generative AI`, `#AI benchmarks`, `#robotics`

---