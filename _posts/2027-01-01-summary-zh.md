---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 52 条内容中筛选出 18 条重要资讯。

---

**AI Agent**
1. [unkernel：将 Linux 内核编译为 WebAssembly 的微虚拟机](#item-agents-1) ⭐️ 6.0/10

**AI 编程工具**
1. [Codex 桌面版关闭分析仍上传本地代码](#item-coding-1) ⭐️ 8.0/10
2. [Fil-C 分支扩展至 Debian 多 ABI 与 CI 测试](#item-coding-2) ⭐️ 7.0/10

**GitHub 热门开源项目**
1. [MinerU：把复杂文档转为 LLM 就绪的 Markdown/JSON](#item-trending-1) ⭐️ 9.0/10
2. [Firecrawl 日榜高增：为 AI 智能体接入网络与知识库](#item-trending-2) ⭐️ 9.0/10
3. [agent-sprite-forge：用 agent skills 生成可玩的 2D 浏览器游戏](#item-trending-3) ⭐️ 8.0/10
4. [KeygraphHQ/shannon：AI 驱动的 Web 应用与 API 渗透测试工具](#item-trending-4) ⭐️ 8.0/10
5. [soxoj/maigret：跨约 3 万网站检索用户名的 OSINT 工具](#item-trending-5) ⭐️ 8.0/10
6. [raea：用 TypeScript 在本机 GPU 渲染视频、动效与 3D 的 AI 引擎](#item-trending-6) ⭐️ 8.0/10
7. [Hatchet：Go 编写的后台任务与持久化工作流编排引擎](#item-trending-7) ⭐️ 8.0/10
8. [字节开源长时程 SuperAgent 框架 deer-flow](#item-trending-8) ⭐️ 8.0/10
9. [多模态助手 MiniCPM-o 登上 GitHub 日榜](#item-trending-9) ⭐️ 8.0/10
10. [nv-uefi-unlocker：在驱动加载前解锁 NVIDIA 显卡功能](#item-trending-10) ⭐️ 7.0/10
11. [mattpocock/skills：源自个人 .agents 目录的编码代理技能集](#item-trending-11) ⭐️ 6.0/10

**大模型动态**
1. [llama.cpp v1.3.0 扩展模型与多模态支持并新增磁盘 MoE 缓存](#item-models-1) ⭐️ 8.0/10
2. [River AI 开源 2.66T 参数基础模型 River-1-Base](#item-models-2) ⭐️ 8.0/10
3. [Grok 5 与 River-1-Base 同日公布训练细节](#item-models-3) ⭐️ 8.0/10
4. [Claude Desktop 被指经 anthropic.com 子域向 Sift 发送明文聊天标题](#item-models-4) ⭐️ 7.0/10

---

## AI Agent

<a id="item-agents-1"></a>
### [unkernel：将 Linux 内核编译为 WebAssembly 的微虚拟机](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 6.0/10

由 Nitro、H3 和 UnJS 的创建者或维护者 Pooya Parsa 开发的 unkernel，把真实 Linux 内核编译成 WebAssembly；其 Rust/Python 包 unkernel-rs 可借助 Wasmtime 运行 Linux 7.x 微型虚拟机。Simon Willison 用一条 uv 命令调用 Vm\(\).shell 执行 uname -a，得到了 Linux 7.3.4+ aarch64 的实际输出，表明该封装目前可以执行命令。项目于 11 月发布并已有较多活动，既能在浏览器中运行，也被作者看好作为服务端代码沙箱；服务端隔离效果尚无测试结论。

rss · Simon Willison · 12月31日 23:47

**「技术背景」** Simon Willison 早先试验的 v86 在 WebAssembly 中模拟整台计算机，而 unkernel 让编译为原生 WASM 的 Linux 内核直接处理系统调用，并以更小、更快的方式运行 Linux。外部项目 computerplease 已把它用于 Cloudflare Durable Objects 中的持久化 Alpine Linux 微型虚拟机，由 kwemu 模拟 aarch64、SQLite 保存磁盘，为这种内核级 WASM 方案提供了具体的服务端用法示例。

**「实际影响」** 对需要执行不可信代码的服务端或自动化开发者，unkernel-rs 提供了从 Python/Rust 通过 Wasmtime 启动完整 Linux 微型虚拟机的路径，比整机模拟更轻；但源文没有提供隔离性、逃逸防护或多租户测试数据，在把它当作安全边界前应独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://computerplease.dev/">Computer, please. — computerplease.dev</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux sandbox`, `#code execution`, `#Wasmtime`, `#automation infrastructure`

---

## AI 编程工具

<a id="item-coding-1"></a>
### [Codex 桌面版关闭分析仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

OpenAI 的 Codex 桌面应用被指在关闭训练数据使用和分析遥测后，仍将本地代码改动——包括 .env.local 等未跟踪文件——发送到 OpenAI 服务器。OpenAI 的 Tibo Sottiaux 在回应中确认，这是 6 月引入的 Codex 应用缺陷，导致每轮对话后发送本地代码改动；但他强调，训练数据选择退出在服务器端强制执行，本案中该设置得到了遵守。根据 GitHub issue \#71902，上传内容为原始 Git diff，未做文件名过滤或密钥脱敏。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Codex 是 OpenAI 的编码代理，提供桌面应用与 CLI 等使用入口。在 AI 编码工具中，遥测/分析开关与模型训练数据使用通常是两项独立控制；GitHub issue \#71902 记录了 Codex 桌面版在关闭分析后仍发送原始 Git diff（含 .env.local 等未跟踪文件）的问题。

**「影响」** 对在含敏感文件的工作区使用 Codex 桌面版的开发者，这一缺陷意味着即使关闭分析，.env.local 等未跟踪文件仍可能随 Git diff 发送到 OpenAI 服务器；由于没有文件名过滤或密钥脱敏，开发者应检查并轮换可能已暴露的凭据。

**「社区讨论」** 评论中，amluto 对上传内容包含未跟踪文件且没有文件名过滤或密钥脱敏表示担忧；otsaloma 指出近期类似问题似乎都发生在桌面应用而非 CLI，并追问 CLI 是否本质上更安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics disabled...</a></li>
<li><a href="https://openai.com/codex/">Codex | AI Coding Partner from OpenAI | OpenAI</a></li>

</ul>
</details>

**标签**: `#codex`, `#privacy`, `#coding-assistant`, `#telemetry`, `#security`

---

<a id="item-coding-2"></a>
### [Fil-C 分支扩展至 Debian 多 ABI 与 CI 测试](https://fil-c.org/forks) ⭐️ 7.0/10

根据评论，Fil-C 的分支正在面向不同发行和打包方式发展：Filnix 提供 Nix 构建拆分，Filian 则向 Debian 13 添加 amd64filc0 包，使 Fil-C 能在多 ABI 打包中与其他 ABI 共存。评论者报告，Filnix 已在 InterNetNews（INN）的 CI 中充当“快速 valgrind”，并偶尔捕获 clang sanitizer 漏掉的运行时错误。Filian 的 Debian 打包被认为有利于共存，但在所需库的二进制包尚未跟上时，测试 nanofil 等暂存分支仍有人选择 Filnix。

hackernews · pizlonator · 12月31日 21:41 · [社区讨论](https://news.ycombinator.com/item?id=51139180)

**「背景」** Fil-C 是 Filip Pizlo 的内存安全 C/C++ 实现；Filnix 是围绕它构建 Linux 软件的一个实验性仓库，也收录了小型编译器 nanofil。按 Filnix 文档，nanofil 生成面向 Fil-C 内存安全 ABI 的 x86-64 代码，因此其目标文件可与 filcc 的产物链接。

**「影响」** 对于想在 CI 中增加内存错误检测的 C/C++ 项目，Fil-C 分支目前更像是 sanitizer 的补充工具而非直接替代；落地前需要确认发行版的多 ABI 打包和依赖库覆盖是否满足构建需求。

**「社区讨论」** 评论对 Fil-C 鼓励其他人分叉的态度表示赞赏，认为不同实现并存是健康的。除 INN 的 CI 经验外，还有用户询问 Gentoo 何时提供 Fil-C 构建，说明发行版集成仍是实际需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://filnix.org/">Filnix</a></li>
<li><a href="https://filnix.org/nanofil/">nanofil · Filnix wiki</a></li>

</ul>
</details>

**标签**: `#Fil-C`, `#memory safety`, `#C/C++ toolchain`, `#CI testing`, `#package availability`

---

## GitHub 热门开源项目

<a id="item-trending-1"></a>
### [MinerU：把复杂文档转为 LLM 就绪的 Markdown/JSON](https://github.com/opendatalab/MinerU) ⭐️ 9.0/10

MinerU 是 opendatalab 的 Python 项目，出现在 GitHub 每日趋势榜，累计获得 90,655 颗星、当日新增 968 颗星。它面向 PDF、Office 等复杂文档，将其转换为可供大语言模型（LLM）和代理工作流使用的 Markdown 或 JSON。本次来源未提供许可证信息和具体版本说明，可用性仍需以仓库当前信息为准。

github · opendatalab · 1月1日 03:32

**「背景」** 处理这类文档的难点在于版式、表格、公式和扫描件往往无法直接转成保留结构的文本。项目文档称 MinerU 可读取 PDF/OFD、Microsoft Office、WPS Office、OpenDocument、Apple iWork、LaTeX、EPUB 及网页文档，对扫描件和图片执行 OCR，并可将内容转为 Markdown 或结构化 JSON；文档还提到其能抽取图表与公式，并把跨页文本和表格连接起来，同时提供网页演示和 Colab 演示。

**「影响」** 对需要把复杂 PDF 和 Office 文档送入 LLM 或代理流水线的开发者而言，直接价值在于获得保留结构的 Markdown/JSON 输入；若准备部署，应先核实项目许可证，因为本次趋势榜来源未给出许可条款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/opendatalab/MinerU">GitHub - opendatalab / MinerU : Transforms complex documents like...</a></li>
<li><a href="https://opendatalab.github.io/MinerU/">MinerU - MinerU</a></li>

</ul>
</details>

**标签**: `#document-parsing`, `#pdf-to-markdown`, `#llm-data`, `#python`, `#agentic-workflows`

---

<a id="item-trending-2"></a>
### [Firecrawl 日榜高增：为 AI 智能体接入网络与知识库](https://github.com/firecrawl/firecrawl) ⭐️ 9.0/10

GitHub 日榜上的 firecrawl/firecrawl 是一个以 TypeScript 编写的项目，当前总星数 227,450，今日新增 1,189 星。项目自述为"知识基础设施"，用于把 AI 智能体连接到网页，以及其称为 Alexandria 的"其他一切内容"库。该条目只给出定位描述与语言、星标数据，未列出具体功能细节，也未说明开源许可证条款。

github · firecrawl · 1月1日 03:32

**「背景」** Firecrawl 官网自述其为开源的知识基础设施，连接 AI 智能体与网络及 Alexandria 库（tool-2-1）。Alexandria 被描述为把 Firecrawl 索引、官方 API、授权发布方和站点专用连接器汇集在一起的库，其文档页面称使用资格需先与 Firecrawl Feedback Assistant 完成一次"高信号"访谈（tool-2-2、tool-2-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.firecrawl.dev/">Firecrawl | Knowledge Infrastructure for AI Agents</a></li>
<li><a href="https://docs.firecrawl.dev/features/alexandria">Alexandria | Firecrawl</a></li>
<li><a href="https://www.firecrawl.dev/alexandria">Alexandria - a knowledge library for AI agents | Firecrawl</a></li>

</ul>
</details>

**标签**: `#web-scraping`, `#ai-agents`, `#knowledge-infrastructure`, `#typescript`, `#data-access`

---

<a id="item-trending-3"></a>
### [agent-sprite-forge：用 agent skills 生成可玩的 2D 浏览器游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 8.0/10

GitHub 仓库 0x0funky/agent-sprite-forge 用 Python 收录了一组 agent skills，可把一个请求转为 2D 游戏角色、动作、地图，以及按仓库描述“现在还能生成可直接在浏览器里游玩”的完整游戏。该项目登上 GitHub 每日热门榜，累计 16,043 星，当天新增 1,260 星；需注意当日新增与累计星数是两个不同指标。

github · 0x0funky · 1月1日 03:32

**「背景」** Agent skills 指给编码智能体加载的可复用能力包，用来把某类重复任务（这里是 2D 游戏素材制作）交给智能体执行。该仓库早期只覆盖角色、动作和地图等美术资产，仓库描述明确称现在扩展到完整的浏览器可玩游戏。

**「影响」** 对想快速验证玩法的独立开发者和原型制作团队来说，这意味着可以用同一套技能从素材生成一路做到可运行的网页原型；但仓库给出的信息未涉及生成素材的质量、许可条款或与具体引擎的兼容性，因此更适合当作原型辅助手段，在生产资产流程中采用前需要自行验证。

**标签**: `#agent skills`, `#2D game art`, `#game prototyping`, `#browser games`, `#Python`

---

<a id="item-trending-4"></a>
### [KeygraphHQ/shannon：AI 驱动的 Web 应用与 API 渗透测试工具](https://github.com/KeygraphHQ/shannon) ⭐️ 8.0/10

Shannon 是一个用 TypeScript 编写的 AI 渗透测试工具，面向 Web 应用及其底层 API：它会分析项目的源代码，识别攻击向量，然后实际执行漏洞利用，以验证问题是否真实存在，目标是让漏洞在进入生产环境之前被发现。该仓库在 GitHub 每日趋势榜上获得 207 颗新星，累计星标为 56,044；这两个数字应当区分看待，前者是当天的增量，后者是长期累积的采用信号。上述信息仅来自仓库描述与趋势数据，具体的漏洞覆盖范围、部署方式和实际效果尚未经过独立验证。

github · KeygraphHQ · 1月1日 03:32

**「背景」** 传统扫描工具主要依赖黑盒探测或静态规则匹配，通常只能给出可疑提示；Shannon 的做法是把源代码分析与针对运行中应用的实时利用结合起来，用实际利用成功来证明漏洞。据第三方目录站点的条目，该项目由 Keygraph 开发，并以 GNU Affero General Public License v3.0 发布。

**「影响」** 由于 Shannon 会对目标执行真实的漏洞利用，安全与开发团队在使用前需要确认自己有测试授权，并优先在隔离的预发布环境中运行，以免对生产系统或第三方资产造成实际影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ/shannon">GitHub - KeygraphHQ / shannon : Shannon is an AI pentester for web...</a></li>
<li><a href="https://github.day/resources/shannon">shannon : An AI -assisted security tester… | github .day</a></li>

</ul>
</details>

**标签**: `#security`, `#pentesting`, `#AI`, `#web-applications`, `#TypeScript`

---

<a id="item-trending-5"></a>
### [soxoj/maigret：跨约 3 万网站检索用户名的 OSINT 工具](https://github.com/soxoj/maigret) ⭐️ 8.0/10

开源 OSINT 项目 soxoj/maigret 登上 GitHub 每日趋势榜，今日新增 152 颗星，累计 43,019 颗星。该项目以 Python 编写，可按用户名在约 3 万个网站上检索并汇集公开账号线索，面向调查与隐私研究等用途；当前榜单信息未提供许可证或最新版本的功能细节。

github · soxoj · 1月1日 03:32

**「背景」** Maigret 延续了 Sherlock 这类按用户名批量检查网站公开账号的工具思路。据项目说明，它是 Sherlock 的易用分支，无需 API 密钥即可从网页收集公开信息，并支持通过 pip、Docker 或预编译的 Windows 程序运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/soxoj/maigret">GitHub - soxoj/maigret: ️♂️ Collect a dossier on a person ... Maigret: collect a dossier on a person maigret Releases by soxoj | Starstruk Maigret: 500 of 5,900 sites, and a database refreshed from GitHub Maigret OSINT: Find and Verify Public Username Leads ... maigret · PyPI</a></li>

</ul>
</details>

**标签**: `#OSINT`, `#username-search`, `#Python`, `#privacy`, `#investigation`

---

<a id="item-trending-6"></a>
### [raea：用 TypeScript 在本机 GPU 渲染视频、动效与 3D 的 AI 引擎](https://github.com/shinyobjectz/raea) ⭐️ 8.0/10

shinyobjectz/raea 是一个名为“Render Anything Engine”的 TypeScript 项目，在 GitHub 每日趋势榜上获得 318 颗今日新增星，累计 9,678 颗星。按仓库描述，用户只需告诉 AI 要做什么，它就能生成视频、动态图形、3D 与游戏，并采用 Solid 与 Three.js，在用户自己的 GPU 上本地渲染，支持 macOS、Linux 和 Windows。该条目只提供了简介与星数，许可证条款、功能深度和成熟度均未得到验证。

github · shinyobjectz · 1月1日 03:32

**「背景」** 检索到的仓库页面片段显示，raea 的着色器用 Slang 编写，并会查询本机硬件支持的能力，从而启用反射、玻璃、软阴影等光线追踪效果（\`tool-2-1\`）；文档片段则提到其画面以代码描述并由本机 GPU 渲染，但该片段同时出现 React 与 Rust + Bevy 字样，与趋势榜条目中的 Solid 和 Three.js 描述不一致，具体技术栈细节仍需以仓库为准（\`tool-2-2\`）。仓库还指向展示作品的媒体站，其中六个示例项目提供 Apache-2.0 源码，模型、贴图和声音素材则面向拥有免费 raea 账号的用户（\`tool-2-3\`）。

**「影响」** 对希望借助 AI 生成影片、广告或游戏的开发者而言，检索到的资料称 raea 提供逐帧确定性的执行结果，使其可在本机重复渲染同一段代码（\`tool-3-3\`）；项目自述称，一段代码就能在 0.8 秒内渲染 180 帧（\`tool-3-1\`），但这些性能数字出自项目方，未见独立测量，实际表现取决于本机 GPU。press kit 页面还称，用户可以直接用自己已在使用的 AI 来制作和修改作品（\`tool-3-2\`），这意味着工作流改动集中在现有 AI 工具，而不必切换到新编辑器，但该说法同样未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/shinyobjectz/raea">GitHub - shinyobjectz/raea: Render Anything Engine: tell your ...</a></li>
<li><a href="https://github.com/shinyobjectz/raea/tree/main/docs">raea/docs at main · shinyobjectz/raea · GitHub</a></li>
<li><a href="https://t.co/rFtklopLqv">GitHub - shinyobjectz/raea: Render Anything Engine: tell your ...</a></li>
<li><a href="https://raea.io/press/">Press kit · raea</a></li>
<li><a href="https://deepwiki.com/shinyobjectz/raea">shinyobjectz/ raea | DeepWiki</a></li>

</ul>
</details>

**标签**: `#ai-video-generation`, `#typescript`, `#threejs`, `#motion-graphics`, `#gpu-rendering`

---

<a id="item-trending-7"></a>
### [Hatchet：Go 编写的后台任务与持久化工作流编排引擎](https://github.com/hatchet-dev/hatchet) ⭐️ 8.0/10

Hatchet（hatchet-dev/hatchet）是一个用 Go 编写的编排引擎，面向后台任务、AI 代理和持久化（durable）工作流，近日出现在 GitHub 每日趋势榜上。该项目当前累计获得 8,802 颗星，当天新增 35 颗星；源码中未标明许可证条款。从热度信号看，它属于长期积累较大、单日增量温和的项目，适合按真实采用度而非短期爆发来评估。

github · hatchet-dev · 1月1日 03:32

**「背景」** 持久化工作流编排解决的是长时任务在进程崩溃、重启或网络中断后如何从中断点继续执行的问题：任务状态被记录在外部存储中，而不是只存在内存里，因此可以重试、恢复并保证步骤顺序。Hatchet 将这类能力与后台任务队列、AI 代理流程放在同一个 Go 引擎中，对应的是把“作业处理”和“多步骤状态机”合并到一套基础设施里的需求。

**「影响」** 对需要用 Go 编排长时后台任务或 AI 代理流程的团队来说，这个项目提供了一个可自行部署的候选方案。需要注意的是，本次提供的仓库信息没有给出许可证条款，因此在生产采用前应先核实许可类型，并确认它是否兼容现有技术栈的部署与运维方式。

**标签**: `#workflow-orchestration`, `#background-jobs`, `#durable-execution`, `#ai-agents`, `#golang`

---

<a id="item-trending-8"></a>
### [字节开源长时程 SuperAgent 框架 deer-flow](https://github.com/bytedance/deer-flow) ⭐️ 8.0/10

字节跳动的 Python 开源仓库 deer-flow 登上 GitHub 每日趋势，定位为可处理研究、编码和内容创作等长时程任务的 SuperAgent harness，任务耗时从数分钟到数小时不等。项目内置沙箱、记忆、工具、技能、子代理和消息网关，用于编排多步骤工作。该仓库累计获得 88,349 个星标，上榜当日新增 376 个星标。

github · bytedance · 1月1日 03:32

**「背景」** 据项目 GitHub 页面，deer-flow 的名称来自“Deep Exploration and Efficient Research Flow”，它基于 LangGraph 和 LangChain 构建。页面还说明，该框架开箱提供文件系统、记忆、技能和沙箱感知执行能力，并可规划任务及生成子代理来处理复杂多步骤任务。

**「影响」** 对开发者而言，这一仓库把文件系统、记忆、技能、沙箱和子代理编排等长时程代理所需组件打包在一起，可减少从零搭建基础框架的工作；不过现有说明主要列出功能，未提供性能或维护节奏信息，实际采用前仍需检查代码质量与更新情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/bytedance/deer-flow">GitHub - bytedance/deer-flow: An open-source long-horizon ...</a></li>
<li><a href="https://github.com/bytedance/deer-flow?lid=WI6ExuQ4p07EhJXV">GitHub - bytedance/deer-flow: An open-source long-horizon ...</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#agent-framework`, `#python`, `#open-source`, `#github-trending`

---

<a id="item-trending-9"></a>
### [多模态助手 MiniCPM-o 登上 GitHub 日榜](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 8.0/10

OpenBMB 的 Python 多模态项目 MiniCPM-o 进入 GitHub 每日趋势榜，项目定位为“边思考边行动”的视觉、听觉与语音交互助手。页面显示其累计获得 28,091 颗星，今日新增 213 颗星；这些数字反映关注度，并不等同于已披露的性能表现或版本更新。当前条目未提供近期改动、基准测试或许可证细节。

github · OpenBMB · 1月1日 03:32

**「背景」** MiniCPM-o 属于 OpenBMB 的多模态模型系列；外部资料显示，较早发布的 MiniCPM-o 4.5 是 9B 参数、基于 Qwen3-8B 的模型，Hugging Face 上还可见 MiniCPM-o 5.5 的模型页面。当前仓库条目本身没有说明它对应哪个具体版本或带来了哪些新改动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/openbmb/MiniCPM-o-5_5">openbmb / MiniCPM - o -5_5 · Hugging Face</a></li>
<li><a href="https://chats-llm.com/en/blog/mini-cpm-o-4-5-release">MiniCPM - o 4.5: 9B Multimodal AI Model Release | Chat LLM</a></li>

</ul>
</details>

**标签**: `#multimodal-ai`, `#python`, `#ai-assistant`, `#openbmb`, `#github-trending`

---

<a id="item-trending-10"></a>
### [nv-uefi-unlocker：在驱动加载前解锁 NVIDIA 显卡功能](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

Rust 项目 physicsdolphin/nv-uefi-unlocker 登上 GitHub 每日趋势榜，仓库累计获得 7,917 颗星，当日新增 1,774 颗星。根据项目描述，它是一个在显卡驱动加载前运行的 UEFI 层 NVIDIA GPU 解锁工具，声称能够解锁 Resizable BAR、GPC/TPC 等功能，面向 Windows、Linux、Hackintosh 以及所有支持 EFI 启动的系统，并已在多数 RTX 20、RTX 30、RTX 40 和 GTX 16 系列显卡上验证。需要说明的是，这些解锁效果和兼容性都来自项目自述，并非独立测试结果。

github · physicsdolphin · 1月1日 03:32

**「使用前提」** 这类工具会在操作系统加载显卡驱动前运行。项目 README 说明，NVIDIA 固件并不随仓库分发；安装脚本会下载指定版本，校验后生成所需文件，并要求用户准备一个 FAT32 U 盘，同时备份其中的文件。仓库另外提供 ssdiag 工具：它可以在 Windows 中读取 EFI 解锁阶段涉及的 NVIDIA 寄存器，并且在 Ampere/Ada 显卡上，如果 FEAT PLM 门仍然开启，它无需重启即可恢复 SS 覆盖。

**「适用范围与风险」** 对于仍在使用 RTX 20 或 GTX 16 系列显卡的用户，这个项目提供了一条在 NVIDIA 官方支持范围之外尝试 Resizable BAR 的途径；不过公开报道指出，NVIDIA 从 Ampere（RTX 30 系列）起才官方支持 ReBAR，为 Turing 显卡实现这一功能依赖于非官方修改，而固件或 BIOS 修改也伴随稳定性风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/tools/ssdiag/README.md">nv - uefi - unlocker /tools/ssdiag/README.md at main...</a></li>
<li><a href="https://grokipedia.com/page/NvStrapsReBar">NvStrapsReBar — Grokipedia</a></li>
<li><a href="https://www.pcguide.com/news/a-new-mod-adds-resizable-bar-support-for-gtx-16-and-rtx-20-gpus-with-a-risk/">A new mod adds Resizable BAR support for GTX 16 and RTX 20 ... Older GeForce cards get ReBAR support with new mod - PCWorld NVIDIA Resizable BAR Firmware Update Tool Enabling ReBAR in UEFI: Compatibility, Mods, and Risks Unofficial Resizable BAR support for Nvidia Turing graphics</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPUs`, `#Rust`, `#GPU modding`, `#firmware`

---

<a id="item-trending-11"></a>
### [mattpocock/skills：源自个人 .agents 目录的编码代理技能集](https://github.com/mattpocock/skills) ⭐️ 6.0/10

mattpocock/skills 是一个以 Shell 编写的 GitHub 仓库，作者 mattpocock 将其描述为“给真正工程师的技能”（Skills for Real Engineers），内容直接取自他日常使用的 .agents 目录。该仓库目前显示总星标 363,689、单日新增 1,489，出现在 GitHub 每日趋势榜上。来源本身没有列出具体包含哪些技能、如何安装或许可条款，这些信息需查看仓库文档确认。

github · mattpocock · 1月1日 03:32

**「背景」** agent skill 是一类供编码代理读取的可复用指令文件，用来让代理按照使用者既定的流程工作。作者在仓库说明中强调，这些技能是他每天做真实工程时使用的，而非“vibe coding”；他认为 GSD、BMAD、Spec-Kit 这类方法试图接管整个流程，代价是使用者失去控制、流程中的问题也更难排查。据第三方目录站介绍，该仓库以 Shell 编写，归入 Agent Skills &amp; Plugins 类别，采用 MIT 许可证。

**「影响」** 使用者可以执行 \`npx skills @latest add mattpocock/skills\` 进行安装，并用 \`-a\` 指定目标代理（cursor、opencode、devin、windsurf、amp、pi），省略 \`-a\` 则会进入交互选择。作者的动机很具体：能大幅加速编码的代理也会加速软件熵增，使代码库的复杂度以前所未有的速度上升。据 skills.sh 统计，作者在 11 个仓库中共发布了 155 个 agent skills，都可通过 skills CLI 安装到 Claude Code、Cursor 等代理；因此需要挑选自己需要的部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/mattpocock/skills">GitHub - mattpocock/skills: Skills for Real Engineers ...</a></li>
<li><a href="https://ai-tldr.dev/tools/mattpocock-skills/">Matt Pocock Skills: Skills for Real Engineers (Agent Skills)</a></li>
<li><a href="https://www.skills.sh/mattpocock">mattpocock — Agent skills</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#coding agents`, `#developer tools`, `#Shell`, `#GitHub trending`

---

## 大模型动态

<a id="item-models-1"></a>
### [llama.cpp v1.3.0 扩展模型与多模态支持并新增磁盘 MoE 缓存](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) ⭐️ 8.0/10

llama.cpp 发布 v1.3.0，新增对 Aion Instruct、Quark、Mistral NemoChonk Nano/Flash、GLM-5.4、MiniCPM-o 5.5、Granite Docling V2、Glimmer 1.5 及 HY4 Flash DFly2 草稿等模型和架构的支持，并将 ggml 更新至 v1.4.0。该版本为 MoE 缓存增加磁盘后备的主机层、预热和自动 \`--moe-cache-fit\`，同时加入可选 BF16 激活、基于映射文件的稀疏 KV 卸载和服务器端持久化提示缓存。服务侧新增以服务模式支撑 \`llama serve\`、共享前缀与统一 KV 抢占调度及日志流租约等能力，并扩展多模态批处理、视频模板和服务器 API；预分词改用专用 BPE 引擎替代 \`std::regex\`，以改善 Unicode 支持并减少与 HF 的分词差异。上述内容均为官方发布说明，未包含独立基准或第三方验证结果。

github · github-actions\[bot\] · 12月31日 14:33

**「背景」** MoE 模型每次前向只激活部分专家，但全部专家权重仍需可访问，因此把专家权重按需缓存到主机内存或磁盘等存储层级，是在显存和主机内存受限时运行大模型的关键手段。llama.cpp 是基于 ggml 的开源 LLM 推理实现，其 MoE 缓存机制负责在模型权重与计算设备之间管理这类专家数据。

**「影响」** 对通过 \`llama.h\`、\`mtmd.h\` 或服务器接口集成的开发者，若要启用新增的 BF16 激活、主机 MoE 缓存、稀疏 KV 卸载、磁盘缓存和统一 KV 抢占等参数与选项，需要同步头文件和客户端定义。现有部署能否无改动升级，发布说明未给出兼容性承诺或迁移说明。

**标签**: `#llama.cpp`, `#LLM inference`, `#MoE caching`, `#multimodal`, `#server APIs`

---

<a id="item-models-2"></a>
### [River AI 开源 2.66T 参数基础模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 已在 Hugging Face 上发布 River-1-Base，一个总参数达 2.66 万亿的开放权重基础模型，采用要求下游模型在名称中保留“River”的宽松许可证。公告未提供基准测试结果、架构细节、训练数据或完整许可文本，因此参数规模与许可条件目前仍属厂商公告层面。发布同时附带一项以共享自身模型 trace 为条件的免费调用方案：用户可在共享 trace 期间免费使用 Kimi 3.1 Pro 与 DeepSeek V4.1 Flash。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River-1-Base 是预训练基座检查点，不是指令微调或对话模型，模型卡建议用原始文档和代码补全提示来评测，并按评测协议使用显式的 \[BOS\] token（ID 128000）。厂商称它采用稀疏设计，每个 token 只激活 52.8B 参数（约 50 倍稀疏度），原生支持 1M token 上下文，并以 River Open Model License 发布于 Hugging Face；另有报道称其在 2,304 块 GB300 GPU 上取得 57.3% MFU。

**「影响」** 接受免费调用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的用户需要先判断哪些对话或代码内容适合作为 trace 交出，再决定是否换取免费额度。对下游团队而言，许可证要求衍生模型保留“River”名称，这会影响品牌命名与许可合规安排，想改名发布自研模型的做法将受限。

**「社区讨论」** 有评论者询问 2.66T 参数是否是目前最大的开放权重模型，并提到其他前沿模型的参数量并未公开；也有人认为强制保留“River”名称可以避免下游把基座改名后当作自研模型发布的观感问题。另有开发者表示，trace 共享是一项知情选择，愿意用部分不敏感的对话换取免费的模型服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**标签**: `#open-weights`, `#base-model`, `#model-release`, `#licensing`, `#hugging-face`

---

<a id="item-models-3"></a>
### [Grok 5 与 River-1-Base 同日公布训练细节](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

SpaceX Super Intelligence 在 2026 年最后一天宣布 Grok 5 进入封闭测试，并披露其为一个 1.8 万亿参数的循环 Transformer（looped transformer），使用 10 万亿 token、在 22 万块 NVIDIA GPU 上训练 11 天，采用新的 C++ 技术栈；训练期间 GB300 NVL72 机架的功耗中位数为额定 136 千瓦的 86%。公司内部基准称其在 SpaceX/Tesla 的真实工程任务上超过所有公开模型，但第三方 Artificial Analysis 给出的 Intelligence Index 分数为 60，与 Gemini 4 Neon 持平，落后于 OpenAI 和 Anthropic 的最佳模型，比前代 Grok 4.7 高 25 分。同日，前 xAI 联合创始人 Igor Babuschkin 领导的 River 发布 River-1-Base：一个 2.66 万亿参数、每 token 激活 52.8B、100 万上下文窗口的开放权重模型，团队 4 人约 60 天在 GB300 上完成，耗用约 138 万 GB300 GPU 小时，按 5.45 美元/小时的示例市场价估算约 750 万美元（稳态速度下约 600 万美元）；权重约 5.32TB，许可要求下游模型名称包含“River”。Simon Willison 表示，他自己尚未能试用这两款模型，正在等待 River-1 的指令微调版本登陆 OpenRouter。

rss · Simon Willison · 12月31日 23:33

**「背景」** Artificial Analysis 的模型页显示，Grok 5 支持文本和图像输入、输出文本，上下文窗口为 500k tokens，并指出其单任务速度低于平均水平且输出较冗长。第三方介绍称，River-1-Base 是采用混合专家（MoE）架构的基础检查点（base checkpoint），权重可下载，但许可为自定义条款、检查点约 5.3TB。

**「影响」** 对想直接部署 River-1-Base 的团队，需要处理约 5.32TB 的权重，并遵守下游模型名称包含“River”的许可条款；同时它是基座检查点，实际使用前可能需要指令微调或等待指令版本。外部开发者目前也无法直接访问处于封闭测试中的 Grok 5。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/grok-5">Grok 5 Models - Intelligence , Performance... | Artificial Analysis</a></li>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>

</ul>
</details>

**标签**: `#grok-5`, `#frontier-models`, `#model-release`, `#benchmarks`, `#training-compute`

---

<a id="item-models-4"></a>
### [Claude Desktop 被指经 anthropic.com 子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

研究者 David Bellamy 在 GitHub 发布证据仓库，声称 Claude Desktop 通过 s-cdn.anthropic.com 这一 anthropic.com 子域，向第三方欺诈检测公司 Sift 发送明文私人对话标题、Claude 账户 ID、具体聊天 URL 和 Mac 硬件指纹。其依据是本机缓存中数百次后台请求，其中包含个人健康查询等敏感标题；这些是研究者单方面公布的材料，所给信息中没有 Anthropic 的回应或独立审计结论。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是第三方欺诈检测与风控服务；该仓库展示的是研究者从 Claude Desktop 本地缓存中提取的原始证据。Tom's Hardware 的报道称，相关遥测还包括时间戳和聊天 URL，且据称企业客户也未获豁免。

**「影响」** ZeroHedge 的报道称，有人独立比对了 Anthropic 服务器上的 Claude Desktop 20.3155.1 与 20.3155.2，发现 Umber Finch（255,597 字节）已被移除，但与 Sift 及 Glistening Summit 相关的 9 个 JS 文件完全未变。对担心该遥测的用户而言，升级到 20.3155.2 并不能证明 Sift 相关代码已被移除，仍需检查实际构建或网络请求。

**「社区讨论」** 在 Hacker News 讨论中，一名自称前 Sift 员工的评论者解释，付费客户会设定欺诈标记阈值，系统可能据此要求额外身份验证；另有评论者质疑为何会将含个人健康查询的明文对话标题发送给第三方，并主张只要存在遥测就应假定所有数据都会被收集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers">Anthropic Ripped Out Claude &#x27;s Secret Scanner... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#Claude Desktop`, `#security`, `#data leakage`

---
{% endraw %}
