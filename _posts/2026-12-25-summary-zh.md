---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 30 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [研究披露源于 TLS 漏洞的完整零点击 AirDrop 攻击链](#item-tech-news-1) ⭐️ 8.0/10
2. [上游 anacron 被报告存在后门，影响 2.3-46 至 2.3-53](#item-tech-news-2) ⭐️ 8.0/10
3. [Thelio Astra 上的 Arm Hackintosh 与自定义 RDNA3 Metal 驱动](#item-tech-news-3) ⭐️ 8.0/10
4. [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](#item-tech-news-4) ⭐️ 7.0/10
5. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-5) ⭐️ 7.0/10
6. [腾讯混元开源 Hy4.1 flash：220B MoE、1M 上下文](#item-tech-news-6) ⭐️ 7.0/10
7. [路透：追觅搁置赴港 IPO 并收缩业务](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究披露源于 TLS 漏洞的完整零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

一篇安全研究文章（Hacker News 收录）描述了一条完整的零点击 AirDrop 攻击链，其起点是一个 TLS 漏洞，即攻击无需受害者交互即可触发。讨论的焦点在于该链与 iOS PDF 查看器漏洞结合后的效果，评论者将其形容为极为严重的组合。由于所提供的材料不包含文章正文，具体的 TLS 缺陷位置、影响的 iOS 版本、是否已被修复或经独立验证等细节均无法确认。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 在接收文件前依赖 TLS 完成设备身份验证并建立加密传输通道；一旦这一层被绕过，目标设备就可能把攻击者发送的文件当作来自受信任来源而接收。公开演示随后把该 TLS 缺陷与 PDF 查看器漏洞、沙箱逃逸和内核利用串联起来，形成从文件投递到内核代码执行的攻击链。

**「影响与缓解」** 对该攻击演示而言，iOS 用户无需点击，只要接收 AirDrop 传输就可能进入完整接管路径：恶意 PDF 在查看器中执行，第二阶段逃出查看器沙箱，随后由内核漏洞控制手机。在无法确认修复已覆盖该链条时，关闭 AirDrop 或将其限制为联系人可直接减少暴露面。

**「社区讨论」** 有评论者质疑 iOS 为何反复受到此类 PDF 查看器漏洞影响，并认为该查看器及其依赖库应当被放在沙箱中运行；另一名评论者指出 PDF 漏洞并非 iOS 独有，但认为 AirDrop 漏洞与 PDF 漏洞的组合后果非常严重。这些均为评论者的个人观点，而非已证实的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>

</ul>
</details>

**标签**: `#security research`, `#AirDrop`, `#TLS`, `#iOS`, `#zero-click exploits`

---

<a id="item-tech-news-2"></a>
### [上游 anacron 被报告存在后门，影响 2.3-46 至 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

上游 anacron 被报告存在后门，影响 2.3-46 至 2.3-53 版本。社区讨论指出，Debian 稳定版 trixie 仅提供 2.3-43，因此不受影响；Debian testing/sid、Ubuntu 26.10 和 Kali Linux 则发布了受影响版本。评论还称，后门载荷从 /tmp 读取，攻击者至少需要具备写入本地文件的能力，且利用过程包含多个环节。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于在机器未持续运行（如台式机和笔记本）时补跑定时任务的 Linux 工具，常随桌面或笔记本任务包安装。根据 oss-security 的披露，此次问题是在审计 Debian 软件包时发现的；植入的逻辑可让满足特定 SHA-256 哈希的 4KB 载荷以 root 身份执行。

**「影响与处置」** 对运行受影响版本的系统而言，这一后门构成本地提权风险：讨论指出，攻击者至少需要能在 /tmp 写入文件；Ubuntu 26.10（桌面版默认安装 anacron）、其 27.04 每日构建以及 Kali Linux 属于已分发受影响包的范围，而未使用 Debian testing/sid 的稳定版仍停留在 2.3-43，不受影响。管理员应核对版本并尽快升级或停用受影响包；排查时还需注意，按 4096 字节查找 /tmp 文件可能漏掉已执行的载荷，因为 anacron 加入邮件头后文件会增至约 4300 字节。

**「社区讨论」** 有评论者质疑，为何一个老旧稳定软件包中缺乏实际价值的大改动会被合并，并担心维护者审核流于形式；也有人指出，按 4096 字节查找 /tmp 文件的方法在载荷运行后会因 anacron 添加邮件头而失效，并给出了按特征字符串搜索 /tmp/anacron-\* 的替代命令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#open source`, `#Linux`, `#privilege escalation`, `#anacron`

---

<a id="item-tech-news-3"></a>
### [Thelio Astra 上的 Arm Hackintosh 与自定义 RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了在 Thelio Astra 上构建 Arm Hackintosh 的项目，并为 AMD RDNA3 GPU 编写了自定义 Metal 驱动，使这类显卡能够在 macOS 下使用。现有材料未提供可供核验的性能、稳定性或兼容性测试结果。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 传统 Hackintosh 通常在非苹果 x86 硬件上运行 macOS；Arm 平台上的尝试则要把 macOS 放到如 System76 Thelio Astra（Ampere Altra Max）这样的非苹果 Arm 工作站上，并解决独立 GPU 的图形加速问题。该项目为此开发了自定义 Metal 驱动，相关报道称其开发借助 AI 调试渲染故障，驱动覆盖 AMD 的 Polaris、RDNA 2 和 RDNA 3 独立显卡。

**「影响」** 对尝试在非 Apple 硬件或非 Apple GPU 上运行 macOS 的开发者来说，关键工作不只是启动系统，还包括验证自定义 Metal 驱动的行为；有评论者提供 metal2vulkan 一致性测试集，建议作者用它测试该驱动。

**「社区讨论」** steelbrain 指出 Metal 十分复杂，而且没有面向 GPU 驱动作者的规范，并建议用其 metal2vulkan 一致性测试集验证该驱动。关于 Hackintosh 的前景，orthogonal\_cube 认为 M1 和放弃 Intel 支持本应终结这一做法，但乐见仍有延续方案，只是成本可能更高；georgeburdell 则认为 Apple 硬件一流，限制在于操作系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#arm`, `#amd-rdna3`, `#metal-driver`, `#macos`

---

<a id="item-tech-news-4"></a>
### [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰一家法院在涉及隐私的诉讼中下令 Meta 立即停止在荷兰销售其智能眼镜，禁令直接针对这款带摄像头的可穿戴产品。根据评论中引述的法官理由，一群消费者在日常佩戴 Meta 眼镜，会使旁观者不得不判断任何“看似正常的眼镜”是否其实是 Meta 眼镜，并查看 LED 灯以确认自己是否正被拍摄。现有材料没有说明该裁决的生效期限、适用范围以及是否可上诉。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 涉案产品为雷朋 Meta、Oakley Meta 等带摄像头的智能眼镜，其是否正在录制依靠镜架上的 LED 指示灯提示，旁观者能否据此判断自己是否被拍摄此前已引发争议。该案由荷兰独立网络安全组织 Offlimits、技术监督机构 Firewall 与荷兰消费者协会共同提起。

**「对销售与 AI 训练的影响」** 对荷兰消费者而言，法院命令意味着 Meta 智能眼镜将被停止销售；对 Meta 而言，裁决还禁止其使用荷兰居民的录音训练 AI 模型。Meta 已表示将上诉，并称裁决基于对其产品和隐私保护的“错误评估”。

**「社区讨论」** 评论中有人赞同法官的推理，认为关键在于旁观者被迫自行辨认“普通眼镜”与 Meta 眼镜并检查录制指示灯；也有人反问，商店监控和口袋里的手机同样可能拍摄公众，为何单独限制这种眼镜。另有评论者称诉讼还把眼镜制造商 Luxottica 列为被告，并援引荷兰刑法第 139a–b 条和第 441b 条指出，秘密拍摄陌生人或录音本身已属犯罪。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy...</a></li>
<li><a href="https://www.dw.com/en/meta-ordered-to-stop-selling-smart-glasses-in-the-netherlands/a-80292881">Dutch court orders Meta to stop selling smart glasses</a></li>
<li><a href="https://www.yahoo.com/news/world/articles/dutch-court-bans-sales-meta-115505172.html">Dutch court bans sales of Meta glasses in the Netherlands over...</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#privacy`, `#Meta`, `#regulation`, `#Netherlands`

---

<a id="item-tech-news-5"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据 VectorWire 报道，英伟达首席执行官黄仁勋表示，公司将转型为一家前沿 AI 模型公司。目前公开报道只有这一定性表态，未提供模型名称、发布时间、技术路线或商业模式细节，也没有英伟达的一手声明确认，因此尚不能判断这是已落地的能力还是战略宣示。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 前沿 AI 模型公司通常指能够自行训练并发布接近当前能力边界的模型的厂商，而不只是提供训练和推理硬件。据该报道，黄仁勋称英伟达已在物理 AI、机器人和生物领域处于前沿，如今还要向语言模型前沿推进；但报道未给出技术细节或一手确认。

**「对客户与采购模式的影响」** 据 Vector Wire 报道，黄仁勋称英伟达已在物理 AI、机器人和生物学模型上处于前沿，现在要争取在语言模型上达到前沿；这意味着它将与那些既是大客户、又在自研 GPU 和 ASIC 的 AI 实验室在同一赛道直接竞争。评论中引述黄仁勋的说法称，凡存在使用疑问的芯片，英伟达将“在整条供应链上保留技术所有权”，并以出租而非出售的方式提供产品；若该说法属实，依赖其芯片的企业在规划推理算力时可能需要从一次性硬件采购转向订阅式或租赁式安排。

**「社区讨论」** 评论者关注这一转向的商业与竞争后果：有人认为英伟达借芯片追踪与监管需求推动订阅式“硬件即服务”，也有人担心它直接与 OpenAI、Anthropic 等现有客户竞争，而这些客户可能自研 GPU 或 ASIC。另有评论指出，工厂机器人推理更看重本地部署的延迟、安全和连续性，而吸引前沿模型人才可能是比硬件更大的障碍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang: Nvidia Will Now Be a Frontier AI Model ... — Vector Wire</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI models`, `#AI industry`, `#hardware-as-a-service`, `#competition`

---

<a id="item-tech-news-6"></a>
### [腾讯混元开源 Hy4.1 flash：220B MoE、1M 上下文](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯混元 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash，官方称其为迄今最高性价比版本，重点补强日常办公、前端开发与电脑操作能力。该模型采用 MoE 架构，总参数 2200 亿、每 token 仅激活 120 亿，支持图文输入和 100 万 token 上下文；在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点。其定价与 Hy4 flash 持平，旗舰 Hy4 也同步更新，以减少过度思考并节省 token，价格不变；公开信息尚未披露权重许可证和完整评测细节。

telegram · zaihuapd · 12月24日 07:34

**「背景」** 腾讯混元的 Hy 系列采用混合专家（MoE）路线：据 GitHub 与 Hugging Face 模型说明，Hy4.1 flash 的 2200 亿总参数中包含 640 亿 Engram 参数，但每个 token 仅激活 120 亿参数，从而在保持大参数规模的同时压低单位 token 的推理开销。作为 Hy4 flash 的迭代版本，它在与前代持平的价格档位上，把升级重点放在办公、前端开发和电脑操作等应用场景。

**「影响」** 对开发者和企业而言，开源权重结合低激活参数与 1M 上下文，可用于部署长文档处理、前端代码生成和电脑操作代理；但实际采用前仍需核实许可证、硬件需求与完整评测结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent - Hunyuan / Hy 4 . 1 - flash · GitHub</a></li>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>

</ul>
</details>

**标签**: `#Tencent Hunyuan`, `#open-source models`, `#mixture-of-experts`, `#multimodal LLM`, `#computer-use agents`

---

<a id="item-tech-news-7"></a>
### [路透：追觅搁置赴港 IPO 并收缩业务](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

据路透社援引约 20 名知情人士报道，追觅已搁置原计划于 2027 年进行的赴港 IPO（前轮估值约 700 亿元），并在今年 6 月地方基金审批收紧、融资受限后，陆续关停卫星、造车和航空业务。报道还称，追觅旗下 Sky Factory 关联的 29 只基金中，有 23 只获地方政府参投，累计承诺出资 142 亿元，投向 80 余家初创企业。路透社援引内部软件数据称，追觅员工人数在四个月内减少约 1 万人至 1.3 万人，并最终转向京东寻求纾困。

telegram · zaihuapd · 12月24日 10:17

**「国资基金依赖」** 追觅的扩张高度依赖地方国资：其 Sky Factory 关联的 29 只基金中，有 23 只获地方政府参投，累计承诺出资 142 亿元，投向 80 余家初创企业。前员工称公司把政府资金视为“替代性收入来源”，这使其资金链对地方基金审批节奏十分敏感。

**「影响」** 追觅的资金链断裂直接波及被其生态牵动的多个主体：截至停摆前，Sky Factory 关联的 29 只基金曾投向 80 余家初创企业，其中 23 只获地方政府参投，累计承诺出资 142 亿元，这些被投企业与地方出资方的回收前景取决于后续重组安排。同时，据观察者网报道，京东已于 12 月 22 日发布《关于助力追觅科技纾困发展的声明》，宣布向追觅注资以帮助其恢复经营连续性，追觅的供应商、渠道商及员工需关注注资的具体条款与业务收缩范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261222A0E8VT00">刘强 东 为何救俞浩于水火？_ 腾讯新闻</a></li>

</ul>
</details>

**标签**: `#科技产业`, `#硬件`, `#融资与IPO`, `#裁员`, `#地方国资`

---