# skillshub

AgentStation 技能（skill）仓库。每个 skill 是一个独立目录，可单独分发与下载。

## 目录结构

```
categories.json   # 必需：两级分类体系（一级分类 + 二级子标签），技能市场的分类筛选数据源
skills/
  <skill-name>/
    SKILL.md        # 必需：skill 的定义与说明（含 YAML frontmatter）
    avatar.png      # 必需：skill 的头像（位图，技能市场展示用）
    README.md       # 可选：额外说明
    scripts/        # 可选：脚本
    references/     # 可选：参考资料
```

其中 `<skill-name>` 用英文目录名（即 skill 的唯一标识 / 安装 key）。

## SKILL.md 约定

`SKILL.md` 以一段 YAML frontmatter 开头（用 `---` 包裹），随后是 skill 的正文说明。

```markdown
---
name: cloudstudio-deploy
title: 云工作室部署
title_en: CloudStudio Deploy
category: 软件研发与 IT
category_en: Software & IT
subcategory: DevOps
description: 部署静态站点到 CloudStudio 沙箱……
version: 1.0.0
author: csig-x2
license: Internal
allowed-tools: workbuddy_cloudstudio_deploy
---
# CloudStudio Deploy

……
```

### 字段说明

**必需字段（缺一技能市场将无法正确展示）：**

| 字段 | 含义 | 说明 |
| --- | --- | --- |
| `name` | skill 标识 | 英文目录名，通常与目录名一致 |
| `title` | 中文标题 | 技能市场卡片的主标题 |
| `title_en` | 英文标题 | 技能市场卡片的副标题 |
| `category` | 一级分类（中文） | 取值必须来自 `categories.json` 中的一级分类 |
| `category_en` | 一级分类（英文） | 对应 `categories.json` 的 `name_en` |
| `subcategory` | 二级分类 | 取值来自该一级分类下的二级子标签 |
| `description` | 简要描述 | 一段话说明 skill 的用途与触发场景 |

**可选字段：**

| 字段 | 含义 |
| --- | --- |
| `version` | 版本号 |
| `author` | 作者 |
| `license` | 许可证 |
| `allowed-tools` | 允许使用的工具 |
| `disable` | 是否禁用（`true` / `false`） |
| `disable-model-invocation` | 是否禁止模型自动调用 |

## 分类体系（categories.json）

两级分类体系的**唯一数据源**是根目录的 `categories.json`，技能市场据此展示一级 / 二级全部分类标签（含暂无 skill 的空分类）。

结构：

```json
[
  { "name": "软件研发与 IT", "name_en": "Software & IT", "subcategories": ["代码生成", "代码审查", "…"] },
  …
  { "name": "其他", "name_en": "Other", "subcategories": [] }
]
```

共 **21 个一级分类**（20 个业务分类 + 1 个「其他」用于归类不属于上述体系的 skill）：

