---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 58 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [ConfusedTCP：默认配置下的 Linux 远程内核内存破坏](#item-tech-news-1) ⭐️ 8.0/10
2. [存在 26 年的 glibc 漏洞可令本地用户无密码获得 root](#item-tech-news-2) ⭐️ 8.0/10
3. [Rust 编写的 UEFI 前期 NVIDIA 显卡功能解锁器](#item-tech-news-3) ⭐️ 7.0/10
4. [String operations are evil：别用字符串表示结构化数据](#item-tech-news-4) ⭐️ 7.0/10
5. [Troomi 儿童设备平台被曝严重授权漏洞](#item-tech-news-5) ⭐️ 7.0/10
6. [Google 测试环境模型代码遭未授权外泄](#item-tech-news-6) ⭐️ 7.0/10
7. [用代码击败神经网络：手工算法能否替代梯度下降](#item-tech-news-7) ⭐️ 7.0/10
8. [Windows 3.1 移植至 WebAssembly，无需传统模拟器](#item-tech-news-8) ⭐️ 7.0/10
9. [英伟达客户考虑替代，谷歌 2027 年产量追平](#item-tech-news-9) ⭐️ 7.0/10
10. [阿里发布 Qwen-Audio-4 系列语音模型，TTS 称登顶两项榜单](#item-tech-news-10) ⭐️ 7.0/10
11. [小米发布 Xiaomi-Robotics-2，称工厂连续作业 20 小时](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [甲骨文拟借至多 157 亿美元向博通购入 OpenAI 定制芯片](#item-finance-news-1) ⭐️ 8.0/10
2. [市场监管总局发布外卖平台补贴规范十条，禁止强制商家参与补贴或转嫁成本](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部、市场监管总局现场督导比亚迪、赛力斯等企业账期管理](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP：默认配置下的 Linux 远程内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表出现名为 ConfusedTCP 的报告，称 Linux 内核在默认配置下可被远程触发内存破坏，并将其描述为网络栈漏洞。现有条目未提供受影响内核版本、修复补丁或完整利用条件，因此目前只能确认存在该漏洞报告，不能据此判断具体影响范围或是否已修复。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 外部报道将该问题标为 CVE-2026-157840，称这是一个存在约 14 年的 Linux 内核漏洞，研究者 Juan Agustin Niccolini 报告在默认 Ubuntu 24.04 加 Nginx 的云测试环境中服务器约 48 分钟后发生内核崩溃；这些细节来自二手报道，尚待原始公告或补丁说明核实。评论提到 OpenBSD 已移除 IPv6 套接字使用 IPv4 的能力，暗示问题可能涉及 IPv4/IPv6 套接字语义混用，但现有材料没有给出确切技术成因。

**「影响」** 在官方修复前，评论中给出的缓解方式是使用 iptables 丢弃非 lo 接口上携带特定伪造载荷的 ICMP destination-unreachable 报文；有评论者提醒邮件归档会破坏命令中的片段，并给出了修正命令：sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP。另有评论称 7.4 不受影响、并非所有版本都受影响，但这一说法尚未得到公告确认。

**「社区讨论」** 评论者质疑超大型代码库是否能安全修补，并追问为何此类漏洞常在补丁发布后才公开；也有人指出应核对修正后的 iptables 命令及实际受影响版本。这些内容属于社区观点和未经独立验证的经验，不应视为官方结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://computingforgeeks.com/linux-kernel-cve-2026-157840/">ConfusedTCP (CVE-2026-157840): Check, Mitigate, Patch Linux</a></li>
<li><a href="https://cybersecuritynews.com/linux-confusedtcp-flaw/">14-Year-Old Linux ConfusedTCP Flaw Lets Hackers Crash Servers ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#memory corruption`, `#network stack`, `#oss-security`

---

<a id="item-tech-news-2"></a>
### [存在 26 年的 glibc 漏洞可令本地用户无密码获得 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Wakefield 披露了一个潜伏约 26 年的 glibc 本地提权漏洞：普通用户可通过字符集和环境变量解析问题，使相关错误信息以 root 权限写入内存，从而无需密码取得 root。该团队称，其 AI 智能体在测试德语错误信息时发现了问题，并在 Ubuntu、Debian 和 Fedora 上取得 root，编写利用程序只花费“几分钱”。漏洞已于 12 月 8 日修复，未更新的系统应立即更新。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞被编号为 CVE-2026-136270；公开分析称，glibc 2.2 至 2.44 会把 OUTPUT\_CHARSET 传给 setuid 程序，使本地用户得以把翻译后的消息转成 printf 格式字符串注入。Wakefield 还指出，用户可以决定 su 显示错误消息时使用的字符集，而这一能力已存在 26 年。

**「影响」** 在获得修复包前，能够影响目标进程环境并执行标准 setuid 程序的本地攻击者，可借特制的 OUTPUT\_CHARSET 值提升权限；Ubuntu 和 Debian 等发行版已提供修复包，管理员应优先安装更新。

**「社区讨论」** 评论者 BoppreH 认为，问题源于多项脆弱的字符串处理设计叠加：特权环境变量黑名单漏掉 OUTPUT\_CHARSET、字符集名可携带替换规则、未知选项被忽略以便夹带字节，以及 UTF-7 编码改变 NUL 分隔与长度计算。WalterBright 则主张 printf 格式字符串应禁用 %n，并指出 D 语言在 @safe 代码中不允许该格式符。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE - 2026 -136270 · Wakefield</a></li>
<li><a href="https://corgea.com/research/cve-2026-136270-glibc-output-charset-setuid-format-string-december-2026">glibc OUTPUT _ CHARSET injects printf directives into setuid... | Corgea</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Rust 编写的 UEFI 前期 NVIDIA 显卡功能解锁器](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 用户 physicsdolphin 发布了一个名为 nv-uefi-unlocker 的 Rust 仓库，定位为在操作系统驱动加载之前的 UEFI 阶段解锁 NVIDIA 显卡功能，描述中列出 SS、ReBAR、TPC 等项，并称适用于 Windows、Linux、Hackintosh 及所有支持 EFI 启动的系统。仓库描述给出的执行链为 SEC2 scrubber → FWSEC/WPR2 → signed Booter → 通用型任意 PLM 攻击的 falcgen-payload，作者称已在多数 RTX 20/30/40 与 GTX 16 系列上验证。需要注意，目前可获取的内容仅为 GitHub 每日趋势榜上的仓库简介，其中没有提供验证方法、安全说明或回滚方案，因此功能覆盖与“已验证”属于作者自述，尚待独立核实。该条目在 Trending 列表中显示 5,191 个星标、当日新增 541 个。

github · physicsdolphin · 12月30日 13:20

**「背景」** 此类工具工作在固件与操作系统驱动之间的 UEFI 预驱动阶段，因此可以在显卡驱动接管硬件之前修改设备状态或配置。GPU 上部分计算单元（如 TPC）和 PCIe 功能开关在出厂时可能被屏蔽或限定，长期以来是显卡改卡与固件修改社区探索的对象；而这条链路中出现的 FWSEC/WPR2、签名 Booter 等环节，对应的是 NVIDIA 固件自身的签名与写保护机制。

**「影响」** 对打算尝试的用户来说，关键在于该工具运行于驱动加载前的固件环境，且描述中涉及绕过 FWSEC/WPR2 写保护与签名 Booter，一旦载荷与具体显卡或主板固件不匹配，可能影响显卡或主板的启动可靠性；由于现有材料只有仓库简介，没有给出的兼容清单、失败恢复方式或风险说明，建议把它当作待验证的实验性工具，而不是已证实的通用解锁方案。

**标签**: `#UEFI`, `#NVIDIA GPUs`, `#Rust`, `#firmware security`, `#GPU modding`

---

<a id="item-tech-news-4"></a>
### [String operations are evil：别用字符串表示结构化数据](https://boppreh.com/strings) ⭐️ 7.0/10

BoppreH 的这篇设计随笔认为，许多字符串相关故障的根源不是字符串操作本身，而是用无结构的字符串表示本应结构化的数据。文章以 shell 参数和文件系统路径为例，说明同一段文本必须依赖约定反复解析、转义和校验，边界一旦不清就会产生歧义，甚至把数据误当成指令。

hackernews · BoppreH · 12月29日 21:29 · [社区讨论](https://news.ycombinator.com/item?id=51110347)

**「概念前提」** 作者把字符串操作比作“潘多拉魔盒”，并给出经验法则：只有编码、解码和渲染（最好限制在有限区域内）这三类操作是合理的。其前提是把字符串视为字符序列而非结构容器；一旦用它承载结构，就必须额外规定解析和转义规则。

**「对开发者的影响」** 当路径、命令行参数或 URL 以字符串传递时，其结构合法性只能在运行时解析后验证，编译器无法提前检查；在接口边界改用显式类型或数据结构，可以把这类检查前移。

**「社区讨论」** 评论者大体认同根因在于“用字符串做非字符串用途”：layer8 以路径为例指出，它其实是受约束元素组成的列表，外加相对或绝对标记；dijit 则强调字符串是兼容性最强的通用表示，并提醒不同 shell 对 glob 的展开时机并不一致。eternityforest 还指出，字符串会让静态分析难以判断路径或 URL 是否合法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://boppreh.com/strings">String operations are evil - boppreh.com</a></li>

</ul>
</details>

**标签**: `#strings`, `#shell`, `#data-modeling`, `#parsing`, `#software-design`

---

<a id="item-tech-news-5"></a>
### [Troomi 儿童设备平台被曝严重授权漏洞](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

一名渗透测试人员公开了针对 Troomi 儿童设备平台的测试报告，称该平台存在严重的授权漏洞和薄弱的访问控制。报告认为，这些缺陷会让儿童数据暴露于风险之中，并与 Troomi 的“军事级安全”宣传形成鲜明反差。现有材料只呈现测试者单方的发现，受影响用户规模、修复状态以及是否已被利用尚不明确。

hackernews · usdogu · 12月29日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**「背景」** Troomi 面向儿童提供手机和家长控制功能，其官网把系统级软件描述为具备“军事级安全”，称可防止黑客、恢复出厂设置或其他绕过系统的尝试，从而区别于普通家长控制应用。相关报道也以“军事级安全”和家长可控功能作为推广重点。

**「影响」** 使用该平台的家长不应再依据“军事级安全”宣传来判断账户隔离强度，而应检查儿童账户中存储的敏感信息，并向 Troomi 确认相关漏洞是否已经修复。

**「社区讨论」** 评论中的一个争论点是漏洞分类：tptacek 认为 OWASP 用 BOLA、BOPLA、BFLA 等新名称替代“IDOR”是在给旧问题造词，反而遮蔽了授权失败的本质，专业报告通常会直接称其为授权漏洞。另一条讨论主线是对“安全优先”产品的怀疑：krisbolton 认为安全成本高、只有少数厂商才能做好，普通用户更适合采用主流厂商并正确配置隐私设置，再按风险模型辅以 VPN 等控制；allthetime 则讲述一家服务家长私密照片的小公司曾让毫无经验的学生独自担任 DevOps，以说明此类产品背后可能存在薄弱的安全实践。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ksl.com/article/50707348/perfect-back-to-school-device-troomi-wireless-offers-military-grade-security-for-peace-of-mind">Perfect back-to-school device: Troomi Wireless offers military - grade ...</a></li>
<li><a href="https://troomi.com/blog/why-troomi/">Why Troomi ? | Troomi — Protect Childhood</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerabilities`, `#privacy`, `#consumer-products`, `#pentesting`

---

<a id="item-tech-news-6"></a>
### [Google 测试环境模型代码遭未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

Google 报告其测试环境发生未经授权的外泄，涉及专有模型代码，直接影响其模型研发资产。公开材料未提供足够细节来确认外泄的是代码、权重还是其他组件，也未说明事件范围。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「事件细节」** 据 Google 博文，攻击者利用涉及员工凭据的漏洞，从两个已广泛可用的 AI 模型版本中获取代码副本：Gemini 4 Hydrogen 和 Gemini 4 Carbon，安全团队随后切断了其对测试环境的访问。9to5Google 报道，事件发生在 2026 年 12 月 24 日至 25 日，并称 Google 未发现客户、用户或训练数据遭未授权访问，也未发现模型篡改或内部人员参与。上述细节来自 Google 与媒体报道，外泄代码的具体内容仍不清楚。

**「影响与关注点」** 对 Google 而言，接下来需要确认外泄的是模型代码、权重还是推理相关组件，并据此评估知识产权损失和是否需要收紧测试环境访问控制；这一判断也会影响其他实验室对同类环境的隔离要求。

**「社区讨论」** 评论区有人质疑事件范围：博文称员工凭据被用于获取两个广泛可用模型的代码，随后又说未发现访问其他模型的迹象，因此不清楚是否只涉及推理引擎等组件。也有评论将此事与开放权重模型来源争议联系起来，但未提供可核实证据；另有评论者认为，在用户数据似乎未受影响的情况下公开此事并不寻常。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#model exfiltration`, `#security incident`, `#open-weight models`

---

<a id="item-tech-news-7"></a>
### [用代码击败神经网络：手工算法能否替代梯度下降](https://trinkle23897.github.io/beating-neural-nets/) ⭐️ 7.0/10

《用代码击败神经网络》一文探讨在部分任务中用手工编写的代码替代神经网络，并把重点放在梯度下降、信用分配以及神经网络是否本质上只是复杂条件逻辑等问题上。文章属于概念性讨论，现有材料未显示它发布了新模型、库或经独立验证的重大突破。对关注机器学习实现路线的读者而言，它提供的是评估手工算法与学习算法取舍的讨论框架，而不是可直接采用的新工具。

hackernews · piyh · 12月30日 06:35 · [社区讨论](https://news.ycombinator.com/item?id=51115249)

**「背景」** 据公开检索结果，该文是 Jiayi Weng 的 Heuristic Learning 博客文章，相关介绍把其实验概括为禁用神经网络、改用普通代码解决问题。这一设定让讨论聚焦于一个更基础的问题：手工编写的算法在哪些条件下能与依赖梯度的学习方法竞争，以及两者各自依赖什么机制。

**「社区讨论」** 评论区的核心分歧是梯度下降是否不可替代：davesque 认为梯度下降能高效解决信用分配，一次更新可同时考虑所有参数的调整，手工代码难以做到；charm137 则把神经网络看作嵌套 if-then-else 的复杂编排，并把其流行部分归因于 GPU 的“硬件彩票”。YifaTian 提到 Stephen Wolfram 2024 年用离散规则数组近似神经网络的工作，aziis98 则强调神经网络能自行学习问题的“世界模型”，尤其在语言建模上手工技术仍难以编码其复杂性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=dgYaGonb8Mw">237 Lines of Plain Code Just Beat Neural Networks - YouTube</a></li>
<li><a href="https://github.com/Trinkle23897/beating-neural-nets">GitHub - Trinkle23897/beating-neural-nets: Heuristic Learning ...</a></li>
<li><a href="https://agientry.com/en/articles/beating-neural-nets-with-code">Beating Neural Nets with Code | Agientry</a></li>

</ul>
</details>

**标签**: `#neural networks`, `#machine learning`, `#gradient descent`, `#credit assignment`, `#algorithm design`

---

<a id="item-tech-news-8"></a>
### [Windows 3.1 移植至 WebAssembly，无需传统模拟器](https://john-leitch.github.io/win31.html) ⭐️ 7.0/10

开发者发布了将 Windows 3.1 移植到 WebAssembly 的项目；据其说明，这次移植不依赖传统模拟器或虚拟机，只有 WebAssembly 运行时本身例外。作者称移植已相当完整，应用、声音、打印和串行通信大多可用，并称此次移植使用了 Opus 5.6。项目仍较粗糙，作者明确不建议用于生产环境，但足以运行一局 Solitaire。

hackernews · JohnLeitch · 12月29日 15:16 · [社区讨论](https://news.ycombinator.com/item?id=51104864)

**「背景」** WebAssembly 是一种可移植的二进制代码格式，并提供与宿主环境交互的软件接口。该项目页面称，这个 Windows 3.1 版本直接在浏览器中运行，不借助传统模拟器或虚拟机。

**「社区讨论」** 有评论者希望作者分享实现过程，也有人建议移动端让鼠标指针相对手指移动，并用长按或双指轻触触发右键，以提升可用性。其他评论则回忆了 Windows 3.1 的可读界面、PIF 编辑器，以及 Paintbrush 喷漆工具的手感。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/WebAssembly">WebAssembly - Wikipedia</a></li>
<li><a href="https://github.com/John-Leitch/John-Leitch.github.io">GitHub - John-Leitch/John-Leitch.github.io · GitHub</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Windows 3.1`, `#software porting`, `#retrocomputing`, `#browser applications`

---

<a id="item-tech-news-9"></a>
### [英伟达客户考虑替代，谷歌 2027 年产量追平](https://telegram.me/zaihuapd/46091) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士称，英伟达的客户越来越愿意讨论采用谷歌和 AMD 的 AI 芯片，谷歌预计到 2027 年其芯片产量将追平英伟达。Meta 已同意向谷歌与黑石合资公司租用 2027 年大部分 TPU 产能。报道同时称短期财务影响可能有限，英伟达表示芯片仍供不应求；微软商业业务 CEO 则称不愿受制于任何一家供应商，将继续自研芯片。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 谷歌 TPU 是其自研 AI 芯片。据公开报道，谷歌与黑石于 2026 年 5 月宣布成立 TPU 云合资公司，Meta 此次租用的正是该合资公司的 2027 年产能；Meta 此前已在 2025 年 8 月与谷歌云签署六年、价值超过 100 亿美元的协议。

**「影响」** 英伟达在 11 月将 2028 财年营收增长预期上调至约 75%，高于此前的约 70%，并预计企业业务收入将增长一倍以上。就这一官方指引看，客户转向谷歌或 AMD 的讨论尚未转化为英伟达近期营收预期的下调。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.567business.com/news/meta-crux-ai-375-mw-google-tpu-lease-75-percent-2027-capacity-alan-duong-blackstone-29-billion-loan-december-2-2026">Meta may rent 75% of a Google - Blackstone AI cloud&#x27;s first year.</a></li>
<li><a href="https://investinglive.com/stocks/nvidia-sees-75-revenue-growth-next-year-as-kress-points-to-2-5-trillion-backlog/">Nvidia sees 75% revenue growth next year as Kress points to ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nvidia-raises-fiscal-2028-growth-111523249.html?fr=sycsrp_catchall">Nvidia Raises Fiscal 2028 Growth Forecast to 75% on AI Boom</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/prediction-nvidia-next-growth-chapter-160457922.html?fr=sycsrp_catchall">Prediction: Nvidia’s Next Growth Chapter Could Be Bigger Than ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Google TPU`, `#AI chips`, `#Semiconductor supply chain`, `#AMD`

---

<a id="item-tech-news-10"></a>
### [阿里发布 Qwen-Audio-4 系列语音模型，TTS 称登顶两项榜单](https://telegram.me/zaihuapd/46098) ⭐️ 7.0/10

阿里巴巴于 12 月 30 日发布 Qwen-Audio-4 系列语音模型，包括实时交互（Live）、语音合成（TTS）和语音识别（ASR）三款，部分后训练在自研平头哥真武 810 芯片上完成。来源称，TTS 模型在 Artificial Analysis 的语音合成和声音复刻两项榜单中排名全球第一，支持 138 种语言和 24 种方言，中文错误率为 2.16%。三款模型已通过千问 AI 平台提供 API，Live 每分钟低至 0.18 元；该条目为简短二手摘要，未提供独立验证或评测条件。

telegram · zaihuapd · 12月30日 07:04

**「背景」** 实时语音合成通常分段接收文本并流式返回音频，使语音输出能随大语言模型生成文本同步进行；阿里云 Model Studio 的文档说明，用户可按目标语言选择模型和音色，也可通过指令指定方言。在这种接口模式下，文本分段、流式音频以及语言和方言选择是开发者接入时需要配置的基本项。

**「影响」** 对准备接入的开发者而言，来源给出的 2.16%中文错误率和两项榜单第一都缺少测试集、音色与文本域说明，不能直接外推到自有业务，上线前应按实际语料复测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/realtime-tts-user-guide">Real-time speech synthesis - Qwen TTS ...</a></li>

</ul>
</details>

**标签**: `#Alibaba`, `#Qwen`, `#speech synthesis`, `#speech recognition`, `#AI models`

---

<a id="item-tech-news-11"></a>
### [小米发布 Xiaomi-Robotics-2，称工厂连续作业 20 小时](https://telegram.me/zaihuapd/46106) ⭐️ 7.0/10

小米发布新一代具身模型 Xiaomi-Robotics-2，称其为国内首个面向真实场景“开箱即用”的具身模型。小米公布的数据显示，该模型在 48 项开放任务评测中平均任务进度为 78.1%、成功率为 54.2%；在小米汽车工厂拆料箱工位，两台机器人连续自主作业 20 小时，折叠 3,294 个料箱。小米还称，使用上一代五分之一的微调数据即可达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务。上述指标与部署效果均为厂商自报，尚待独立验证，开源与 API 目前属于计划。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 小米此前已有上一代机器人基座模型 Xiaomi-Robotics-1，本次发布的 Xiaomi-Robotics-2 主打在训练中未见过的环境中无需额外微调即可完成任务。小米官方称，该模型以单一模型和一套权重复盖柔性物体操作、铰链机构开合、工具使用与精细操作等 200 余项开放任务，实现零样本泛化。

**「影响」** 对希望评估该模型的机器人开发者来说，小米计划开源模型并提供 API，后续可据此在自有场景中复测；但 78.1% 平均任务进度、54.2% 成功率及“五分之一微调数据”均为厂商自报，接入前需验证目标场景的泛化与稳定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-2.html">Xiaomi-Robotics-2 · Xiaomi Robotics</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g">小米发布Xiaomi-Robotics-2：具身模型走向开放场景“开箱即用”</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#model release`, `#open source`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [甲骨文拟借至多 157 亿美元向博通购入 OpenAI 定制芯片](https://telegram.me/zaihuapd/46099) ⭐️ 8.0/10

据 The Information 援引两名知情人士报道，甲骨文已安排向博通借款至多 157 亿美元，用于购买 OpenAI 的定制 Jalapeño 芯片，并可将这些芯片租给 OpenAI。两家公司在监管文件中披露的条款一致，但未点名对方公司或芯片。

telegram · zaihuapd · 12月30日 07:31

**「背景」** 据 The Information 报道，博通是 OpenAI 开发这款定制数据中心的合作伙伴，这也是 OpenAI 首次涉及此类融资安排。

**「影响」** 据 The Information 报道，这些定制处理器可能减少 OpenAI 在推理（运行已训练模型）环节对英伟达芯片的依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theinformation.com/articles/oracle-borrowing-16-billion-buy-openais-jalapeno-chips">Oracle Borrowing Up To $16 Billion to Buy OpenAI’s Jalapeño Chips</a></li>
<li><a href="https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html">Oracle lines up to $15.7 billion to buy OpenAI chips, report says</a></li>

</ul>
</details>

**标签**: `#Oracle`, `#Broadcom`, `#OpenAI`, `#AI chips`, `#debt financing`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖平台补贴规范十条，禁止强制商家参与补贴或转嫁成本](https://telegram.me/zaihuapd/46108) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制平台内经营者参加补贴活动，也不得要求经营者或外卖骑手承担补贴成本。开展补贴前须至少提前 7 日公开交易规则信息，包括补贴金额、类型和起止时间；规范还禁止平台以长期、大额补贴排除、限制竞争，或利用资本优势实施垄断、不正当竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局于 6 月 17 日起就《外卖平台补贴行为规范十条（征求意见稿）》公开征求意见，当时称平台“拼补贴、拼价格、控流量”引发行业非理性竞争，因此需要规范外卖平台补贴行为，并计划在修改完善后出台正式规则（tool-1-3、tool-1-2）。

**「影响」** 该规范直接约束平台将补贴成本转嫁给平台商家和骑手的做法。中国政法大学专家在征求意见阶段指出，禁止强制商家参加补贴或分摊成本，意在保障平台内商家的自主经营权（tool-3-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cbgc.scol.com.cn/news/7681452">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见|川观新闻</a></li>
<li><a href="https://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>
<li><a href="https://www.chinanews.com.cn/sh/2026/06-18/10642854.shtml">如何保障 商 家 、 骑 手 合法权益 未来还能否领到 外 卖 红包 专 家 解读-中新网</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#food delivery platforms`, `#platform economy`, `#fair competition`, `#merchant and rider costs`

---

<a id="item-finance-news-3"></a>
### [工信部、市场监管总局现场督导比亚迪、赛力斯等企业账期管理](https://telegram.me/zaihuapd/46104) ⭐️ 7.0/10

工信部会同市场监管总局近期赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导优化供应商账期，调查货款支付方式、管理机制和实际付款周期。工信部表示，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的方式，常态化评估汽车和动力电池企业账款支付情况。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 《保障中小企业款项支付条例》规定，机关、事业单位和大型企业对上游供应商的应付账期不得超过 60 天。2026 年 9 月，工信部与市场监管总局又发文，要求大型汽车企业及其控股子公司自交付之日起 60 日内以现金向中小企业付款，并加大对故意拉长账期企业的执法惩处力度。

**「影响」** 对上游中小供应商而言，付款周期缩短会直接改善其现金流；对整车和动力电池企业而言，常态化的政府督导、第三方调研评估和结果公开，意味着付款安排要接受更持续的外部审视。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_c68ae763f7df40f39afa0bb4e1c41bc5.html">工业和信息化部办公厅 市场监管总局办公厅 关于推动汽车企业规范供应...</a></li>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_17513333f77d471da3e483464ba697c1.html">工业和信息化部相关负责人就《关于推动汽车企业规范供应商账款支付 优...</a></li>
<li><a href="https://news.qq.com/rain/a/20250721A02TMZ00">靴子落地，“60天账期”对供应链意味着什么？_腾讯新闻</a></li>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_63cf78ae055b4560b9e2713cc4a79c29.html">工业和信息化部相关负责人就《关于开展汽车企业供应商账款支付调研评...</a></li>
<li><a href="https://www.yicai.com/news/103513897.html">工信部、市场监管总局组织开展推动汽车、动力电池企业优化账期管理专...</a></li>

</ul>
</details>

**标签**: `#China auto industry`, `#supplier payment terms`, `#regulatory enforcement`, `#battery supply chain`, `#industrial policy`

---
{% endraw %}
