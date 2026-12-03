---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 30 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [亚马逊发布首个开放权重模型 Ergo，1.1 万亿参数](#item-tech-news-1) ⭐️ 8.0/10
2. [WireGuard 邮件列表讨论后量子方案与 v2 设想](#item-tech-news-2) ⭐️ 7.0/10
3. [NSA 建议立即启动后量子密码迁移](#item-tech-news-3) ⭐️ 7.0/10
4. [评论文章呼吁 Anthropic 与 OpenAI 公开内部模型](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepMind 发布 CellGemma，瞄准癌症疗法发现](#item-tech-news-5) ⭐️ 7.0/10
6. [Subminute CI：把持续集成压进一分钟的工程实践](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenSSH 后量子密码支持文档：密钥交换与签名](#item-tech-news-7) ⭐️ 7.0/10
8. [Pryzmera：手写 GPU 曲面细分 PDF 查看器，宣称渲染比 Acrobat 快 1200 倍](#item-tech-news-8) ⭐️ 7.0/10
9. [Truss：面向智能体编写软件的新编程语言提案](#item-tech-news-9) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [亚马逊发布首个开放权重模型 Ergo，1.1 万亿参数](https://www.solidot.org/story?sid=86048) ⭐️ 8.0/10

亚马逊发布了其首个开放权重模型 Ergo，拥有 1.1 万亿个参数，面向长时程智能体任务设计。该模型针对亚马逊自研 Trainium3 芯片和 Amazon Bedrock 做了深度优化，在 Trainium3 上通过 Bedrock 运行时每秒可输出逾 400 个 token；另有一个加速模式（turbo mode），输出速度可提升至每秒 2000 至 2200 个 token。其许可证禁止为绕过拒绝响应机制而修改模型权重，因此开放程度受到限制。上述性能数字来自亚马逊方面，尚无独立评测或架构细节公布。

rss · Solidot · 12月2日 07:13

**「背景」** Ergo 采用混合专家（MoE）架构，每个 token 激活约 550 亿参数，总参数量为 1.1 万亿，面向编程与长时程智能体任务。亚马逊称其在美国开放权重模型中于所报告的七项编程基准上排名第一，并在真实业务任务上进行了测试，但这些性能说法来自厂商，尚无独立评测验证。

**「影响与限制」** 对希望自行部署或微调模型的开发者而言，Ergo 的权重虽可获取，但许可证禁止通过修改权重绕过拒绝机制，这会限制安全对齐相关的二次开发。其宣称的高吞吐依赖 Trainium3 与 Bedrock 的组合，意味着在 AWS 之外的环境能否获得同等性能尚不明确。AWS 芯片业务副总裁 Ron Diamant 表示 Ergo 可与 Anthropic 的 Claude 或 OpenAI 的 GPT 互补，部分用例可选 Claude，若需缩短单次任务耗时并降低成本则可用 Ergo。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model">Amazon Announces Ergo , a 1 . 1 Trillion Parameter Open Model</a></li>
<li><a href="https://forklog.com/en/amazon-unveils-ergo-a-1-1-trillion-parameter-open-weight-ai-model/">Amazon unveils Ergo , a 1 . 1 trillion - parameter open - weight AI model</a></li>
<li><a href="https://decrypt.co/384382/amazon-unveils-ergo-massive-open-ai-model-agentic-coding">Amazon Unveils Ergo , a Massive Open AI Model for Agentic... - Decrypt</a></li>

</ul>
</details>

**标签**: `#开放权重模型`, `#亚马逊`, `#AI 智能体`, `#AI 芯片`, `#模型许可`

---

<a id="item-tech-news-2"></a>
### [WireGuard 邮件列表讨论后量子方案与 v2 设想](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) ⭐️ 7.0/10

WireGuard 邮件列表出现一封由项目作者 Jason Donenfeld 撰写的帖子，讨论后量子 WireGuard、可能的 WireGuard v2 以及其他话题。该帖在 Hacker News 上获得 337 分和 75 条评论，但现有材料只有标题和评论，没有帖子正文，因此无法确认具体提出了哪些技术方案、是否已有代码或时间表。评论者主要围绕现有预共享密钥选项和 VPN 服务商的抗量子实践展开讨论。

hackernews · cpach · 12月2日 21:26 · [社区讨论](https://news.ycombinator.com/item?id=50736464)

**「背景」** WireGuard 是一种开源加密 VPN 协议，设计目标是比 IPsec 和 OpenVPN 更轻量、性能更好。其预共享密钥（PSK）选项是在常规密钥交换之外额外加入的一层对称密钥，社区评论中有人正是依靠它来加固暴露在公网上的 WireGuard 端口。

**「对用户与开发者的影响」** 对普通用户而言，后量子 WireGuard 的落地目前主要取决于 VPN 服务商是否在客户端启用后量子密钥交换，而非协议本身已默认具备该能力。IVPN 表示其应用已默认使用后量子密钥交换的 WireGuard，IPVanish 的 App Store 说明则显示后量子增强仅覆盖 iOS 上的 WireGuard，尚未提及其他平台。因此，依赖自建 WireGuard 的用户若关注量子威胁，仍需自行评估预共享密钥等现有选项，并等待协议层面的具体方案公布。

**「社区讨论」** 有评论者表示自己一直启用 WireGuard 的预共享密钥选项，认为这让暴露在公网的 WireGuard 端口比开放的 SSH 端口更安全。IVPN 员工 burnaway 则贴出该公司早前完成的抗量子相关工作，称正在修订改进，以回应帖中“已有部分 VPN 提供商在做”的说法；另有评论者希望 Tailscale 跟进。多位评论者对 Donenfeld 继续维护项目表示肯定，但这些属于态度表达，不构成对技术方案的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/WireGuard">WireGuard - Wikipedia</a></li>
<li><a href="https://www.ivpn.net/">VPN for Privacy &amp; Security | IVPN | Resist Online Surveillance</a></li>
<li><a href="https://www.techradar.com/vpn/vpn-services/ipvanish-quietly-brings-quantum-resistant-wireguard-to-iphone-and-ipad-heres-all-we-know">IPVanish quietly brings quantum - resistant WireGuard to... | TechRadar</a></li>

</ul>
</details>

**标签**: `#wireguard`, `#post-quantum-cryptography`, `#networking`, `#vpn`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [NSA 建议立即启动后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 7.0/10

美国国家安全局（NSA）发布新闻稿，建议各组织现在就着手向后量子密码（PQC）迁移，以保护国家安全相关系统。该新闻稿未提供具体技术细节，也未宣布现有 RSA/ECDSA 等算法已被攻破；其给出的主要理由是“对手已在收集加密信息，待能力具备后再解密”。NSA 同时推广的“商业国家安全算法套件 2”（CNSA 2）对国家安全系统具有强制性。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景」** NSA 此前已通过 CNSA 2.0（Commercial National Security Algorithm Suite 2.0）为国家安全系统制定后量子迁移路线，计划到 2035 年淘汰 RSA、Diffie-Hellman 以及 ECDH/ECDSA 等算法，届时 CNSA 2.0 要求正式生效。此次新闻稿是在该既有时间表基础上，面向更广泛组织发出的“立即开始迁移”建议。

**「对迁移节奏的影响」** NSA 的表述是“立即开始过渡”，而非宣布现有算法已被攻破；社区评论指出，其语言是“transition”和“must prioritize implementation”，并未要求“立即停止”使用非 PQC 算法。对运营方而言，这意味着迁移时间表可能提前，尤其是企业服务提供商；但具体截止日期仍需参照各自适用的国家指引，例如英国 NCSC 的分阶段路线图以 2035 年为完成节点，并设有 2028 年和 2031 年的中期里程碑。

**「社区讨论」** 评论者指出，NSA 的措辞是“迁移”和“必须优先实施”，而非“必须立即停止”使用非 PQC 算法，因此不应理解为 RSA/ECDSA 已被破解的警报。有评论引用同日另一份新闻稿称，NSA 评估近期“SI”进展并不构成对现有密码的即时广泛威胁；还有人对比称英国 NCSC 的表述明显更缓和，要求按既定时间表在 2031 年 1 月 1 日前完成最高优先级事项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://postquantum.com/quantum-policy/nsa-cnsa-2-0-pqc/">NSA Unveils CNSA 2 . 0 Post - Quantum Algorithm Suite</a></li>
<li><a href="https://www.linkedin.com/pulse/tracking-progress-toward-post-quantum-cryptography-digicert-inc--uorpc">Tracking the progress toward post - quantum cryptography</a></li>
<li><a href="https://www.ncsc.gov.uk/guidance/pqc-migration-timelines">Timelines for migration to post - quantum cryptography | National ...</a></li>
<li><a href="https://www.servnetuk.com/insights/post-quantum-cryptography-ncsc-roadmap-uk-2026">Post - quantum cryptography : the NCSC 2035 roadmap... | Servnet UK</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security policy`, `#NSA`, `#encryption migration`, `#cybersecurity`

---

<a id="item-tech-news-4"></a>
### [评论文章呼吁 Anthropic 与 OpenAI 公开内部模型](https://www.dwarkesh.com/p/no-internal-external-gap) ⭐️ 7.0/10

Dwarkesh Patel 的评论文章主张，Anthropic 和 OpenAI 应公开其未对外发布的内部模型，而不是只发布经过筛选的对外版本。文章的核心论点是：模型构建者与外部社会之间存在不断扩大的能力与权力不对称，内部模型与公开模型之间的差距本身就是问题。该文属于观点论证，并未披露新的技术事实或可验证的发布计划。

hackernews · jekude · 12月2日 20:28 · [社区讨论](https://news.ycombinator.com/item?id=50735572)

**「背景」** Dwarkesh Patel 的这篇文章是对 Dario Amodei 新近发表的“节奏”一文提出的修正建议：Patel 主张，Anthropic 在让付费用户使用 Model 5 至少 14 天之前，不应允许 Model 5 参与构建其继任模型。文章的核心担忧是，随着递归自我改进（RSI）推进，前沿实验室内部使用的模型与对外部署的模型之间能力差距会默认扩大。

**「社区讨论」** Hacker News 评论者大体认同权力不对称是被低估的风险，但对如何应对分歧明显：有人主张公开最强模型，认为行业反复夸大风险、扣留并不危险的模型；也有人反对强监管，更希望公开架构细节而非权重，以便外部评估和复现。另有评论提出跨实验室联动暂停机制，但被质疑“递归自我改进（RSI）”等关键概念界定不清。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dwarkesh.com/p/no-internal-external-gap">Anthropic &amp; OpenAI should release their secret internal models</a></li>
<li><a href="https://aiweekly.co/alerts/patel-urges-14-day-public-release-before-model-5-powers-ai-rd">Patel Urges 14-Day Public Release Before Model 5 Powers AI R&amp;D</a></li>
<li><a href="https://podcastrex.com/shows/dwarkesh-podcast/anthropic-openai-should-release-their-secret-internal-models">Anthropic &amp; OpenAI should release their secret internal models</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#open models`, `#AI safety`, `#frontier labs`, `#community discussion`

---

<a id="item-tech-news-5"></a>
### [DeepMind 发布 CellGemma，瞄准癌症疗法发现](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind 发布了 CellGemma，这是一个基于 Gemma 构建、用于加速新癌症疗法发现的领域专用模型。该条目来自 Hacker News，发布时间为 2026 年 12 月 2 日，目前没有可用的官方页面正文，因此模型的具体版本、参数规模、开放方式与适用范围均无法从现有材料确认。社区讨论中有人引用论文指出，部分对比模型未能超过均值基线，而 CellGemma 的上下文窗口内包含不同情境下的平均表达信息，这使它的比较优势受到质疑。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「背景」** CellGemma 是 Google DeepMind 基于 Gemma 架构构建的开放生物基础模型，目标是预测人体细胞对化学、细胞因子、基因和临床等多种扰动的反应，以辅助癌症研究。据 Google 介绍，它基于 Gemma 4 E4B 架构，定位为轻量级模型，不依赖昂贵的云计算集群处理重负载。Hacker News 上的讨论则围绕其论文的基线比较展开，有读者指出部分对比模型未能超过均值基线，且 CellGemma 在上下文窗口内直接提供了不同情境下的平均表达信息。

**「影响与局限」** 对从事 AI for biology 的研究者而言，这一发布的主要价值在于提供了一个可讨论的领域模型基线，但社区对评估方法的质疑意味着其性能声明尚需独立验证。有评论者认为，此类模型当前更实际的用途是判断实验所观察到的是已知生物学现象，还是配体或扰动剂作用于已知通路，而非直接预测疗效。

**「社区讨论」** LarsDu88 称读过论文后指出两点：许多对比模型未能超过均值偏移基线；CellGemma 在上下文窗口内提供了不同情境下的平均表达，因此只需超过均值基线，而部分对比模型并未获得这一输入。brunohaid 则对这类高层建模方法持怀疑态度，认为对细胞内部机制的认识仍然不足；awongh 以非专业视角质疑在如此高层的 token 预测能否奏效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>

</ul>
</details>

**标签**: `#AI for biology`, `#LLMs`, `#drug discovery`, `#DeepMind`, `#model evaluation`

---

<a id="item-tech-news-6"></a>
### [Subminute CI：把持续集成压进一分钟的工程实践](https://engineering.moab.com/posts/subminute-ci/) ⭐️ 7.0/10

Moab 工程博客发布了一篇关于构建“亚分钟级”CI 流水线的实践文章，讨论如何把持续集成从常见的数分钟缩短到一分钟以内。文章围绕缓存、构建系统和测试基础设施等环节展开，属于工程经验分享而非产品发布，因此其中提到的具体数字和效果应视为作者自述，而非独立验证的基准结果。由于原文内容未随条目提供，本文只能依据标题、摘要和社区讨论概括其主题，无法复述具体实现细节。

hackernews · tamentis · 12月2日 17:54 · [社区讨论](https://news.ycombinator.com/item?id=50732761)

**「背景」** 持续集成（CI）通常指代码提交后自动执行构建与测试的流水线，其耗时直接影响开发者的反馈循环。本文是 Moab 工程博客的一篇实践文章，讨论如何把 CI 流水线压缩到一分钟以内，并涉及缓存与自托管测试基础设施等取舍。

**「实际影响」** 对希望缩短反馈时间的团队而言，这篇文章的价值在于把“亚分钟 CI”拆解为可操作的工程问题，而不是提供一个开箱即用的方案。评论区提到的实践也提示了落地时的取舍：有开发者因 GitHub Actions 成本过高，改用一台 22 核 44 线程的旧工作站本地跑约 7.5 万个 pytest 测试；也有人指出，在无法信任所有触发 CI 的代码时，缓存很容易被污染，且缓存方案通常无法记录是哪种硬件构建了哪份产物。

**「社区讨论」** 有评论者质疑用中位数衡量 CI 耗时是否合理，认为如果 40% 的运行要花一小时，中位数再低也不能说明流水线健康。另有开发者建议用 git trailer 标记已完成的重复工作，以避免重复执行；还有人推介自己正在开发的 CI 分析工具 pipescan，目前处于 beta 阶段，仅支持 GitHub Actions。

**标签**: `#continuous-integration`, `#software-engineering`, `#build-systems`, `#caching`, `#developer-productivity`

---

<a id="item-tech-news-7"></a>
### [OpenSSH 后量子密码支持文档：密钥交换与签名](https://www.openssh.org/pq.html) ⭐️ 7.0/10

OpenSSH 项目在其官网发布了后量子密码（PQ）文档页面，说明 OpenSSH 对后量子密钥交换和后量子签名的支持情况。该页面是参考性文档，而非新版本发布公告，因此具体支持哪些算法、从哪个版本开始可用，需以页面内容为准。Hacker News 上的讨论显示，实际使用中已出现版本兼容问题：有用户称 macOS 27 自带的 OpenSSH\_10.5p1 可生成 mldsa44-ed25519 密钥，但无法与运行 OpenSSH 10.6 的服务器配合使用，而在本机安装 10.6 并重新生成同一密钥后则工作正常。

hackernews · pmontra · 12月2日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50734745)

**「背景」** OpenSSH 的抗量子密钥协商并非新功能：据其官方页面，它已支持多年，并自 2022 年发布的 OpenSSH 9.0 起成为默认配置，主要用于防范“先存储、后解密”的攻击。相比之下，抗量子签名算法仍被列为未来计划，这也解释了为何当前讨论集中在密钥交换与签名支持的边界上。

**「影响」** 对运维和开发者而言，部署后量子 SSH 密钥时客户端与服务端的 OpenSSH 版本差异可能直接导致认证失败，因此升级前应确认两端版本与所支持的算法一致，并保留可回退的传统密钥。

**「社区讨论」** 评论者 djhworld 报告了上述 macOS 与服务器版本不匹配的问题，并希望 Apple 更新到 10.6；chasil 则提到在 VAX/VMS 旧系统上使用 Tinyssh，但其终端模拟器不支持 NTRU Prime，且 Tinyssh 并未实现 Kyber/Dilithium 类后量子算法。另有评论对量子计算机何时真正可用表示怀疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH : Post - Quantum Cryptography</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#OpenSSH`, `#SSH`, `#security`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Pryzmera：手写 GPU 曲面细分 PDF 查看器，宣称渲染比 Acrobat 快 1200 倍](https://pryzmera.com/) ⭐️ 7.0/10

开发者 RedMindZ 在 Hacker News 发布 Pryzmera，一个为渲染 CAD 生成、含数百万矢量路径的 PDF 而手写的 GPU 曲面细分查看器，历经 5 年多、3 种语言、3 个迭代版本。其流程是逐页解释文档，并行生成裁剪与细分任务，由自研细分器产出初始几何，再合并优化为以彩色/纹理三角形为主的静态 GPU 表示，因此平移、缩放、旋转时帧率几乎不变，每页通常只需 3-4 次绘制调用。作者在 GTX1080/i7-5820k 上自测称，相比 Adobe Acrobat 加载快约 2-10 倍、渲染快约 1200-5700 倍、文本搜索快约 100 倍；这些数字均为作者自报，未经独立验证，且未说明测试文件与 Acrobat 版本等条件。

hackernews · RedMindZ · 12月2日 15:27 · [社区讨论](https://news.ycombinator.com/item?id=50730306)

**「背景」** Pryzmera 针对的是 CAD 软件生成、包含数百万条矢量路径的 PDF：这类文件在常规查看器中往往只能以每秒几帧的速度显示。作者从 2021 年起为此开发，历经 5 年、用 3 种语言重写了 3 个版本，最终采用手写 GPU 曲面细分方案，把页面几何转换为静态的三角形表示，使平移、缩放和旋转时的帧率基本保持稳定。

**「实际影响」** 对需要查看路径密集 CAD PDF 的用户，Pryzmera 提供了一条以预计算静态几何换取稳定交互帧率的路径，但作者未公布 PDF 规范符合性测试结果或回归测试套件，因此用它替代通用查看器前应先用关键文件核对渲染完整性。评论者 maxloh 指出，若某些内容静默渲染失败，可能数月后才被发现，而单一维护者的渲染器也带来持续维护风险。

**「社区讨论」** 评论者 maxloh 质疑其符合性与回归测试覆盖多少真实 PDF 测试集，认为对查看器而言保真度比速度更重要，并担忧单人维护的风险；angry\_octet 表示如今更关心安全解析与渲染，以及 Acrobat 之外的签名验证；herf 则指出字符间距（字距）看起来比多数查看器粗糙。也有 fnordsensei 称赞这是“遇到问题就自己写解决方案”的典型黑客文化案例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pryzmera.com/">Pryzmera - View Massive PDFs, Effortlessly</a></li>
<li><a href="https://shortsingh.com/article/pryzmera-new-pdf-viewer-claims-rendering-far-faster-than-acrobat-for-cad-files">Pryzmera: New PDF Viewer Claims Rendering Far Faster Than ...</a></li>

</ul>
</details>

**标签**: `#pdf-rendering`, `#gpu-tessellation`, `#show-hn`, `#graphics`, `#developer-tools`

---

<a id="item-tech-news-9"></a>
### [Truss：面向智能体编写软件的新编程语言提案](https://github.com/finiteloop/truss) ⭐️ 6.0/10

GitHub 项目 Truss 提出一种面向 AI 智能体编写可验证软件的编程语言，核心思路是通过契约（contracts）描述输入、输出、前置与后置条件，再由证明检查器验证其逻辑一致性，并要求实现符合契约。该项目目前仅为提案，没有展示基准测试、采用情况或实测结果。Hacker News 讨论对其价值存在分歧，焦点在于现有模型均未在 Truss 上训练过。

hackernews · sram1337 · 12月2日 18:51 · [社区讨论](https://news.ycombinator.com/item?id=50733838)

**「背景」** Truss 是一个面向 AI 智能体编写软件的系统编程语言原型，其核心机制是让函数声明返回值、可修改的状态以及调用方必须满足的前提条件，并在构建阶段检查这些承诺；提供方实现公开契约后，调用方可依赖其已检查的保证，而无需依赖提供方的私有代码。这一设计属于契约式编程与形式化验证的范畴，但项目页面目前主要将其与 Rust 作对比，尚未给出基准测试或采用结果。

**「实际影响」** 对考虑采用该语言的开发者而言，最直接的障碍是模型熟悉度：评论者 grahamlee 表示自己尝试过编写面向智能体的语言并做了测量，结论是现有模型在 Ada、Eiffel、Java 等已有契约设计语言上表现更好，甚至配合语法约束输出也更有效。因此短期内更现实的做法可能是在现有语言上叠加契约与验证机制，而非引入全新语法。

**「社区讨论」** 多位评论者质疑新语言缺乏训练数据：alexanderabakah 认为仅靠提示无法让模型高效使用一门语言，必须用大量该语言代码训练，并建议在现有语言上增加契约与验证方法。abeppu 则指出项目页未说明为何需要新语言，也未与 F\*、Dafny、Idris、Verus、CakeML 等已有验证系统比较。另有评论者 thesecretsquad 提出对契约与实现验证流程的理解性问题，sureglymop 则提到 truss 曾是一个类似 strace 的工具名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/finiteloop/truss">GitHub - finiteloop/truss: Truss is a programming language ...</a></li>
<li><a href="https://github.com/finiteloop/truss/tree/main/docs/language">truss/docs/language at main · finiteloop/truss · GitHub</a></li>
<li><a href="https://hotrepo.ai/finiteloop/truss">finiteloop/truss: Programming language for agent-written ...</a></li>

</ul>
</details>

**标签**: `#programming-languages`, `#formal-verification`, `#ai-agents`, `#design-by-contract`, `#llm-code-generation`

---