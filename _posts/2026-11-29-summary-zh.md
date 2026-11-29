---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 14 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [为何无法以 1 欧元出售邮箱：合规成本解析](#item-tech-news-1) ⭐️ 7.0/10
2. [论文称可一次性在视觉语言模型中植入后门](#item-tech-news-2) ⭐️ 7.0/10
3. [ExpressVPN 报告近 20 亿条凭据暴露于公开数据库](#item-tech-news-3) ⭐️ 7.0/10
4. [Borland DOS 编译器从其自身二进制重建](#item-tech-news-4) ⭐️ 7.0/10
5. [故障切换要常用，才能真管用](#item-tech-news-5) ⭐️ 7.0/10
6. [论文用模运算把 FP64 矩阵乘法拆成低精度运算](#item-tech-news-6) ⭐️ 7.0/10
7. [天文学家分析 GRAIL 数据发现四条月球地下隧道候选证据](#item-tech-news-7) ⭐️ 7.0/10
8. [四起联邦案件追踪近 9.74 亿美元英伟达芯片流向中国](#item-tech-news-8) ⭐️ 6.0/10
9. [Google Antigravity 自定义代理模式被指每 token 消耗四倍配额](#item-tech-news-9) ⭐️ 6.0/10
10. [作者指控 Nvidia 传播盗版书籍并与 Adobe 共享](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [为何无法以 1 欧元出售邮箱：合规成本解析](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 7.0/10

作者以第一人称解释，监管合规成本使以 1 欧元价格出售电子邮件收件箱在商业上不可行。文中具体涉及 NIS2、德国 TKÜV 监控义务以及电子废弃物登记等规则，并说明这些义务如何落到小型托管服务商身上。文章属于作者对法规适用范围的个人分析与解读，并非监管机构的裁定或已生效的新规。

hackernews · amaccuish · 11月29日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=50690685)

**「背景」** NIS2 是欧盟针对关键和重要实体（包括云服务、数据中心和托管服务商）的网络安全指令，要求相关企业完成注册、报告安全事件并满足一系列合规义务。作者在文中指出，按 NIS2 的规定，企业通常只需面对其设立所在国的监管机构，但云服务商、数据中心和托管公司（如作者运营的 Magic Pages）恰好被纳入这一范围。评论者补充了德国的具体规定：根据 TKÜV（电信监控技术实施条例），账户数达到 1 万个时须购置 SINA Box 等设备以向警方和安全部门提供受控访问，低于该门槛则需按请求人工配合。

**「社区讨论」** 有评论者提醒，作者对“公开提供电子通信服务提供商”这一法律定义的解读未必准确，建议咨询律师，并指出邮件可能只是博客的附属功能而非主要服务。另有评论补充德国实操细节：账户数达到 1 万时须购置 SINA Box 以满足 TKÜV 的合法监听要求，低于该门槛则需按请求人工配合。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/">Why I can&#x27;t sell you a €1 email inbox | Jannis Fedoruk-Betschki</a></li>

</ul>
</details>

**标签**: `#email`, `#regulation`, `#compliance`, `#hosting`, `#small-business`

---

<a id="item-tech-news-2"></a>
### [论文称可一次性在视觉语言模型中植入后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

一篇 arXiv 论文（编号 2611.27425）提出名为 TrojanMaxxing 的“权重空间编程”方法，声称能一次性向视觉语言模型（VLM）植入后门，使其在遇到特定输入时输出攻击者预设的结果。该成果目前仅为论文层面的主张，尚无独立复现或实测数据佐证。由于来源未提供摘要正文，方法的具体条件、适用范围与成功率均不明确。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「背景」** “权重空间编程”把神经网络的权重当作可读写的程序：直接读取权重以理解网络计算的内容，并直接编辑权重来改变其行为，而不是完全交给优化器训练。arXiv 上近期已有工作探讨大语言模型能否检查并改写另一个网络的参数（arXiv:2611.27920）。本次论文把这一思路用于视觉语言模型，声称能以一次性（one-shot）方式植入后门。

**「影响」** 若该方法成立，模型分发环节的信任问题将更突出：使用方难以仅凭来源判断权重是否被植入触发行为，需要把模型权重当作不可信代码对待并加强检测。评论者 meindnoch 也主张，不应在无法信任的环境里运行来路不明的模型。

**「社区讨论」** 评论者对“后门”的定义存在分歧：jameshart 认为这更像操纵模型误处理特定输入，而非传统后门，且商品化 VLM 本就不应信任攻击者可控的输入。zodwick 则担忧高水平行为者可在极低触发概率下植入类似 Stuxnet 的 Trojan 行为，并呼吁尽快发展检测手段；tripdout 质疑人类无法理解权重、LLM 却能理解这一前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27920">[2611.27920] Autonomous Parameter Surgery: How LLMs Implant...</a></li>
<li><a href="https://rikiyat.github.io/blog/weight-space-programming/">Sparks of Weight - Space Programming : LLMs can natively read...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#vision-language models`, `#backdoors`, `#model supply chain`, `#open source AI`

---

<a id="item-tech-news-3"></a>
### [ExpressVPN 报告近 20 亿条凭据暴露于公开数据库](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN 研究团队报告称，一个可公开访问的数据库暴露了近 20 亿条凭据。该报告由厂商研究团队发布，目前尚无法从所给材料中独立核实这一数字，也未说明数据的具体来源、时间范围和受影响对象。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**「背景」** ExpressVPN 的研究称，安全研究员 Jeremiah Fowler 发现了一个未设访问保护的公开数据库，其中包含近 20 亿条凭据，涉及密码、会话令牌、Cookie 和邮箱登录信息。Cybernews 的报道进一步指出，该数据库汇集了多起数据泄露事件的数据，以明文形式存放在 8,471 个文件夹中。目前尚不清楚该数据库的归属方，ExpressVPN 认为它可能是非法交易市场的一部分，也可能是已停用但未妥善保护的合法研究数据库。

**「社区讨论」** 有评论者询问该数据集是否已被或可以被 Have I Been Pwned（HIBP）收录，另有人关心如何将其导入自己的数据库。还有评论者质疑其中有多少凭据是唯一的，并指出若按约 60 亿互联网用户估算，这一规模可能覆盖三成以上用户；这些均为社区推测，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>
<li><a href="https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/">2 billion passwords are exposed, and multiple malware strains ...</a></li>

</ul>
</details>

**标签**: `#security`, `#data breach`, `#credentials`, `#privacy`

---

<a id="item-tech-news-4"></a>
### [Borland DOS 编译器从其自身二进制重建](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

GitHub 项目 borland-reborn 尝试从 Borland DOS 编译器自身的二进制文件出发，重建这些编译器。该项目在 Hacker News 上引发讨论，评论者补充了 Turbo Pascal 3.01A for DOS、Turbo Pascal 3 for CP/M Z80 的带注释反汇编，以及 Turbo Pascal 6 的 TURBO.EXE（IDE 与编译器）反汇编/泄露版本。目前可确认的是仓库与相关反汇编资源的存在，重建成果的完整程度与可用性尚无法从现有材料核实。

hackernews · frostbyte7 · 11月29日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50687448)

**「背景」** Borland 的 Turbo Pascal 由 Anders Hejlsberg 最初开发，以编译速度极快著称；Turbo Pascal 与后来的 Turbo C 一起，使 Borland 成为 PC 开发工具领域的重要厂商。Turbo Assembler 于 1988 年发布，可与 Turbo Pascal、Turbo C、Turbo C++ 等 Borland 语言产品配合使用。这些工具长期以二进制形式分发，原始源码并未公开，因此从二进制重建编译器需要逆向工程手段。

**「实际影响」** 对使用这些编译器编译出的二进制进行逆向或反编译的项目而言，重建后的编译器源码可作为对照参考；评论者 noahbp 表示这对其类似工作有帮助，并提到自己在做针对 MSVC 编译产物的 c2scope 项目。

**「社区讨论」** 有评论者质疑此类源码的实际用途，认为在 AI 之前它只比原始反编译输出略好，并贴出一段反编译代码作为示例；也有人回忆 1994 年在 286 上用这些编译器写 C++ 课程作业的经历。另有评论者分享了受 Turbo Pascal/Basic 编辑器启发的网页编辑器项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Turbo_Pascal">Turbo Pascal - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Turbo_Assembler">Turbo Assembler - Wikipedia</a></li>

</ul>
</details>

**标签**: `#reverse-engineering`, `#compilers`, `#retrocomputing`, `#DOS`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [故障切换要常用，才能真管用](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

这篇运维导向的文章主张，故障切换机制应当被例行演练，让恢复成为一条持续被测试的路径，而不是只在紧急时才启用的未验证流程。文章没有给出具体产品、版本或实测数据，属于经验性工程建议，而非发布或基准结果。

hackernews · madflojo · 11月29日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50689816)

**「背景」** 高可用系统通常依赖主备切换或集群重选来维持服务，但这条恢复路径若长期不触发，其正确性和耗时都缺乏验证。文章把这一常见隐患作为出发点，强调演练频率本身就是可靠性的一部分。

**「实践影响」** 对运维团队而言，这意味着应把故障切换纳入日常维护和发布流程，例如在打补丁时顺带做滚动重启，从而在真实故障前确认切换可用。评论者提到，信任高可用之后，可以放心把服务器或服务下线维护，并保留“随时能起一台新服务器”的兜底方案。

**「社区讨论」** 有评论者表示自己已在集群中做滚动重启，并偶尔模拟断电来验证切换；romanhn 提到在 PagerDuty 期间定期开展 Failure Fridays，受控地对某个子系统注入延迟、断连和可用区故障。dangoodmanUT 指出 FoundationDB 的设计哲学是只保留恢复路径、没有“正常”与“恢复”两套重配置，因此恢复路径被持续测试；pizzafeelsright 则用“敢不敢拔 RAID 盘”来检验团队对冗余的信心。

**标签**: `#reliability-engineering`, `#high-availability`, `#chaos-engineering`, `#distributed-systems`, `#operations`

---

<a id="item-tech-news-6"></a>
### [论文用模运算把 FP64 矩阵乘法拆成低精度运算](https://arxiv.org/abs/2609.37693) ⭐️ 7.0/10

一篇 arXiv 论文提出用组合优化方法，把单次高精度 FP64 矩阵乘法分解为多次低精度运算，再借助模运算（中国剩余定理）精确重组结果。该思路针对的是 AI 优化 GPU 在 FP4、FP6、FP8、INT8 等低精度上很快、在科学计算所需的 FP64 上却很弱这一落差。目前仅有标题、摘要级概述和部分评论，缺少完整论文细节、基准测试与同行验证，arXiv 编号也显得异常，因此实际效果尚不确定。

hackernews · peter\_d\_sherman · 11月29日 06:58 · [社区讨论](https://news.ycombinator.com/item?id=50685643)

**「背景」** 该论文的核心思路是把一次高精度矩阵乘法拆成多次低精度运算，再用模算术（中国剩余定理）把结果精确重组。这一数学工具本身是经典数论方法，并非新发明；其新意在于把它用于弥合 AI 优化 GPU 与科学计算需求之间的精度落差。

**「潜在影响」** 若该方法成立，科学计算用户可能不必依赖硬件 FP64 单元，而能在低精度算力更强的 GPU 上以多次低精度运算换取高精度结果；代价是运算次数和重组开销增加，精度与特殊值处理是否正确仍需验证。评论者 adrian\_b 称，现代 NVIDIA GPU 的 FP64:FP32 吞吐比为 1:64，用 FP32 软件实现 FP64 运算在正确处理指数范围和特殊值时可达硬件约 4 倍速度，但这只是个人说法，未经论文或独立测试确认。

**「社区讨论」** 评论者 lucamark 概括称，论文用中国剩余定理把 FP64 矩阵乘法拆成多个低精度小乘法再精确重组；saagarjha 则质疑论文似乎以最少 GEMM 次数为目标，而非按目标精度下最快的 GEMM 来归一化，不理解为何要关心 GEMM 数量更少。另有 nukanse 提出用 AI 搜索更高效的神经元替代函数，与论文主题关联较弱。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cut-the-knot.org/blue/Euler.shtml">Euler Function and Theorem</a></li>

</ul>
</details>

**标签**: `#numerical-precision`, `#gpu-computing`, `#scientific-computing`, `#matrix-multiplication`, `#hardware-acceleration`

---

<a id="item-tech-news-7"></a>
### [天文学家分析 GRAIL 数据发现四条月球地下隧道候选证据](https://www.solidot.org/story?sid=86022) ⭐️ 7.0/10

科学家通过分析 NASA 双探测器 GRAIL（Gravity Recovery and Interior Laboratory）绘制的月球引力场数据，识别出四个可能存在的地下隧道候选结构。这些结构分别位于月球最大蜿蜒月谷 Vallis Schröteri、月谷 Rima Mairan 以及 Wollaston 陨石坑附近（共两处），引力特征均指向宽度不足 2 公里、埋藏在约 100 米厚岩层之下的隧道。研究将其视为候选证据而非已确认的发现，隧道被认为由远古熔岩流冲刷掏空形成。

rss · Solidot · 11月29日 12:44

**「背景」** 月球表面的蜿蜒月谷（rille）被认为是远古熔岩流留下的通道，Vallis Schröteri 是月球上最大的蜿蜒月谷，位于近地面。NASA 的 GRAIL 任务用两颗探测器在极轨道上以更高精度和分辨率测绘月球重力场，其延展任务阶段的低轨道高度使探测小尺度地表或地下结构成为可能。

**「潜在影响」** 若后续观测证实，这类地下隧道既可作为研究月球火山与地质历史的窗口，也可能为未来月球载人活动提供天然辐射与温差屏蔽的庇护空间；但目前结论仍属基于引力异常的间接推断，尚需其他探测手段验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Schroter&#x27;s_Valley">Schroter&#x27;s Valley - Wikipedia</a></li>
<li><a href="https://www.academia.edu/35598450/Evidence_of_large_empty_lava_tubes_on_the_Moon_using_GRAIL_gravity">Evidence of large empty lava tubes on the Moon using GRAIL gravity</a></li>

</ul>
</details>

**标签**: `#space`, `#planetary-science`, `#lunar-geology`, `#remote-sensing`, `#science-news`

---

<a id="item-tech-news-8"></a>
### [四起联邦案件追踪近 9.74 亿美元英伟达芯片流向中国](https://ailately.com/articles/chip-smuggling-route-to-china) ⭐️ 6.0/10

据 Hacker News 上的一篇报道，四起美国联邦案件追踪到价值近 9.74 亿美元的英伟达芯片和服务器流向中国。该报道目前仅提供了标题层面的信息，未披露案件细节、涉案主体、时间跨度或具体执法结果。相关讨论中，有评论者指出这一金额跨越多年，并援引英伟达上一季度 1150 亿美元营收作为对比。

hackernews · ryanedennis · 11月29日 18:28 · [社区讨论](https://news.ycombinator.com/item?id=50690625)

**「背景」** 该报道汇总的是美国司法部从 2025 年 11 月至 2026 年 10 月间公布的案件，涉及 11 名被告和约 9.74 亿美元被转运的 Nvidia 芯片及服务器。此前，2026 年 11 月已有 15 名国家安全与 AI 领域人士致信司法部，要求调查 Nvidia 对非法转运其芯片是否知情；同年 8 月，台湾方面还起诉了 9 人，其中包括一名 Nvidia 分销经理和两名 Super Micro 销售经理，指控其转运 130 台受限 AI 服务器。

**「社区讨论」** 评论者对执法力度看法不一：有人以英伟达单季 1150 亿美元营收为参照，认为约 10 亿美元、跨多年的规模相对有限；也有人质疑这只是被查获的部分，实际流通可能更多。另有评论者追问美国禁止中国企业购买英伟达芯片的具体理由，这些均属个人观点而非已证实事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/nvidia-chip-smuggling-four-doj-cases-974-million-playbook-november-2026">Four DOJ Cases Map $974M in Nvidia Chip Smuggling to China</a></li>
<li><a href="https://www.nbcnews.com/tech/tech-news/doj-urged-investigate-nvidia-china-chip-smuggling-rcna609879">DOJ urged to investigate Nvidia over China chip smuggling</a></li>
<li><a href="https://www.techtimes.com/articles/325419/20260825/nvidia-manager-unlocked-b300-server-diversion-china-taiwan-indictment-says.htm">Nvidia Manager Unlocked B300 Server Diversion To China ...</a></li>

</ul>
</details>

**标签**: `#export controls`, `#Nvidia`, `#semiconductors`, `#AI hardware`, `#tech policy`

---

<a id="item-tech-news-9"></a>
### [Google Antigravity 自定义代理模式被指每 token 消耗四倍配额](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 6.0/10

GitHub 上 google-antigravity/antigravity-cli 的 issue \#1890 报告称，Google Antigravity 的 ACP 自定义代理（custom-agent）模式按 token 计费时消耗的配额约为普通模式的四倍。该问题在 Hacker News 上引发讨论，评论者补充称，当系统提示词包含某些触发词时，Antigravity 会返回 HTTP 429 错误。有评论者声称这一四倍计费行为是 Google 有意为之，并链接到另一个 issue，但所给材料未提供该链接内容或官方确认，因此该说法仍属未经证实的社区主张。

hackernews · bloopernova · 11月29日 10:46 · [社区讨论](https://news.ycombinator.com/item?id=50686688)

**「背景」** 该问题指向 Antigravity CLI 的版本变化：据相关 GitHub issue 记录，从 1.5.17 起，\`agy acp --agent\` 在相同自定义 agent、模型和提示词下，每 token 消耗的 Gemini 周配额与 5 小时配额是 1.5.16 的 4.00 倍。另有报告称，在 1.5.17 或 1.5.18 中，即使未选择自定义 agent，普通 Antigravity 线程也可能触发 custom-agent 计费路径。Google 协作者在关闭该 issue 时称这是有意为之、并非回归，但此前没有变更日志说明。

**「对开发者的影响」** 使用 ACP 自定义代理的开发者可能在实际消耗上远高于预期，需要按四倍配额估算成本，并留意系统提示词措辞可能触发 429 限流。在官方说明出现前，建议对自定义代理调用单独监控配额消耗，并准备回退到普通模式的方案。

**「社区讨论」** 评论者对四倍计费的实际范围感到困惑：mkagenius 原以为 custom agent 指 OpenAI 或 Claude 等外部代理，结果发现任何具名子代理都会被按四倍计费。haellsigh 称通过仅改动系统提示词中几个触发词的对照请求，验证了 429 与提示词内容相关，并认为支持 ACP 却不真正允许使用“完全离谱”。polotics 则表示因担心 Google 产品频繁变动及账号连带风险，已将支出转向 Anthropic、OpenRouter 和 Cerebras。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-antigravity/antigravity-cli/issues/1890">[Bug]: agy acp --agent consumes 4x Gemini...</a></li>
<li><a href="https://github.com/pingdotgg/t3code/issues/44967">[Bug]: Ordinary Antigravity threads may incur custom-agent ...</a></li>
<li><a href="https://aiweekly.co/alerts/google-antigravity-clis-4x-custom-agent-quota-is-intentional">Google: Antigravity CLI&#x27;s 4x custom-agent quota is ...</a></li>

</ul>
</details>

**标签**: `#google-antigravity`, `#api-quotas`, `#developer-tools`, `#ai-agents`, `#platform-reliability`

---

<a id="item-tech-news-10"></a>
### [作者指控 Nvidia 传播盗版书籍并与 Adobe 共享](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) ⭐️ 6.0/10

据 TorrentFreak 报道，作者在修订后的起诉书中指控 Nvidia 使用 aria2c 和 put.io 从 Anna&\#x27;s Archive、LibGen 等影子图书馆下载盗版书籍，并在 BitTorrent 下载过程中向第三方上传文件片段，下载完成后还进行了“做种”（seeding）。起诉书称 Nvidia 虽采取了一些限制做种的措施，但并未完全停止，且相关文件还被分享给了 Adobe。这些目前均为原告的指控，尚未经法院认定。

hackernews · DeepLogin · 11月29日 16:24 · [社区讨论](https://news.ycombinator.com/item?id=50689389)

**「背景」** Anna&\#x27;s Archive 是从 Pirate Library Mirror（PiLiMi）项目发展而来的影子图书馆镜像，该项目在 2022 年 9 月完成了对 Z-Library 的完整复制（tool-2-1）。此次修订诉状指控 Nvidia 从 Anna&\#x27;s Archive、LibGen、Sci-Hub 和 Z-Library 等来源获取受版权保护的材料，用于 AI 训练（tool-2-3）。

**「影响」** 若指控成立，使用影子图书馆数据训练模型的公司可能面临超出“下载”本身的版权风险，因为 BitTorrent 的上传与做种行为本身即构成向第三方分发。这也使下游使用第三方数据集的机构（如评论中提到的 Adobe）面临数据来源追溯问题。

**「社区讨论」** 有评论者认为，在 Anthropic 和解之后，几乎所有用过 LibGen 数据集的 AI 公司都可能被起诉；也有人质疑 Adobe 的“合法 LLM”数据来源，担心二级数据使用者在主要数据聚合方被追责后如何自处。另有评论提出，BT 客户端可设计默认限容的后台做种池以减少用户无意中的分发行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://www.yahoo.com/news/articles/nvidia-accused-pirating-books-train-154400469.html">Nvidia Accused of Pirating Books To Train AI in New Lawsuit</a></li>

</ul>
</details>

**标签**: `#AI copyright`, `#training data`, `#Nvidia`, `#legal`, `#shadow libraries`

---