| 一级分类（category） | category_en | 二级子标签（subcategory 可选值） |
| --- | --- | --- |
| 软件研发与 IT | Software & IT | 代码生成、代码审查、调试、测试、重构、架构设计、API 集成、DevOps、CI/CD、数据库、前端、后端、移动端、安全审计、技术文档 |
| 数据、AI 与算法 | Data, AI & Algorithms | 数据分析、SQL、数据可视化、BI、ETL、数据清洗、特征工程、模型训练、模型评估、MLOps、A/B 测试、统计建模、爬虫、知识图谱 |
| 科研与学术 | Research & Academia | 文献检索、论文摘要、引用管理、文献综述、实验设计、学术写作、同行评审、专利检索、基金申请、数据分析 |
| 写作与内容创作 | Writing & Content | 博客、文案、新闻稿、剧本、小说、诗歌、邮件、报告、摘要、润色、校对、改写、标题、SEO 内容、社交媒体帖 |
| 办公与生产力 | Office & Productivity | 日程管理、邮件处理、会议纪要、任务管理、笔记、知识管理、PPT、Excel、Word、PDF、表单、工作流自动化 |
| 商业、运营与项目管理 | Business & Project Management | 市场调研、竞品分析、商业计划、战略分析、流程优化、项目管理、产品管理、供应链、物流、采购、库存管理 |
| 金融与财会 | Finance & Accounting | 财务分析、会计、审计、税务、估值、投资、交易、风控、反洗钱、保险、理赔、银行、支付、加密货币 |
| 市场营销与销售 | Marketing & Sales | SEO、SEM、广告、社媒营销、邮件营销、内容营销、品牌、销售话术、线索挖掘、CRM、客户画像、渠道管理 |
| 客户服务与支持 | Customer Service | FAQ、工单分类、聊天机器人、语音助手、投诉处理、退货、升级处理、知识库、质检 |
| 人力资源与招聘 | HR & Recruitment | 招聘、简历筛选、面试、入职、培训、绩效、薪酬、员工关系、组织发展 |
| 法律、合规与安全 | Legal, Compliance & Security | 合同审查、法律研究、判例检索、合规检查、隐私、GDPR、安全审计、威胁建模、漏洞扫描、事件响应 |
| 设计与创意 | Design & Creative | UI/UX、平面设计、Logo、品牌、插画、头脑风暴、命名、配色、原型、设计评审 |
| 教育与培训 | Education & Training | K12、高等教育、语言学习、考试辅导、课程设计、题库、作业批改、学习计划、企业培训 |
| 医疗健康与生命科学 | Healthcare & Life Sciences | 诊断辅助、病历摘要、医学文献、药物发现、临床试验、健康咨询、心理支持、健身、营养、分诊 |
| 媒体、娱乐与游戏 | Media & Entertainment | 视频、音频、音乐、播客、字幕、剪辑、游戏 NPC、关卡设计、剧情、电竞、动漫 |
| 电商与零售 | E-commerce & Retail | 产品上架、评论分析、客服、推荐、定价、库存、物流、退货、广告、用户运营 |
| 翻译与本地化 | Translation & Localization | 翻译、校对、字幕、本地化、口译、术语管理、文化适配 |
| 生活、旅行与个人助理 | Lifestyle & Personal Assistant | 旅行规划、酒店、航班、烹饪、购物、比价、日程、理财、健康、育儿、宠物、家居 |
| 自动化、Agent 与工具调用 | Automation & Agent Tools | 浏览器操作、文件管理、网页抓取、API 调用、RPA、多步骤任务、工具调用、任务编排 |
| 行业垂直与公共部门 | Industry & Public Sector | 制造、能源、农业、政府、公共安全、非营利、房地产、交通、电信、网络安全 |
| 其他 | Other | （无预设子标签，用于归类不属于上述体系的 skill） |

## avatar.png 约定

每个 skill 需提供一个 `avatar.png`（位图头像，加载比 SVG 更快），技能市场用它作为卡片头像。推荐规格：

- 尺寸 `64 × 64`（PNG；可选 @2x `128 × 128` 高清图）
- 圆角彩色底 + 一个辨识度高的 emoji / 图标

### 头像如何提供（二选一）

1. **用 SVG 生成**：先按下面示例画一个 SVG，再把它栅格化导出为 `64 × 64` 的 PNG（可用 Chrome headless、ImageMagick、Figma / Sketch / 任意设计工具导出）。
2. **直接上传**：直接放一张 `64 × 64` 的 PNG（任何图像工具导出的位图即可），无需经过 SVG。

> 为什么用位图（`.png`）而非 SVG：SVG 每次列表渲染都要解析，加载偏慢；PNG 直接解码更快。

SVG 源文件示例（供「用 SVG 生成」方式参考）：

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" width="64" height="64">
  <rect width="64" height="64" rx="14" fill="#0EA5E9"/>
  <text x="32" y="33" font-size="30" text-anchor="middle" dominant-baseline="central">🚀</text>
