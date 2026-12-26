---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [谷歌称 Debian anacron 包被植入可提权后门](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 扩展模型与硬件支持并改进 KV 缓存](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 发布：Rust 重写版与安装行为受关注](#item-tech-news-3) ⭐️ 7.0/10
4. [《Grug Brained Developer》：以简单对抗软件复杂性](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌称 Debian anacron 包被植入可提权后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队称，Debian 的 anacron 软件包被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此执行一段 4 KB 的载荷并获得 root 权限。该团队称后门自 2025 年 12 月起存在，藏在一项错误修复代码中，载荷内容未知，推测用于加载更多代码。团队表示已在本地验证后门可用，并于 12 月 23 日通报 Debian；这些说法目前来自其通报，尚不能视为已获独立确认。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Linux 上用于补跑设备关机期间错过任务的调度工具。据外部报道，此次被植入后门的改动于 2025 年 12 月引入，并随 2.3-46 至 2.3-53 版本分发，除 Debian 外还波及 Ubuntu 和 Kali Linux。

**「影响」** 运行受影响版本的系统可能被以 root 权限执行攻击者指定的载荷，使用这些版本的管理员应核查已安装的 anacron 版本，并跟进 Debian 的修复信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Debian`, `#anacron`, `#backdoor`, `#root privilege escalation`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 扩展模型与硬件支持并改进 KV 缓存](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，包含来自 427 名贡献者的 1,055 个提交，新增 Qwen4 MoE 在 NVIDIA、AMD ROCm 和 Intel XPU 上的支持，以及 Amazon-FMR Ergo、Molmo3、Cohere Transcribe 2.0 等模型与多模态集成。引擎核心加入 Hopper SM90 上经 FlashAttention 4 实现的本地 FP8-KV 注意力、全注意力的 NVFP4 KV 缓存配合滑动窗口层的 FP8 方案，以及 \`--attention-backend CAKE\` 和 Intel XPU 的 \`XPU\_ATTN\` 后端。Rust 前端新增 Anthropic 兼容的 \`/v1/messages\` 与 \`/v1/messages/render\`，默认 PyPI wheel 面向 CUDA 13.2，同时提供 ROCm 10.1、XPU、CPU 和 AWS EFA 的容器镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源的大语言模型推理引擎，通过可插拔的注意力后端和 KV 缓存管理，把同一套服务接口适配到不同模型与硬件平台。其发布包同时覆盖 CUDA、ROCm、XPU 与 CPU 的 wheel 和容器镜像，因此版本更新往往把模型接入、内核优化和运行时依赖调整打包在一起。

**「实际影响」** 使用 Hopper SM90 的部署方可评估新的本地 FP8-KV 注意力路径；依赖 gpt-oss Harmony 的调用方需要迁移，因为该版本用本地 Harmony 渲染器和统一解析器替换并移除了 \`oss-harmony\`。升级时还应核对默认 CUDA 13.2 wheel 与现有驱动、依赖的兼容性。

**标签**: `#vLLM`, `#LLM inference`, `#KV cache`, `#multimodal`, `#release notes`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写版与安装行为受关注](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 已发布，这套长期运行的去中心化 P2P 网络现在以 Rust 重写版本呈现。社区讨论指出，它与 Ian Clarke 早期的 Java 版同源，原项目已更名为 Hyphanet，而 Locutus 项目转用了 Freenet 名称。讨论集中在匿名性是否构成相对现有互联网的关键优势、WebAssembly 平台的自定义 ABI，以及卸载后服务仍运行并留下系统级文件的问题。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 据 Freenet 1.0 的发布说明，这一版本由 Ian Clarke 团队在多年架构重写后推出，以 WebAssembly 合约和 delegate 支持无需服务器的实时去中心化应用。发布方承诺当前版本上已部署的应用在平台更新后仍可运行，但新版本不兼容更早的 Hyphanet；社区评论也指出，早期 Java 版 Freenet 已更名为 Hyphanet，而新版 Freenet 是 Rust 重写。

**「影响」** 准备试用的用户需注意，有评论者报告在执行卸载命令并关闭 macOS 应用后服务仍未停止，且需要手动移除由 root 所有的符号链接；因此部署前应先验证停用和清理路径。

**「社区讨论」** 有评论者认为，如果 Freenet 不能提供强匿名性，它与现有互联网相比就缺少核心差异；另一名开发者认可其 WebAssembly 路线，但抱怨各宿主平台的 ABI 不统一，增加了工具链的适配成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-freenet-1-0-decentralized-network/">Freenet 1.0 Released: A New Take on Decentralized Networks</a></li>
<li><a href="https://xenospectrum.com/en/freenet-app-backwards-compatibility/">Freenet 1.0 Released: Decentralized Web Platform Needs No ...</a></li>

</ul>
</details>

**标签**: `#decentralized networks`, `#privacy`, `#peer-to-peer`, `#Rust`, `#open source`

---

<a id="item-tech-news-4"></a>
### [《Grug Brained Developer》：以简单对抗软件复杂性](https://grugbrain.dev/) ⭐️ 7.0/10

《Grug Brained Developer》是一篇以“grug”视角写成的软件工程随笔，主张把复杂性视为核心风险，并用简单、显式、务实的代码与抽象加以控制。它并非新版本或技术发布，而是旧文在 Hacker News 上再次引发讨论；文章提供的是工程原则与经验，而不是新的技术能力或可验证的性能结果。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》是 grugbrain.dev 上的一篇个人文章，作者以自嘲“不太聪明”的穴居人程序员口吻，把多年编程中零散学到的经验整理成一份短小、易读且带幽默感的清单（标题中的 2022 表明这是一篇旧文）。有读者将其概括为：一个虚构的穴居人程序员解释为什么复杂性是软件开发的敌人，形式诙谐，但建议是认真的。

**「社区讨论」** 多位评论者赞同其以简单和显式代码为先的主张，其中一人强调写代码时应考虑五年后接手的维护者，另一人认为这篇文章适合初级开发者阅读。不过也有评论者提出分歧：其见过的“意大利面代码”往往源于过多简单增量改动叠加，而非抽象或架构过多，说明“复杂性”的定义本身值得讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://isaacadjei.me/consumed/articles/the-grug-brained-developer">Consumed | The Grug Brained Developer | Isaac Adjei</a></li>

</ul>
</details>

**标签**: `#software complexity`, `#software engineering`, `#simplicity`, `#programming culture`, `#developer advice`

---