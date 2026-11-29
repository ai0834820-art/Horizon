---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 25 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Hugging Face 恶意 GGUF 模型据称波及 2400 名受害者](#item-tech-news-1) ⭐️ 8.0/10
2. [Gmail 将于 2027 年 1 月终止第三方地址“Send as”发送](#item-tech-news-2) ⭐️ 7.0/10
3. [代码驱动的 AI 插图比专用图像模型更易编辑](#item-tech-news-3) ⭐️ 7.0/10
4. [谷歌拟要求 AI 代理经 MCP 接入 Workspace](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Hugging Face 恶意 GGUF 模型据称波及 2400 名受害者](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 8.0/10

据报道，Hugging Face 上带有隐藏恶意内容的 GGUF 大模型已波及约 2400 名受害者，事件被归类为开放权重模型分发与加载环节的供应链安全风险。现有材料没有提供攻击样本、受影响模型清单或 Hugging Face 的官方处置细节，因此 2400 这一数字应视为报道中的统计，而非独立核实的结果。对下载并运行第三方 GGUF 模型的用户而言，这意味着模型文件本身需要按不可信输入处理，并配合足够的沙箱隔离。

hackernews · homarp · 11月28日 11:57 · [社区讨论](https://news.ycombinator.com/item?id=50676752)

**「背景」** 此次事件针对的是 GGUF 这类供本地推理工具加载的模型文件：对 Hugging Face 约 327 万个公开模型仓库的扫描发现 5 个恶意仓库、合计 2,428 次下载，风险既来自被投毒的聊天模板，也来自两个在模型权重之后附加 Windows 程序的样本。主活动 Mir2k 将 Windows 远程访问木马藏在 GGUF 文件末尾，再借助聊天模板让模型打印用于解包该载荷的命令。

**「实际影响」** 对通过 llama.cpp 等运行时加载 GGUF 模型的用户而言，风险点在于模型文件 tokenizer 配置中以 Jinja2 字符串形式内嵌的 chat template：按该模板格式化对话时，模板内容就会被渲染执行。因此下载模型后应将 tokenizer.chat\_template 与模型原作者发布的官方模板逐项比对，任何偏差都应视为可疑信号；也可用 gguf-radar 这类工具在不加载模型的前提下静态扫描并重建权重不变的干净 GGUF 文件。更稳妥的做法是把推理运行时放入隔离沙箱，避免模板中的隐藏指令直接触达宿主机和凭据。

**「社区讨论」** 有评论者称自己把 llama.cpp 放在只能受控连接的虚拟机里运行，并提醒伪装成量化的恶意模型同样值得警惕；另一名评论者认为此次并未利用推理引擎漏洞或实现沙箱逃逸，问题出在聊天模板，且相同逻辑也能藏进权重，因此只能依赖足够强的沙箱隔离。还有人追问攻击是否仅发生在元数据或聊天模板而非权重投毒，以及这种做法是否成本更低、是否更难检测——这些判断尚未由原文细节证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/gguf-malware-hugging-face-chat-template-gguf-radar-november-2026">GGUF Malware: 5 Models, 2,428 HF Downloads (Nov 2026 ...</a></li>
<li><a href="https://x.com/i/trending/2126717947431264256">Malicious GGUF Models Hide Malware in Hugging Face Repos</a></li>
<li><a href="https://brandefense.io/security-news/malicious-gguf-models-hugging-face/">Malicious GGUF Models: Hidden Payloads - Brandefense</a></li>
<li><a href="https://dev.to/alessandro_pignati/the-silent-hijack-why-your-gguf-chat-templates-are-a-security-time-bomb-p9g">The Silent Hijack: Why Your GGUF Chat Templates ... - DEV Community</a></li>
<li><a href="https://github.com/Root0ne/gguf-radar">GitHub - Root0ne/ gguf -radar: Checks LLM model files for hidden...</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-model-poisoning-self-hosted-llm-stealer-20/">Model Poisoning: Credential Exfiltration in Self-Hosted LLM ...</a></li>

</ul>
</details>

**标签**: `#AI supply chain security`, `#Hugging Face`, `#GGUF models`, `#LLM security`, `#malware`

---

<a id="item-tech-news-2"></a>
### [Gmail 将于 2027 年 1 月终止第三方地址“Send as”发送](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

据评论中引用的 Google 官方支持页面，Gmail 的“Send as”（以其他地址发送）功能将于 2027 年 1 月起停止支持第三方邮箱地址：届时用户将无法再在 Gmail 网页版或移动端以工作别名、非 Gmail 账户等自有地址发信。该公告把时间点表述为“2027 年 1 月起”，现有材料中没有更具体的日期，也未说明官方替代方案。需要说明的是，原始投稿是一篇博客文章，多位评论者指出其为 LLM 生成的文字，可独立核实的实质内容基本只有上述官方支持页面。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**「背景：什么是“Send as”」** Gmail 的“Send as”（以其他地址发送）功能已存在多年：用户可将自己拥有的其他邮箱地址——例如工作别名或非 Gmail 账号——添加到 Gmail，并在网页版或手机客户端以该地址发信。Google 支持页面确认，这项第三方邮箱账号支持将于 2027 年 1 月停止，所以此次变动是取消一项既有的代发能力，并非新增限制。

**「实际影响」** 对把自有域名、工作别名或其它第三方邮箱接入 Gmail 的用户和团队来说，2027 年 1 月起将无法继续在 Gmail 网页版或移动应用中用这些地址发信；要继续保留原发件身份，需要把发信环节迁到仍支持该地址的邮件客户端或服务。官方说明同时列出 Gmail 到 Gmail 别名和 Google Workspace “Send as” 等例外，迁移前应先核对账户属于哪一类，并验证替代客户端能正常代发。

**「社区讨论」** 评论者对迁移路径分歧明显：Jach 称将因此在数十年后首次改用 Thunderbird 等非网页邮箱客户端，jsnell 则质疑 Google 为何选在此时砍掉该功能，并表示只以 Gmail 地址发信或改用 Workspace 域名对他都不可行；wry\_xy 正在为自己“Cloudflare 免费邮件转发 + Gmail Send as”的用法寻找免费替代方案。smithbob 提醒，该功能发出的邮件实际仍由用户的 Gmail 账户发送并签名，与部分用户的设想并不一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third - party email account support in Gmail ...</a></li>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third-party email account support in Gmail</a></li>
<li><a href="https://shipmail.to/blog/gmail-send-as-ending-january-2027">Gmail &quot;Send as&quot; Ends in January 2027: Migration Guide</a></li>
<li><a href="https://www.captaindns.com/en/blog/gmail-send-as-third-party-addresses-2027">Gmail cuts &quot;Send as&quot; for third-party addresses in January 2027</a></li>

</ul>
</details>

**标签**: `#gmail`, `#google`, `#email`, `#platform-policy`, `#ecosystem-lock-in`

---

<a id="item-tech-news-3"></a>
### [代码驱动的 AI 插图比专用图像模型更易编辑](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison 在 11 月 28 日的文章中提出，让纯文本输出的大模型用代码定义图像——SVG、HTML/CSS、Canvas、Blender 脚本、WebGPU 着色器或 PDF——比直接用文生图模型更适合解释性图表、可编辑海报、UI 组件、可视化和游戏素材，因为产物本身是代码，可以继续被精确修改。他以 Gemini 4 Neon 在 AI Studio 中生成一张 1970 年代风格的鸮鹦鹉（kākāpō）保护海报作为演示，过程需要多轮迭代，部分原因是 AI Studio 不渲染 SVG，模型无法自行发现视觉错误。他称 AI Studio 联网检索了海报上的种群数字，自己核对后确认正确。他也保留限定：照片级写实图像仍应交给专用图像模型；后者虽已能较稳定地多轮编辑，但放大后仍会出现瑕疵，文字由模型直接生成导致缺乏字体排印的一致性，且图像是“扁平”的、无法直接操作单个图层；文末更新还提到 Ideogram 4.0 声称可通过结构化 JSON 提示实现边界框布局控制。

rss · Simon Willison · 11月28日 17:45

**「背景」** 传统 AI 生图工具（如 Stable Diffusion、DALL-E、Midjourney）直接输出位图；过去约 15 个月出现的 Nano Banana、ChatGPT Images 等 LLM 驱动变体增强了多轮编辑，但最终产物仍是像素图像。SVG 等代码定义的图形则以文本保存，可用代码或 Inkscape、Adobe Illustrator 等矢量工具逐元素修改。文本输出 LLM 还能借编码环境生成 HTML/CSS、Canvas、Blender 脚本等文件，这构成文章比较两类工作流的前提。

**「对工作流的影响」** 对需要交付可维护设计物的开发者来说，直接后果是流程中要加入渲染与检查环节：生成的 SVG 可以在 Inkscape、Adobe Illustrator 或 Boxy SVG 中打开并可视化编辑，文字也能直接在源码里改，但像 AI Studio 这类不渲染 SVG 的界面需要外部渲染器或截图回传，模型才能定位排版错误。

**标签**: `#LLMs`, `#AI-generated images`, `#SVG`, `#code generation`, `#design workflows`

---

<a id="item-tech-news-4"></a>
### [谷歌拟要求 AI 代理经 MCP 接入 Workspace](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 7.0/10

据 The Information 报道，谷歌将要求开发者从 2027 年 2 月起让 AI 代理通过 MCP 服务器接入 Gmail 等 Workspace 应用，而不再直接调用 REST API。新规覆盖整个 Workspace 系列，AI 代理读取用户邮件和文档的入口将转到谷歌的 MCP 服务器。报道称这一变化已引发开发者明显反对；目前报道未提供谷歌的官方技术细节、迁移步骤或兼容安排。

telegram · zaihuapd · 11月29日 03:00

**「背景」** 谷歌在 11 月 24 日将 8 个 Workspace MCP 服务器转为正式可用，并在 API 条款中加入相关规定，使 MCP 服务器成为 AI 代理访问 Gmail、Drive 等 Workspace 数据的统一入口。谷歌 Workspace 更新说明称，这项要求从 2027 年 2 月 1 日起技术执行，届时 AI 代理直接调用 Workspace REST API 将只能使用 Standard Tier 配额，无论其原本属于哪个层级。

**「对开发者的影响」** 根据谷歌的配额说明，从 2027 年 2 月 1 日起，AI 代理直接调用 Workspace REST API 时，无论账户原本属于哪个层级，都只能使用 Standard Tier 配额；因此，那些高并发或需要大批量读取邮件、文档的集成可能会更早受到限流。相关开发者需要评估迁移到谷歌的 Workspace MCP 服务器，或重新设计调用量和配额方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techstackups.com/articles/google-workspace-ai-agents-mcp/">Google Will Make AI Agents Use Its Workspace MCP Servers .</a></li>
<li><a href="https://workspaceupdates.googleblog.com/?m=1">Google Workspace Updates</a></li>
<li><a href="https://developers.google.com/workspace/guides/quota-pricing">Understand Google Workspace API and MCP server pricing and...</a></li>
<li><a href="https://developers.google.com/workspace/guides/quota-pricing">Understand Google Workspace API and MCP server pricing and...</a></li>

</ul>
</details>

**标签**: `#Google Workspace`, `#MCP`, `#AI agents`, `#API policy`, `#developer ecosystem`

---