</svg>
```

## 添加新 skill（必须提交的文件）

> **先读 [CONTRIBUTING.md](./CONTRIBUTING.md)**：本仓库只收录**专业且完整**的 skill，禁止只放简要说明/占位。不满足标准的不会合入。

每个 skill 至少提交 **两个文件**：

1. `skills/<skill-name>/SKILL.md` —— 含 `name` / `title` / `title_en` / `category` / `category_en` / `subcategory` / `description` 七个必需字段，且**正文有完整可执行内容**。
2. `skills/<skill-name>/avatar.png` —— 头像（64×64 位图）。

其余（`README.md`、`scripts/`、`references/`）按需提交；涉及可执行操作时推荐提供 `scripts/`、`references/`。

若新 skill 不属于现有分类，`category` 填 `其他`、`category_en` 填 `Other`，`subcategory` 可留空或填自定义词。

提交并推送到远端仓库后，技能市场刷新即可看到新 skill。

## 引用来源（References）

本仓库的 skill 部分来自以下开源 skill 仓库（均已遵守其许可证，保留原文并在此注明出处）。

### 直接收录的技能来源

| 仓库 | 作者 | License | 收录内容 |
| --- | --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Matt Pocock | MIT | 20 个工程/生产力技能（代码审查、TDD、调试、实现、规划等） |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | Emil Kowalski | MIT | 10 个前端/动画/设计技能（动画实现、Apple 设计、UI 库选型等） |
| [obra/superpowers](https://github.com/obra/superpowers) | Jesse Vincent | MIT | 7 个软件工程工作流技能（头脑风暴、并行 Agent、验证等） |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Addy Osmani | MIT | 16 个生产级工程技能（API 设计、CI/CD、性能、安全等） |
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic | Apache-2.0 | 12 个技能（视觉设计、算法艺术、MCP 构建、Web 测试等；docx/pdf/pptx/xlsx 为专有许可，未收录） |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | Vercel | Apache-2.0 | 1 个浏览器自动化 CLI 技能（agent-browser） |

### 调研 / 聚合来源

| 仓库 | 说明 |
| --- | --- |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Claude skills 精选列表（1000+ 技能发现地图） |
| [bg-szy/TOP-SKILLS](https://github.com/bg-szy/TOP-SKILLS) | 聚合 3900+ skills 的技能库 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 聚合 2141 个 skills（含 Risk/Source 元数据，质量参差） |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | Claude Code 综合资源列表 |

### 本轮新增（数据/AI、金融、法律、HR、营销、翻译、客服、教育、媒体、生活）调研来源

以下仓库为本轮新增的 12 个 skill 提供方法论与最佳实践参考（均按宽松许可参考思路、以原创内容成文，未复制原文；专有/无许可仓库仅参考、不收录文本）。

| 仓库 | 作者 | License | 对应新增 skill |
| --- | --- | --- | --- |
| [berriosb/data-analytics-agents](https://github.com/berriosb/data-analytics-agents) | berriosb | MIT | sql-analytics、data-cleaning |
| [Agentic-Assets/Agent-Skills](https://github.com/Agentic-Assets/Agent-Skills) | Agentic-Assets | MIT | data-cleaning |
| [YANZHANLIN/literature-review-skill](https://github.com/YANZHANLIN/literature-review-skill) | YANZHANLIN | MIT | literature-review |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | davila7 | MIT | literature-review |
| [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) | Anthropic | MIT | financial-statement-analysis |
| [evolsb/claude-legal-skill](https://github.com/evolsb/claude-legal-skill) | evolsb | MIT | contract-review |
| [zh-xx/legal-assistant-skills](https://github.com/zh-xx/legal-assistant-skills) | zh-xx | Apache-2.0 | contract-review |
| [promptmechanic/ai-toolbox](https://github.com/promptmechanic/ai-toolbox) | promptmechanic | MIT | resume-screening |
| [addsumtech/job-hunt](https://github.com/addsumtech/job-hunt) | addsumtech | MIT | resume-screening |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Corey Haines | MIT | seo-content-writing |
| [felvieira/claude-skills-fv](https://github.com/felvieira/claude-skills-fv) | felvieira | Apache-2.0 | software-localization |
| [glebis/claude-skills](https://github.com/glebis/claude-skills) | glebis | MIT | software-localization |
| [eddiebelaval/squire](https://github.com/eddiebelaval/squire) | eddiebelaval | MIT | faq-knowledge-base |
| [revfactory/harness-100](https://github.com/revfactory/harness-100) | revfactory | Apache-2.0 | faq-knowledge-base |
| [travisjneuman/.claude](https://github.com/travisjneuman/.claude) | travisjneuman | MIT | course-design |
| [full-stack-skills/teaching-skills](https://github.com/full-stack-skills/teaching-skills) | full-stack-skills | Apache-2.0 | course-design |
| [chenyuxiaojin/video-agent-skills](https://github.com/chenyuxiaojin/video-agent-skills) | chenyuxiaojin | MIT | video-scriptwriting |
| [nicepkg/ai-workflow](https://github.com/nicepkg/ai-workflow) | nicepkg | MIT | video-scriptwriting |
| [skywain/trip-planner-skill](https://github.com/skywain/trip-planner-skill) | skywain | MIT | travel-planning |
| [ailabs-393/ai-labs-claude-skills](https://github.com/ailabs-393/ai-labs-claude-skills) | ailabs-393 | MIT | travel-planning |

### 第二轮新增（医疗、电商、统计、营销、写作、办公、PM、安全、行业）调研来源

| 仓库 | 作者 | License | 对应新增 skill |
| --- | --- | --- | --- |
| [Aperivue/medsci-skills](https://github.com/Aperivue/medsci-skills) | Aperivue | MIT | medical-literature-search |
| [nexscope-ai/Amazon-Skills](https://github.com/nexscope-ai/Amazon-Skills) | nexscope-ai | MIT | ecommerce-listing-optimization、ecommerce-review-analysis |
| [buluslan/amazon-listing-doctor](https://github.com/buluslan/amazon-listing-doctor) | buluslan | MIT | ecommerce-listing-optimization |
| [berriosb/data-analytics-agents](https://github.com/berriosb/data-analytics-agents) | berriosb | MIT | statistical-testing、time-series-analysis |
| [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) | mohitagw15856 | MIT | editing-and-proofreading、meeting-notes |
| [assimovt/productskills](https://github.com/assimovt/productskills) | assimovt | MIT | prd-writing、competitive-analysis |
| [getsentry/skills](https://github.com/getsentry/skills) | Sentry | Apache-2.0 | skill-scanner |
| —（原创，行业标准框架） | skillshub | — | real-estate-analysis |

### 第三轮新增（行业垂直：能源、制造、政府、农业 + 库存）调研来源

| 仓库 | 作者 | License | 对应新增 skill |
| --- | --- | --- | --- |
| [ai-evos/agent-skills](https://github.com/ai-evos/agent-skills) | ai-evos | Apache-2.0 | energy-procurement、manufacturing-scheduling |
| [mgifford/federal-contracting-skills](https://github.com/mgifford/federal-contracting-skills) | mgifford | MIT | government-contracting |
| [human-avatar/skills-for-agriculture](https://github.com/human-avatar/skills-for-agriculture) | human-avatar | MIT | agriculture-farm-planning |
| [mikeblythe/supply-chain-ops](https://github.com/mikeblythe/supply-chain-ops) | mikeblythe | MIT | inventory-demand-planning |

> 收录时请保留原 skill 的版权/许可信息；来自 Apache/MIT 等宽松许可的可直接并入，专有许可的只参考思路、不复制原文。

### 本轮新增（十大爆款 Skill）

按社区「十大爆款 Skill」盘点收录的 10 个热门技能。其中 `frontend-design`（Anthropic 官方「去 AI 味」前端技能）此前已收录，本次补齐其余 9 个：

| skill | 来源 | License | 分类 |
| --- | --- | --- | --- |
| [grill-me](./skills/grill-me) | mattpocock/skills（`grilling`） | MIT | 软件研发与 IT / 架构设计 |
| [grill-with-docs](./skills/grill-with-docs) | mattpocock/skills（`grilling`+`domain-modeling`） | MIT | 软件研发与 IT / 架构设计 |
| [improve-codebase-architecture](./skills/improve-codebase-architecture) | mattpocock/skills | MIT | 软件研发与 IT / 重构 |
| [tdd](./skills/tdd) | mattpocock/skills | MIT | 软件研发与 IT / 测试 |
| [setup-matt-pocock-skills](./skills/setup-matt-pocock-skills) | mattpocock/skills | MIT | 软件研发与 IT / DevOps |
| [triage](./skills/triage) | mattpocock/skills | MIT | 软件研发与 IT / DevOps |
| [handoff](./skills/handoff) | mattpocock/skills | MIT | 自动化、Agent 与工具调用 / 任务编排 |
| [agent-browser](./skills/agent-browser) | vercel-labs/agent-browser | Apache-2.0 | 自动化、Agent 与工具调用 / 浏览器操作 |
| [find-skills](./skills/find-skills) | skills.sh 生态（skillshub 原创撰写） | Original | 自动化、Agent 与工具调用 / 工具调用 |

> 上游 `mattpocock/skills` 的多个技能相互引用（`grilling`、`domain-modeling`、`codebase-design`）。为适配本仓库「每个 skill 可独立分发」的模型，这些依赖已作为各技能内的 `references/` 参考文件内联，保证单独安装后仍完整可用；`agent-browser` 的 CLI core 指南也随附为 `references/core.md`。`find-skills` 上游无 LICENSE，仅参考其思路、自行撰写，未复制原文。

