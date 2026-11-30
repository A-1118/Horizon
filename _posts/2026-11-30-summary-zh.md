---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 16 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [ExpressVPN 报告近 20 亿条凭据暴露于公开数据库](#item-tech-news-1) ⭐️ 7.0/10
2. [为何我无法向你出售 1 欧元的邮箱服务](#item-tech-news-2) ⭐️ 7.0/10
3. [论文提出一次性权重编程向 VLM 植入后门](#item-tech-news-3) ⭐️ 7.0/10
4. [Borland DOS 编译器从自身二进制重建](#item-tech-news-4) ⭐️ 7.0/10
5. [Cloudflare Radar 显示后量子加密源站采用率仅 28.7%](#item-tech-news-5) ⭐️ 7.0/10
6. [Simon Willison 谈编码智能体普及后工程师的价值](#item-tech-news-6) ⭐️ 7.0/10
7. [天文学家发现月球地下四条熔岩管隧道证据](#item-tech-news-7) ⭐️ 7.0/10
8. [业余天文学家借 Claude 发现矮行星候选体](#item-tech-news-8) ⭐️ 6.0/10
9. [Google Antigravity 自定义代理 ACP 模式被指每 token 消耗 4 倍配额](#item-tech-news-9) ⭐️ 6.0/10
10. [运维经验：故障切换要常用才能可靠](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ExpressVPN 报告近 20 亿条凭据暴露于公开数据库](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN 研究团队发布报告称，一个可公开访问的数据库暴露了近 20 亿条凭据。该报告由厂商发布，所给材料未提供数据库的具体来源、暴露时长或受影响服务的细节，20 亿这一数字也未获独立验证。目前尚不清楚该数据集是否已被下架或纳入 Have I Been Pwned 等泄露索引服务。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**「背景」** ExpressVPN 的研究称，这个可公开访问的数据库包含约 20 亿条凭据记录，分布在 8,471 个文件夹中，且以明文形式存储，部分文件按国家代码（如 US、UK、FR、DE）分类。报道还指出，这些数据包含来自信息窃取恶意软件的登录信息、Cookie 和会话令牌，其中仅 Gmail 就占超过 6.08 亿条记录。上述数字均来自 ExpressVPN 的供应商研究，尚未获得独立验证。

**「实际影响」** 据 ExpressVPN 转述的研究结果，这批数据包含约 8,471 个文件夹、估计 20 亿条凭据记录，且数据库未设密码保护或加密，来源可能与信息窃取恶意软件有关。对用户而言，这意味着相关账号密码可能已进入公开可访问的数据集，应优先更换重要服务的密码并启用多因素认证；对开发者而言，在接入或索引此类数据前需确认其合法性与来源，避免直接使用未经验证的泄露数据。

**「社区讨论」** 有评论者询问该数据集是否能够或已经被 Have I Been Pwned（HIBP）收录，以便用户自查；另一名评论者提到可用 Syncthing 配合 KeePass 管理密码。也有评论者贴出 Wired 关于 30 亿用户名和密码的报道及另一份 UpGuard 泄露案例作为参照，并有人直接询问如何将该数据集导入自己的数据库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/massive-password-leak-exposes-nearly-2-billion-login-records-including-amazon-google-netflix-and-paypal-credentials-even-2fa-may-not-be-enough/">Massive Password Leak Exposes Nearly 2 Billion Login Records...</a></li>
<li><a href="https://fixstandards.com/two-billion-credentials-exposed-infostealer-database/">2 Billion Stolen Logins Left Open Online: What to Do</a></li>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/">2 billion passwords are exposed, and multiple malware strains ...</a></li>
<li><a href="https://cybermagazine.com/news/expressvpn-how-infostealer-data-exposes-two-billion-logins">ExpressVPN: Infostealer Data Leak Exposes Two Billion Logins</a></li>

</ul>
</details>

**标签**: `#security`, `#data breach`, `#credentials`, `#privacy`, `#open source`

---

<a id="item-tech-news-2"></a>
### [为何我无法向你出售 1 欧元的邮箱服务](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 7.0/10

一位小型服务运营者撰文解释，欧盟的电信与网络安全法规使面向个人用户提供 1 欧元邮箱服务在商业上不可行。文章将 NIS2 网络安全指令、ePrivacy 规则以及“公开提供的电子通信服务”提供者义务列为关键障碍，认为这些要求对独立开发者而言成本过高。该文在 Hacker News 引发大量讨论，评论者围绕法规适用范围和合规负担展开争论。

hackernews · amaccuish · 11月29日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=50690685)

**「背景」** NIS2 是欧盟针对网络与信息系统安全的指令，覆盖 18 个关键行业，并要求成员国制定国家网络安全战略、开展跨境协作与执法（tool-2-3）。该指令将“人际通信服务”纳入范围，即用户向特定收件人发送信息的服务，如电子邮件或即时通讯；公开论坛即使带有私信功能也不属于此类（tool-2-2）。作者在文中提到，欧盟委员会已于 2026 年 1 月提出对 NIS2 的定向修订以“简化”该指令，微型和小型 DNS 服务商将被移出适用范围（tool-2-1）。

**「社区讨论」** 有评论者认为作者对“公开提供的电子通信服务”的理解未必准确，建议咨询律师，并指出邮箱可能只是博客的附属功能而非主要服务。另有评论者补充了具体合规门槛：在德国，账户数达到 1 万时须购置 SINA Box 以满足 TKÜV 的监控接入要求，低于该门槛则需按请求人工配合；还有人提到销售电子硬件同样面临各州电子废弃物登记的繁琐要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/">Why I can&#x27;t sell you a €1 email inbox | Jannis Fedoruk-Betschki</a></li>
<li><a href="https://news.ycombinator.com/item?id=50690685">Why I can&#x27;t sell you a €1 email inbox | Hacker News</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS 2 Directive : securing network and information systems</a></li>

</ul>
</details>

**标签**: `#eu-regulation`, `#email`, `#compliance`, `#indie-hacking`, `#privacy`

---

<a id="item-tech-news-3"></a>
### [论文提出一次性权重编程向 VLM 植入后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

一篇 arXiv 论文（编号 2611.27425）提出“TrojanMaxxing”方法，声称可通过权重空间编程一次性向视觉语言模型植入后门，使模型对特定输入产生攻击者选定的输出。目前仅有摘要级描述，缺少具体实验设置、成功率、模型规模和开源权重等可核验细节，因此该能力应视为论文主张而非已独立验证的结果。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「背景」** 该论文将后门植入重新表述为“权重空间编程”（weight-space programming, WSP）任务。据论文摘要，WSP 此前已被用于提升模型在数学推理、医疗问答等基准上的表现，而 TrojanMaxxing 把这一能力转向植入后门，并称使用 Claude Opus 5.5 与 Mythos 5.2 智能体完成，无需任何优化或训练方法。

**「社区讨论」** Hacker News 评论者对“后门”定义提出质疑，jameshart 认为这更像是对特定输入的错误处理操纵，而非传统后门，且商品化 VLM 对攻击者可控输入的响应本就不应被信任。meindnoch 主张应把 AI 模型视同程序二进制，不运行不可信模型；chrismarlow9 则质疑该工作的新颖性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27425">[2611.27425] TrojanMaxxing: One-shotting VLM Backdoors with ...</a></li>
<li><a href="https://arxiv.deeppaper.ai/papers/2611.27425v1">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#vision-language models`, `#backdoors`, `#model weights`, `#adversarial ML`

---

<a id="item-tech-news-4"></a>
### [Borland DOS 编译器从自身二进制重建](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

GitHub 项目 borland-reborn 尝试从 Borland 自家 DOS 编译器的二进制文件中重建这些编译器，项目由 abedegno 发布，在 Hacker News 上引发逆向工程与复古计算社区关注。目前公开信息仅限仓库本身，尚无关于重建完整度、可编译性、支持版本或许可条件的细节，因此应将其视为进行中的逆向工程工作，而非已完成的可用发行版。

hackernews · frostbyte7 · 11月29日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50687448)

**「背景」** Borland 的 Turbo Pascal 是面向 CP/M 与 MS-DOS 的编译器加集成开发环境，其编译器源自 Anders Hejlsberg 1981 年为 Nascom 开发的 Blue Label Pascal，后经 Borland 包装并以低价推向市场，成为最流行的 Pascal 编译器之一。此次项目正是围绕这些 DOS 时代编译器的二进制文件进行重建。

**「实际影响」** 对逆向工程和复古计算开发者而言，这类重建产物可作为分析用 Borland 编译器生成的 DOS 二进制的参考，帮助理解其代码生成与运行时结构。评论者 noahbp 提到自己正为 MSVC 做类似工作（c2scope），说明该方向有具体的方法借鉴价值；但项目当前状态未明，使用者需自行验证产物是否可用于实际分析。

**「社区讨论」** 评论者补充了相关资源：elvis70 列出 Turbo Pascal 3.01A for DOS 与 Turbo Pascal 3 for CP/M Z80 的带注释反汇编，以及 TP6 的 TURBO.EXE 反汇编/泄露版本。humblefly 则质疑此类源码相对原始反编译输出的实际用途，并贴出反编译代码片段作为例证；diavelguru 分享了 1994 年在 286 上用这些编译器写 C++ 课程项目的经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Turbo_Pascal">Turbo Pascal - Wikipedia</a></li>
<li><a href="https://turbopascal.org/">Turbo Pascal - Turbo Pascal Compiler</a></li>
<li><a href="https://borlandpascal.fandom.com/wiki/Borland_Pascal">Borland Pascal | Borland Pascal Wiki | Fandom</a></li>

</ul>
</details>

**标签**: `#reverse-engineering`, `#compilers`, `#retrocomputing`, `#dos`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [Cloudflare Radar 显示后量子加密源站采用率仅 28.7%](https://radar.cloudflare.com/post-quantum) ⭐️ 7.0/10

Hacker News 用户 mfiguiere 提交了 Cloudflare Radar 的后量子加密采用率数据页面，该页面显示仅 28.7% 的源站支持后量子加密。评论者 r1ch 认为这一比例低得出乎意料，因为现代 Web 服务器和操作系统通常会自动启用相关支持，并追问低比例究竟来自少数拥有数百万域名的大型提供商，还是来自大量使用过时系统或未启用 TLS 的独立站点。boznz 指出该数据可按国家查看（例如新西兰为 81%），但希望提供输入具体 HTTPS 域名并直接得到是/否答案的查询方式。

hackernews · mfiguiere · 11月29日 23:31 · [社区讨论](https://news.ycombinator.com/item?id=50693569)

**「背景」** Cloudflare Radar 是 Cloudflare 基于其全球网络流量发布的互联网观测面板，此前已提供流量、中断等独立可见性数据。据其相关公告，Radar 新增了对客户源服务器后量子加密支持情况的追踪，当时该比例约为 10%。此次提交指向的正是该后量子加密页面，社区讨论中提到的 28.7% 源站支持率即来自这一数据视图。

**「社区讨论」** 部分评论者将后量子加密与 AI 风险区分开来：s\_u\_d\_o 认为抗量子并不等于抗 AI，前沿模型可能发现人类数学家长期忽略的新数学算法；gouterz 则预计 AI 会不断发现新漏洞，形成方法持续更替的循环。Aargau 表示自己设置了提醒，以便在相关论文发布或出现紧急强制升级时获知。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://radar.cloudflare.com/">Worldwide Overview | Cloudflare Radar</a></li>
<li><a href="https://www.linkedin.com/posts/baswesterbaan_cloudflare-radar-now-tracks-post-quantum-activity-7433172339103535105-P5qs">Cloudflare Radar now tracks post - quantum encryption support of...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#TLS`, `#web infrastructure`, `#encryption adoption`, `#Cloudflare`

---

<a id="item-tech-news-6"></a>
### [Simon Willison 谈编码智能体普及后工程师的价值](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 7.0/10

Simon Willison 于 11 月 16 日录制、11 月 29 日发布的 Lenny&\#x27;s Podcast 节目中，讨论了编码智能体在过去十二个月被广泛采用后软件工程发生的变化。他认为，理解能构建什么、什么值得构建、权衡取舍以及确保性能与安全，仍是工程师的职责，唯一正在消退的是亲手敲代码的能力。他同时表示，难以想象一个并非技术专家的外行人能做出不仅自用、也能供他人使用的软件。该内容为播客访谈的摘要与话题索引，并非技术研究或独立测量结果。

rss · Simon Willison · 11月29日 23:58

**「背景」** 这是 Simon Willison 第二次做客 Lenny Rachitsky 的播客，节目录制于 11 月 16 日，是对今年 4 月那次对话的跟进。据 Willison 本人博文，两期节目间隔的十二个月里，编码代理被广泛采用，软件工程的工作方式随之改变，因此这次讨论聚焦于这一年间发生的变化。

**「对开发者的影响」** 对开发者而言，这一观点把重心从编码产出转向判断与设计能力：Willison 称，正是自身的工程技能让他能如此快速地操作这些智能体。他在节目中还回顾了此前“50% 的工程师用 AI 编写 95% 代码”的预测，称至少在他能观察到的工程师中已经实现，但这一说法属于个人观察，而非统计调查。

**标签**: `#coding agents`, `#software engineering`, `#AI-assisted development`, `#developer roles`

---

<a id="item-tech-news-7"></a>
### [天文学家发现月球地下四条熔岩管隧道证据](https://www.solidot.org/story?sid=86022) ⭐️ 7.0/10

研究人员通过分析 NASA GRAIL 双探测器测绘的月球引力场细微变化，识别出四个可能存在的地下熔岩管隧道候选目标。这些结构分别位于月球最大蜿蜒月谷 Vallis Schröteri、月谷 Rima Mairan，以及 Wollaston 陨石坑附近的两处地点。引力特征显示，每条隧道宽度可能不足 2 公里，上方覆盖约 100 米厚的月岩。该结果来自对已有 GRAIL 数据的再分析，属于候选结构的间接证据，尚非直接钻探或成像确认。

rss · Solidot · 11月29日 12:44

**「背景」** 月球上的熔岩管是远古熔岩流冷却后留下的地下空腔，长期以来只能通过月表蜿蜒的月溪和“天窗”塌陷坑间接推测。NASA 的 GRAIL 双子探测器曾对月球重力场进行高精度测绘，其数据此前已被用于寻找这类地下结构；此次研究正是借助引力异常，把候选范围缩小到与月溪对应的具体位置。

**「潜在意义」** 若这些结构得到进一步确认，厚岩层下的宽阔隧道可为未来月球载人探索提供天然辐射与温差屏蔽的庇护场所，同时也为研究月球火山历史提供地下观测窗口。不过目前仅为引力数据推断的候选目标，其稳定性、连通性和可进入性仍需后续探测验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0019103526004628">New lava tube candidates on the moon from the high-resolution ...</a></li>
<li><a href="https://www.hou.usra.edu/meetings/lpsc2026/pdf/1312.pdf">NEW LUNAR LAVA TUBE CANDIDATE ALONG VALLIS SCHRÖTERI FROM THE ...</a></li>

</ul>
</details>

**标签**: `#space science`, `#lunar geology`, `#GRAIL gravity data`, `#lava tubes`, `#scientific research`

---

<a id="item-tech-news-8"></a>
### [业余天文学家借 Claude 发现矮行星候选体](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐️ 6.0/10

一位业余天文学家撰文讲述自己借助 Claude 识别出一颗矮行星候选体。据社区讨论，Claude 的实际作用集中在排查轨道计算代码中的错误，而非直接分析天体图像或拟合轨迹；发现所依赖的数据来自薇拉·鲁宾天文台公开的全天巡天数据。文章称发现者并非专业天文学家，但在公布前与天文学家合作完成了验证。

hackernews · nhatcher · 11月29日 23:39 · [社区讨论](https://news.ycombinator.com/item?id=50693649)

**「背景」** 薇拉·鲁宾天文台（NSF–DOE Vera C. Rubin Observatory）位于智利山顶，使用迄今建造的最大相机，计划连续十年反复扫描天空，生成超高分辨率的宇宙延时记录，并向科研人员开放数据产品与分析服务。此次候选天体的发现正是基于该天文台公开的天空巡天图像档案。

**「实际影响」** 对业余观测者而言，这一案例说明鲁宾天文台公开的重复巡天数据配合自行编写的轨道计算流程，已足以支撑太阳系天体候选体的筛查；LLM 在其中更适合承担代码调试等辅助任务。候选体仍需经小行星中心等机构确认，才能成为正式编号天体。

**「社区讨论」** 多位评论者认为功劳主要应归于薇拉·鲁宾天文台公开的全天数据，而非 Claude，并预计此类发现将大量增加。StellarScience 指出，图像分析与轨道假设筛选更适合传统科学算法，Claude 排查轨道代码错误才符合其长处，因此质疑标题把 Claude 放在首位；ddahlen 则从轨道计算经验出发，提到目标靠近银道面会增加识别难度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rubinobservatory.org/">Rubin Observatory</a></li>
<li><a href="https://rubinobservatory.org/for-scientists/data-products/data-access">Data access and analysis - Rubin Observatory</a></li>
<li><a href="https://www.scientificamerican.com/article/amateur-astronomers-and-ai-spot-a-potential-dwarf-planet/">Amateur astronomers and AI spot a potential dwarf planet</a></li>

</ul>
</details>

**标签**: `#AI-assisted science`, `#astronomy`, `#LLM tooling`, `#open data`, `#scientific computing`

---

<a id="item-tech-news-9"></a>
### [Google Antigravity 自定义代理 ACP 模式被指每 token 消耗 4 倍配额](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 6.0/10

GitHub 上 google-antigravity/antigravity-cli 的第 1890 号 issue 与 Hacker News 讨论称，Google Antigravity 的 custom-agent ACP 模式按 token 计费时约消耗正常情况的 4 倍配额。有评论者表示，使用某些系统提示词会触发 HTTP 429（Too Many Requests）错误，并称在仅改动系统提示词中几个触发词的对照请求中复现了这一现象。上述说法目前主要来自社区报告和 issue 描述，尚无 Google 官方文档或独立测量予以确认。

hackernews · bloopernova · 11月29日 10:46 · [社区讨论](https://news.ycombinator.com/item?id=50686688)

**「背景」** Antigravity CLI 是 Google 提供的命令行编程代理工具，支持通过 Agent Client Protocol（ACP）在 Zed 等编辑器中调用代理，代理、工具、登录状态和设置均来自 CLI 本身。据外部报道，1.5.17 版中运行 \`agy acp -- agent\` 时，自定义代理每 token 消耗的 Gemini 周配额和 5 小时配额是 1.5.16 版的 4.00 倍，而默认代理的消耗在两版之间没有变化；维护者称这是有意为之，并建议改用规则文件和技能以获得标准费率。

**「对使用者的影响」** 使用 custom-agent ACP 模式的开发者需按约 4 倍的配额消耗核算成本，并留意特定系统提示词可能触发 HTTP 429 而中断请求；社区报告称，仅改动系统提示词中的少数触发词即可复现该差异。在官方说明明确计费与限流规则前，依赖该模式进行自动化或子代理编排的用户应预留配额余量并准备降级方案。

**「社区讨论」** 评论者对配额规则的实际范围存在困惑：mkagenius 原以为“custom agent”指把 OpenAI 或 Claude 代理用作子代理，结果发现任何具名子代理都会被按 4 倍计费，并质疑这一限制想防范什么。haellsigh 称已用仅系统提示词不同的对照请求验证 429 与提示词内容相关，并认为支持 ACP 却不允许实际使用“完全离谱”；skywal\_l 则称这按 Google 的说法是有意为之，但未在评论中给出可核实的细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.dev/posts/google-antigravity-acp-using-custom-agent-consumes-4x-quota-per-token-cue3g32we">Google Antigravity ACP using &quot;custom-agent&quot; consumes 4x quota ...</a></li>
<li><a href="https://dataempower.net/power-bi/antigravity-cli-custom-agents-4x-gemini-quota-intentional/">Antigravity CLI user measures 4x quota for custom agents ...</a></li>
<li><a href="https://antigravity.google/docs/cli/acp/">Agent Client Protocol (ACP) - Antigravity CLI | Google ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50686688">Google Antigravity ACP using &quot;custom-agent...&quot; | Hacker News</a></li>

</ul>
</details>

**标签**: `#google-antigravity`, `#ai-coding-tools`, `#quota-billing`, `#developer-tooling`, `#api-rate-limiting`

---

<a id="item-tech-news-10"></a>
### [运维经验：故障切换要常用才能可靠](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 6.0/10

一篇运维导向的文章主张，故障切换机制应被例行演练，才能在真正需要时可靠生效。文章结合社区讨论指出，Web、应用、缓存、认证等无状态前端服务的切换相对常规，但需确认临时容量下降不会引发级联故障；存储服务器和数据库的切换则需要更多关注，例如确保事务一致性。讨论还提到滚动重启、定期“拔电源”式演练，以及把故障注入纳入发布流程等做法。

hackernews · madflojo · 11月29日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50689816)

**「背景」** 高可用架构通常依赖冗余节点在主节点失效时接管流量，但切换路径若长期不被触发，配置漂移、脚本失效或容量假设错误都可能在真实故障时暴露。因此，运维团队常用“消防演习”式演练和混沌工程来验证系统在延迟、连接中断、可用区故障等条件下的表现。

**「实践影响」** 对运维和 SRE 团队而言，这意味着应把故障切换演练排进月度、季度或年度计划，并在演练中重点验证降级后的剩余容量是否足以避免级联失败。评论者还建议将故障注入纳入发布流程，或通过滚动重启让切换路径在日常维护中被频繁使用。

**「社区讨论」** 有评论者分享了前公司定期执行硬件故障消防演习的经验，强调无状态前端切换是“家常便饭”，但必须确认临时容量下降不会引发级联故障，存储和数据库切换则需更谨慎。另一位评论者表示，自己现在会在集群中做滚动重启，部分原因是需要更好地保持补丁更新；一旦信任高可用机制，就可以放心把服务下线维护再恢复，偶尔还会模拟断电来测试。还有评论者提出更普遍的观点：任何东西要想运转良好，就得经常使用，罕见代码更容易滋生缺陷，因此应尽量把“罕见而可怕”的故障场景带入日常演练的代码路径中。

**标签**: `#high-availability`, `#site-reliability-engineering`, `#disaster-recovery`, `#infrastructure`, `#operations`

---