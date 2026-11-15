# Bingsong (Benson) Zhao — Personal Academic Website

## 1. 网站建设指南（Website Development Guide）

### 1.1 网站目标

建立一个免费的、长期维护的英文个人学术主页，用于介绍个人学术背景、研究方向、研究成果与研究资源，促进学术交流、潜在合作，并服务于未来的博后申请和求职。

### 1.2 整体结构与设计原则

网站固定为五个一级模块，导航顺序如下：

```text
Home | Research | Publications | Projects | Resources
```

- 整体简洁、直接、专业，以文字和清晰的内容层次为主。
- 一级页面让访问者快速浏览；研究项目的详细介绍、图文展示、实验体验和工具试用通过明确的链接进入独立页面。
- Research 页面例外：每个研究主题本身配一张图片、一个标题和一小段介绍。
- 不在首页或项目清单堆放大型图片、复杂互动、装饰性卡片或动画。保留适度留白，优先保证阅读和导航效率。
- 采用原版白底、深灰文字、低调蓝色链接的极简样式；当前不采用绿色主题。
- 网站正文以英文为主；本建设指南可使用中文，方便后续共同维护。
- 各模块相互链接，但避免重复维护相同内容。

### 1.3 五个一级模块

| 模块 | 主要目的 | 基本形式 |
| --- | --- | --- |
| Home | 快速认识研究者 | 个人照片、基本信息、简短简介、CV 和账号链接 |
| Research | 理解长期研究方向 | 每个主题一张图片、一个标题、一小段介绍 |
| Publications | 快速查阅学术成果 | 简单直接的标准文献清单 |
| Projects | 了解具体研究工作 | 简洁项目清单，点击进入图文详情、互动或论文 |
| Resources | 获取可直接使用的研究资源 | 分类清单，提供下载、访问或试用链接 |

#### 01. Home — 个人首页

**基本内容**

- 个人照片、姓名（Bingsong / Benson Zhao）、学校与学术身份。
- 简短的英文个人介绍和研究兴趣；强调核心学术定位，避免冗长的完整履历。
- 明确的 CV 链接，优先指向最新的正式 PDF；如需要，可同时保留网页版。
- GitHub、X（Twitter）、Google Scholar、ORCID、LinkedIn、Email 等个人学术和社交账号，按实际拥有并愿意公开的账号展示。
- 可选：一小段合作意向，以及少量重要学术动态或精选成果；不重复完整的研究项目、论文清单。

**展示形式**

照片与基本信息放在页面主要区域，其他内容以简洁的文字和链接呈现。CV 和常用账号应容易找到，不单独占用一级导航。

#### 02. Research — 研究主题

**基本内容**

介绍当前研究的几大长期方向，回答“我主要研究哪些科学问题”，而不是罗列具体的实验或论文。

每个研究主题包括：

1. 一张相关图片（优先使用自己的科研示意图、模型图或实验图）。
2. 一个英文主题标题。
3. 一小段英文介绍，说明核心研究问题、主要方法或研究目标。
4. 可选的相关 Projects 或 Publications 链接，供读者深入了解。

**展示形式**

采用统一、克制的图文排版，例如左侧图片、右侧标题和短段落；移动端改为上下排列。图片应服务于研究内容，而非纯装饰。

主题数量与分类暂不锁定，后续根据实际研究方向调整。当前可从 data-driven cognitive model discovery、computational decision-making、AI and individual differences 等方向开始整理。

#### 03. Publications — 学术发表

**基本内容**

完整维护公开的学术发表信息，按年份倒序排列。同行评议论文、预印本和其他公开学术成果可按需要分组，明确区分 published、accepted 和 preprint。

每条文献包括：

- 论文标题、完整作者列表（个人姓名加粗）、年份、期刊或发表渠道。
- 文章链接（DOI、出版社页面或公开预印本）；有合适的公开 PDF 时提供 PDF。
- 可选：可展开的 Abstract、BibTeX、相关 Project、Code 或 Data 链接。

**展示形式**

采用紧凑、直接、易于浏览的文献清单，不使用大幅论文封面图、复杂卡片或长篇项目介绍。不为了填充内容而公开未发表、未授权或状态未确认的材料。

#### 04. Projects — 研究项目

**基本内容**

以具体研究项目为单位，介绍实际开展的研究工作。与 Research 的长期主题区分开来：一个主题可包含多个项目，一个项目也可以关联多个主题。

项目清单中的每项包含：

