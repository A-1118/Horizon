---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> 从 28 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布格密码量子算法 Lean 4 形式化论文](#item-tech-news-1) ⭐️ 8.0/10
2. [同态加密下运行 Llama 3.1 8B，速度达每秒 1.7 个 token](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 格密码研究初步评估：理论量子攻击而非现实破解](#item-tech-news-3) ⭐️ 7.0/10
4. [usb2shell：插入 USB 设备即可在 Linux 上获取 root 权限](#item-tech-news-4) ⭐️ 7.0/10
5. [DoorDash 称 LLM 搜索成本降 98% 且精度不降](#item-tech-news-5) ⭐️ 7.0/10
6. [AI 写作削弱论文与设计文档的能力信号](#item-tech-news-6) ⭐️ 7.0/10
7. [Nvdriver：面向 Nvidia GPU 的净室开源 Rust 内核驱动](#item-tech-news-7) ⭐️ 7.0/10
8. [Netflix 详解 GlowNet：将低画质素材转为制作级 HDR](#item-tech-news-8) ⭐️ 7.0/10
9. [Roc 语言历经八年发布 0.1.0 版本](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 负责人再谈“为前沿 AI 定速”，社区质疑可行性](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布格密码量子算法 Lean 4 形式化论文](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

Hacker News 上出现一篇论文链接，题为《Galactic quasi-polynomial quantum algorithms for integral and module lattices》，托管在 anthropics/formal-math 仓库的 lattices 目录下。该仓库说明这是“四篇关于格的论文：Lean 4 形式化”的一部分。社区评论引用论文原文指出，这些算法是“galactic”的：运行时间界只是渐近的，对 ML-KEM 和 ML-DSA 的参数集并不实用。因此目前不能据此认为现有后量子加密参数已被实际攻破。

hackernews · Skrillor · 11月30日 23:00 · [社区讨论](https://news.ycombinator.com/item?id=50707904)

**「背景」** 该论文是 Anthropic 在 GitHub 的 formal-math 仓库中发布的四篇格（lattice）论文之一，这批论文同时附带 Lean 4 形式化。社区评论指出，论文中的算法属于“galactic”级别：其运行时间界是渐近的，对 ML-KEM 和 ML-DSA 的参数集并不实用。

**「实际影响」** 该结果针对的是模格问题（包括部分 Ring-LWE 与 Module-LWE 变体）的量子准多项式时间算法，但社区评论明确指出其运行时间界是渐近的，对 ML-KEM 和 ML-DSA 的实际参数集并不实用。因此，目前部署 ML-KEM/ML-DSA 的组织无需据此调整参数或迁移方案；其意义在于理论层面的密码分析进展，而非对现有后量子标准的现实攻击。

**「社区讨论」** 有评论者将此事与 2015 年 Karpathy 关于 RNN 生成“几乎能编译”的 LaTeX 作对比，感叹如今模型能产出 283 页的量子算法重要结果证明。另有评论列出同一批发布的其余论文链接，并有人引用论文自述强调其渐近性质、对 ML-KEM/ML-DSA 不具实用性；还有人提到相关讨论帖仍在进行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf">Contribute to anthropics/ formal - math development by creating an...</a></li>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic’s Findings on Lattice ... — CIRG</a></li>
<li><a href="https://clashreport.com/world/articles/anthropic-post-quantum-encryption-ml-kem-c1stqwmyp1">Anthropic Reportedly Set to Reveal Attack on ML - KEM Encryption...</a></li>

</ul>
</details>

**标签**: `#quantum algorithms`, `#lattice cryptography`, `#formal verification`, `#Lean 4`, `#post-quantum cryptography`

---

<a id="item-tech-news-2"></a>
### [同态加密下运行 Llama 3.1 8B，速度达每秒 1.7 个 token](https://bel.belfortlabs.com/) ⭐️ 8.0/10

一个名为 Belfort Labs 的项目声称，可在同态加密（HE）状态下对 Llama 3.1 8B 进行推理，生成速度约为每秒 1.7 个 token。该说法来自项目页面及其关联论文链接，目前属于项目方自述，尚未见到独立复现或第三方测量。项目方未在提供的材料中说明具体的加密方案、硬件配置与精度损失情况。

hackernews · solyin · 11月30日 22:27 · [社区讨论](https://news.ycombinator.com/item?id=50707490)

**「背景」** 同态加密允许在密文上直接进行计算，因此服务端无需解密即可对用户数据执行推理。Llama 3.1 8B 是 Meta 发布的开放权重模型，常被用作本地或自托管推理的基准。此次项目声称在该模型上实现加密推理，但所给材料未提供具体方法细节。

**「实际影响」** 若该速度可复现，意味着在云端对 8B 级开源模型做加密推理已进入可交互的可用区间，用户无需向服务方暴露明文输入。但评论指出，服务方仍能获知每条消息的长度，恶意提供方可能借此推断信息，因此部署方需要额外考虑填充或长度隐藏策略。

**「社区讨论」** 有评论者认为，同态加密此前多用于代数与数学类计算，将其用于 LLM 推理是应用范围的明显扩展；也有人质疑，在手机本地即可获得远高于此的性能时，加密云端 LLM 的实际价值何在。另有评论者指出，模型提供方仍能获知消息长度，恶意方可能利用长度编码信息，而统一填充长度又会带来过高的计算开销。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/meta-llama">meta- llama (Meta Llama )</a></li>

</ul>
</details>

**标签**: `#homomorphic encryption`, `#privacy-preserving ML`, `#LLM inference`, `#Llama 3.1`, `#secure cloud computing`

---

<a id="item-tech-news-3"></a>
### [Anthropic 格密码研究初步评估：理论量子攻击而非现实破解](https://cirg.org/statements/1/) ⭐️ 7.0/10

密码学事件审查组（CIRG）发布了对 Anthropic 格密码研究发现的初步评估。社区讨论将该结果定性为针对假想的更大参数后量子密码方案（如 ML-KEM 和 ML-DSA）的理论量子攻击，而非对现有系统的实际破解。评论指出，该攻击属于需要密码学相关量子计算机的“银河算法”，而这类计算机目前尚不存在。据评论引述，Anthropic 表示未发现对主流格密码系统经典攻击的改进，也未发现对非结构化格系统的量子攻击改进。

hackernews · nwcs · 11月30日 22:55 · [社区讨论](https://news.ycombinator.com/item?id=50707834)

**「背景」** Anthropic 的这项密码分析结果针对的是格密码中的两类格：结构化格与非结构化格。其中，被称为模格（module lattice）的一类结构化格正是 NIST 后量子密码标准的基础，ML-KEM 和 ML-DSA 均属此类。CIRG 的评估指出，该发现涉及的是这些方案在参数被大幅放大后的量子安全性，而非当前部署版本。

**「实际影响」** 对当前部署的 ML-KEM、ML-DSA 等方案而言，该结果不构成即时威胁，因为攻击依赖尚不存在的密码学相关量子计算机，且仅涉及假想的更大参数版本。评论同时指出，非结构化格系统未受影响，可作为替代选项。

**「社区讨论」** 有评论者认为这比最初传闻的严重程度要轻，并称“就‘破解’而言，本可能更糟”。另有评论者提出简单规则：如果消息只能在 Twitter 上找到，那它就不是真的，以此批评围绕该发现的恐慌传播。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic ’s Findings on Lattice Cryptography</a></li>
<li><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/">Relax, Anthropic Probably Didn’t Break Encryption. | WIRED</a></li>
<li><a href="https://coinmarketcap.com/academy/article/anthropic-ai-encryption-attack-bitcoin">Anthropic &#x27;s AI Encryption Attack Is Real... | CoinMarketCap</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#lattice cryptography`, `#quantum computing`, `#security`, `#cryptanalysis`

---

<a id="item-tech-news-4"></a>
### [usb2shell：插入 USB 设备即可在 Linux 上获取 root 权限](https://usb2shell.com/) ⭐️ 7.0/10

usb2shell 描述了一种物理接触攻击：攻击者插入特制的 USB 设备，利用 Linux SCSI 驱动漏洞获取 root 权限。据社区评论，该问题已在 Linux 内核 7.2.8 中修复，7.2.8 于 9 月 25 日发布。攻击在设备锁屏或无人登录时同样有效，但前提是攻击者能物理接触目标机器。

hackernews · matanyall · 11月30日 21:26 · [社区讨论](https://news.ycombinator.com/item?id=50706614)

**「背景」** 该攻击被编号为 CVE-2026-98232：恶意 USB 设备可让 Linux 内核以 root 权限执行攻击者指定的命令，无需登录、挂载或点击任何内容。社区评论指出，该问题已在 7.2.8 内核中修复，而 7.2.8 于 9 月 25 日发布；因此，只要使用仍在维护的发行版并定期更新，通常已包含修复。

**「影响与应对」** 使用受维护发行版并定期更新的用户很可能已获得修复；评论者称其机器运行 11 月 1 日发布的 7.2.15，已包含该补丁。若系统长期不更新，则需尽快升级内核以消除这一物理接触提权路径。

**「社区讨论」** 有评论者强调这不是普通的“橡皮鸭”式模拟键鼠攻击，而是对 SCSI 驱动的真正利用，一两分钟物理接触即可在几乎不被察觉的情况下取得 root。另有评论指出 Linux 文件系统通常默认磁盘可信，若自动挂载捡到的 U 盘可能引入同类风险；还有人认为 QubesOS 将 USB 设备隔离到一次性非特权虚拟机的模型能限制此类漏洞的影响范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In (CVE-2026-98232)</a></li>

</ul>
</details>

**标签**: `#security`, `#linux`, `#usb`, `#kernel`, `#exploit`

---

<a id="item-tech-news-5"></a>
### [DoorDash 称 LLM 搜索成本降 98% 且精度不降](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) ⭐️ 7.0/10

DoorDash 发布工程博客，称其通过缓存机制将 LLM 相关搜索成本削减了 98%，且未损失准确率。由于没有原文内容，具体缓存对象、实现方式和评估口径无法从现有材料核实。Hacker News 讨论中，有评论者指出标题容易让人误以为削减的是模型 API 调用成本，而实际被缓存的是 AI 搜索所调用的网页搜索 API 费用。

hackernews · ersinesen · 11月30日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50703563)

**「背景」** DoorDash 的这篇工程博客介绍的是其构建的“与供应商无关的搜索 grounding 层”，用于在 LLM 搜索流程中替换或统一外部搜索服务。据搜索结果摘要，该层在测试中将 LLM 搜索成本削减了 98%，同时保持准确率并提升控制力。社区讨论中有人指出，标题中的“LLM 成本”容易被理解为模型 API 调用费用，而实际被优化的是 AI 发起搜索时产生的网页搜索 API 费用。

**「影响」** 对构建检索增强搜索的团队而言，这一案例的关键在于缓存的是外部搜索 API 结果而非模型推理本身，因此成本收益取决于搜索调用在总开销中的占比。评论者还质疑准确率评估是否区分了“答错”和“无结果”，团队在复用该方案前应明确自己的评估口径。

**「社区讨论」** 有评论者认为标题夸大了范围，实际节省来自缓存 AI 发起的网页搜索费用，而非 LLM API 成本；另有评论者以自测数据指出，完整上下文回答正确率更高但错误也更多，并追问 DoorDash 的评估是否将错误答案与无答案分开统计。也有用户表示 DoorDash 搜索体验长期不佳，未察觉近期改善。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/">How DoorDash Reduced LLM Search Costs by 98 % Without Losing...</a></li>
<li><a href="https://dzen.ru/b/aw3lAr8fOVbz93ER">DoorDash удешевила поиск на 98 % без потери точности... | Дзен</a></li>

</ul>
</details>

**标签**: `#llm`, `#search`, `#cost-optimization`, `#caching`, `#engineering-case-study`

---

<a id="item-tech-news-6"></a>
### [AI 写作削弱论文与设计文档的能力信号](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 7.0/10

一篇博客文章认为，AI 生成写作已使论文和设计文档不再是判断作者能力的可靠信号。文章附带的讨论中，一位自称在计算机科学领域审稿约十年、今年担任两个顶级会议程序委员会成员的评论者称，在其阅读的约 30 份投稿中，拼写和语法错误几乎消失，但大量投稿变得难以理解；一位业界工程师则表示，过去清晰、有数据支撑的设计文档曾是晋升到高级工程师的标志，如今这类文档可被低成本生成，并在细究下迅速暴露问题。这些均为个人观察与观点，而非经过验证的测量结果。

hackernews · zdw · 11月30日 21:27 · [社区讨论](https://news.ycombinator.com/item?id=50706635)

**「背景」** 论文和设计文档长期被用作评估作者专业能力与思考深度的代理指标，招聘、晋升和同行评审都依赖这一信号。大语言模型使生成结构完整、语言流畅的长文本变得廉价，从而动摇了这一代理指标的前提：文本的完成度不再必然对应作者的理解程度。

**「实际影响」** 对审稿人和工程管理者而言，仅凭文档的清晰度与完整性已不足以判断作者能力，需要转向追问细节、要求现场解释或考察文档在质疑下的稳健性；评论中的业界工程师称自己已因此调整评估方式。对作者而言，这意味着需要以更高质量而非更多数量来体现能力。

**「讨论分歧」** 有评论者认为论文质量本就是相对的，门槛上移后学术界的合理回应是产出更高质量的成果，而非更多同质论文；也有人惋惜写作本身是深度学习的方式，若无法再以文字产出作为信号，识别真正的专家将变得更困难。另有评论直言，若内容由 AI 写成，就不能算作者所写。

**标签**: `#AI-generated content`, `#academic publishing`, `#peer review`, `#software engineering culture`, `#LLMs`

---

<a id="item-tech-news-7"></a>
### [Nvdriver：面向 Nvidia GPU 的净室开源 Rust 内核驱动](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

GitHub 上出现了一个名为 Nvdriver 的项目，定位为面向 Nvidia GPU 的净室（clean-room）、开源、Rust 编写的 Linux 内核驱动。目前公开信息仅有仓库链接和社区讨论，没有证据表明它已具备可用的功能覆盖、性能数据或广泛采用。项目在 Hacker News 上获得 849 分和 418 条评论，讨论集中在可行性、合法性与实际 GPU 支持范围上。

hackernews · rreyes1979 · 11月30日 12:24 · [社区讨论](https://news.ycombinator.com/item?id=50698903)

**「背景」** Nvidia 此前已发布官方开源内核模块 open-gpu-kernel-modules，支持 Linux 4.15 及以上内核，但该模块仍与专有内核模块共用同一套内核版本支持范围。社区讨论中有人据此追问：既然内核驱动已有官方开源版本，这个净室 Rust 驱动与它究竟有何区别，并认为剩余专有部分主要在用户态而非内核。

**「影响」** 对希望用开源驱动替代 Nvidia 专有内核模块的用户而言，该项目目前只是待验证的尝试，尚不能作为生产或日常使用的选项。有评论者指出，Nvidia 已发布官方开源内核模块 open-gpu-kernel-modules，剩余闭源部分主要在用户态，因此 Nvdriver 的实际差异与必要性仍需项目方说明。

**「社区讨论」** 有曾参与 AMD GPU 驱动开发的评论者质疑净室实现的可行性，称大量关键寄存器设置（微缓存使能、chicken bits、内存访问基数等）从未在厂商外部公开，错误配置往往只在长操作链后才暴露为崩溃。另有评论者认为前沿大模型擅长这类结果可完全衡量的“爬山”任务，并称其用智能体集群快速让 Rust 后端达到与现有实现的功能对等。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/NVIDIA/open-gpu-kernel-modules">GitHub - NVIDIA / open - gpu - kernel - modules : NVIDIA Linux open GPU ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50698903">Nvdriver is a clean-room, open - source Rust Linux kernel driver for...</a></li>

</ul>
</details>

**标签**: `#rust`, `#linux-kernel`, `#gpu-drivers`, `#nvidia`, `#open-source`

---

<a id="item-tech-news-8"></a>
### [Netflix 详解 GlowNet：将低画质素材转为制作级 HDR](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) ⭐️ 7.0/10

Netflix 技术博客介绍了 GlowNet，一个用机器学习把低保真度素材提升为制作级 HDR 视频的系统。文章将其定位为面向 Netflix 制作流程的技术方案，但未提供下载、试用入口或公开可用时间，因此目前属于已披露的工程能力而非对外发布的产品。

hackernews · mfrw · 11月30日 18:56 · [社区讨论](https://news.ycombinator.com/item?id=50704184)

**「背景」** Netflix 的 GlowNet 并非面向普通用户的下载工具，而是 Netflix Studios 内容工具库中的一项制作端能力。其官方用户指南称，它可将动态范围扩展最多 5 档，并把色域从 Rec.709 扩展到 ACES AP0，输出为场景参考的 ACES EXR 序列，训练流程也以 ACES 原生管线为基础。这解释了为何社区讨论中有人询问能否在 Netflix 制作之外使用 GlowNet 却找不到下载入口。

**「实际影响」** GlowNet 目前仅出现在 Netflix 的技术博客中，没有公开的下载、试用入口或 API，因此外部创作者和开发者暂时无法直接使用它处理自己的素材。社区评论中已有人询问能否在非 Netflix 制作环境中使用 GlowNet，但博客未给出相关途径。相比之下，Runway 的 Ruby 模型已作为可用的 SDR 转 HDR 工具向 Max 和 Enterprise 用户开放，支持将最长 30 秒的 SDR 片段转换为 16 位 EXR、ProRes 和 HEVC 格式的 BT.2020 HDR 视频。

**「社区讨论」** 有评论者询问能否在 Netflix 制作之外使用 GlowNet，并指出文中没有下载或测试链接；也有人提到 Runway 的 Ruby 已面向电影制作者提供类似能力。另有讨论关注这类增强会让所有内容趋于同质化，以及老片画质改善的实际需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://partnerhelp.netflixstudios.com/hc/en-us/articles/52223799452691-Content-Hub-Tool-Library-Glownet-User-Guide">Content Hub - Tool Library - Glownet User Guide – Netflix</a></li>
<li><a href="https://www.orcarouter.ai/blog/runway-ruby-hdr-launch">Runway Ruby Launches: SDR to 16-Bit HDR EXR, ProRes, HEVC</a></li>
<li><a href="https://apob.ai/blog/hdr-video-runway-ruby-workflow/">HDR Video After Runway Ruby : A Creator Workflow - APOB AI</a></li>

</ul>
</details>

**标签**: `#machine-learning`, `#video-processing`, `#HDR`, `#Netflix`, `#upscaling`

---

<a id="item-tech-news-9"></a>
### [Roc 语言历经八年发布 0.1.0 版本](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

Roc 是一种采用平台化架构的函数式编程语言，在开发八年后发布了首个带标签的 0.1.0 版本。作者在博文中介绍了这一发布，但现有材料未提供具体的功能清单、平台支持范围或安装方式。社区评论者报告了实际使用体验：一位用户称已使用 Roc 两年，认为编译速度快、热重载改善了开发体验、错误处理令人满意；另一位开发者表示，用 Roc 编写的剧本创作软件 Bliss Writer 运行稳定。

hackernews · DrDeadCrash · 11月30日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=50698834)

**「背景」** Roc 是一门以“fast, friendly, functional”为口号的函数式编程语言，采用基于平台的架构。作者在发布说明中明确表示，0.1 并不等于 1.0，语言的多项目标尚未全部实现，因此这次发布是首个带版本号的里程碑，而非成熟稳定版。

**「对使用者的影响」** 评论中提到的错误处理机制值得关注：错误值是由所有向上传播的错误组成的联合类型，因此开发者可以只处理想处理的错误，其余错误自动向上游传递，而不必像某些类型化语言那样处理全部错误或把不同类型映射为单一类型。不过 0.1.0 仍属早期版本，评论者也表示对用处于 infancy 阶段的语言编写 Web 服务器、GUI 应用等复杂软件的能力尚不确定，采用前需评估生态成熟度。

**「社区讨论」** 讨论整体偏正面：有用户称赞 Roc 的错误处理设计，也有开发者表示 Roc 让“朴素写法”也能得到较快的代码，从而不必为性能扭曲软件架构。另有评论者对在 AI 时代仍有人投入编程语言这类硬核技术表示敬意。同时，一位评论者坦言因不确定语言能支撑多复杂的软件而暂不尝试早期语言，并顺带提到 Odin 语言正在流行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rtfeldman.com/roc-0.1.0">Roc version 0 . 1 . 0 , eight years in the making</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#Roc`, `#functional programming`, `#error handling`, `#open source`

---

<a id="item-tech-news-10"></a>
### [Anthropic 负责人再谈“为前沿 AI 定速”，社区质疑可行性](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 6.0/10

Dario Amodei 发表《We Must Pace the Frontier, Part 2》，延续其关于为前沿 AI 发展“定速”的主张。该文在 Hacker News 引发大量讨论（422 分、863 条评论），但所给材料仅有标题和截断链接，无法核实文中具体提出的机制、时间表或承诺。因此目前只能确认这是一篇观点文章，而非已落地的技术或政策变更。

hackernews · denysvitali · 11月30日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=50699609)

**「背景」** 该文是 Anthropic CEO Dario Amodei 于 2026 年 11 月发表的《We Must Pace the Frontier》第二部分，延续其此前“放缓前沿模型能力提升节奏、但不等于暂停”的主张。据 Guardian 报道，2026 年 9 月 Amodei 已公开呼吁 AI 减速，OpenAI CEO Sam Altman 当时回应称认同“pacing the frontier”，并承诺同样引入具备员工级访问权限的独立评估者。

**「社区讨论」** 评论者普遍怀疑“定速”能否真正执行：kylecazar 指出过去宣布暂停后不久仍有新模型发布，认为竞争压力下没人会主动放慢；tensor 表示非 Anthropic、OpenAI 级别的实验室没有理由同意，并希望非美实验室继续加速。CoolestBeans 则反问究竟是谁在设定节奏，暗示头部公司本身掌握数据、算力和资本等约束资源。另有 nickandbro 引用外部说法称，若该主张成真，自研模型的小型 AI 创业公司将受重创。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://www.theguardian.com/technology/2026/sep/12/we-must-slow-the-pace-ceo-of-anthropic-calls-for-an-ai-slowdown">‘ We must slow the pace ’: CEO of Anthropic calls for an... | The Guardian</a></li>
<li><a href="https://www.lesswrong.com/posts/iWPDPWAPCGiSMiFA2/we-must-pace-the-frontier">We Must Pace The Frontier — LessWrong</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#frontier AI`, `#AI safety`, `#competition`, `#community debate`

---