- 项目名称和一句话简介。
- 适当的研究状态（如 ongoing、completed、published），避免将未公开成果误写为已发表。
- Project Details 链接；有适合的交互内容时，提供 Interactive Demo / Try Experiment / Try Tool 链接。
- 已发表或已有公开预印本的项目，提供 Paper / Preprint 链接；有公开代码或数据时提供相应链接。

项目详情页面可包含：

- 研究背景、研究问题、方法与实验设计。
- 科研流程图、实验图示、模型图、结果图及必要说明。
- 主要发现、个人贡献、合作者，以及相关论文和公开资源。
- 一个或多个可操作的交互入口，例如在线实验、模型参数滑块、交互式可视化或工具试用。

**展示形式**

一级 Projects 页面保持简洁清单，使用小型文字链接或按钮进入详情。丰富图文和互动集中于独立的项目详情页或 Demo 页面，不强迫所有访问者运行交互内容。

交互内容应优先选择能帮助理解科学问题的项目，不要求每个项目都开发 Demo。教学示例应注明是示意或模拟，不与真实实验结果混淆。公开实验体验默认不收集参与者数据。

当前已有的交互原型：Latent Rotation Explorer 和 Information Search Experiment。后续可扩充，但不属于第一版必做范围。

#### 05. Resources — 研究资源

**基本内容**

集中提供自己愿意对外分享、其他研究者能够直接使用的资源，例如：

- Software & Code：研究软件、模型拟合或分析工具、公开代码。
- Data & Benchmarks：可公开的数据集、模拟数据及 benchmark。
- Interactive Tools：可独立试用的模型模拟器、可视化工具。
- Tutorials & Notes：研究方法、建模教程、技术笔记。
- Research Materials：可公开的实验范式、程序、研究材料。

每项资源提供名称、简短用途介绍和明确的访问、下载或试用链接；必要时注明版本、使用说明及许可。

**展示形式**

按资源类别组织为简洁清单。暂时没有资源的类别不必展示空栏目。资源与具体 Projects 可以双向链接；同一个工具使用同一个真实入口，不重复开发或维护。

### 1.4 全站公共元素与模块关联

- 顶部导航固定五个一级模块；姓名或站点名称返回 Home。
- 个人账号：主要入口在 Home 的个人信息区域，必要时在全站页脚重复 GitHub、X、Email 等常用链接；仅展示真实、已确认、适合公开的账号地址。
- CV 不作为独立一级导航模块，而是 Home 的明确入口。
- Research → Projects → Publications / Resources：主题关联具体项目，项目关联论文、代码、数据和互动工具。
- Publications → Projects：论文可链接到对应项目的深入介绍。
- Resources → Projects：资源可关联其研究背景；通用工具也可直接从 Resources 访问。
- 详情页面提供返回项目清单的链接，保持导航一致。

### 1.5 后续建设与内容维护

本指南是网站内容结构和展示形式的基础约定，而非对所有具体内容的最终定稿。后续逐项完善个人介绍、正式照片与 CV、研究主题分类、完整文献清单、项目描述、资源清单及社交账号地址。

每次更新时，保持五个一级模块不变（除非明确决定调整），并优先保证信息准确、真实链接有效、桌面和移动端易用。使用自己的真实科研图与可公开资料，不上传保密数据、私人仓库内容或未经授权的研究材料。

## 2. Technical notes

A minimal, dependency-free academic website with five main pages and individual project pages. All paths are relative so it works at a GitHub Pages project URL.

### Run locally

From the repository root:

```bash
python -m http.server 8000
```

Open http://localhost:8000/.

### Publish with GitHub Pages

1. Open Settings > Pages in this repository.
2. Under Build and deployment choose Deploy from a branch.
3. Select main and / (root), then Save.
4. Expected URL: https://bs-zhao.github.io/my-website/

### Update content

- `index.html`: biography, social links, portrait. The current photo is linked from the public CDM Lab website; replace with your preferred local photo in `assets/`.
- `research.html` and `assets/*.svg`: themes and conceptual diagrams.
- `publications.html`: selected publication records; complete and update as needed.
- `projects.html` and `project-*.html`: project list and details.
- `resources.html`: public tools and research materials.
- `cv.html`: provisional printable academic summary. Replace the home CV link with your full PDF when available.
- X profile link is intentionally not guessed. Replace the placeholder with the confirmed account URL. Add Google Scholar and LinkedIn if desired.
- `assets/style.css`: shared visual design.
- `demo-rotation.html` and `demo-search.html`: standalone educational demos; no data collection or server required.

The first release contains original conceptual illustrations and illustrative demos, not empirical figures or data. Review project status, titles, and content before sharing publicly. No private repository or unpublished manuscript is linked.
