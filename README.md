# skillshub

AgentStation 技能（skill）仓库。每个 skill 是一个独立目录，可单独分发与下载。

## 目录结构

```
skills/
  <skill-name>/
    SKILL.md        # 必需：skill 的定义与说明（含 YAML frontmatter）
    avatar.svg      # 必需：skill 的头像（技能市场展示用）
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
tags:
  - DevOps
  - CI/CD
  - 部署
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
| `category` | 中文分类 | 所属分类（见下方「分类体系」，取值必须来自该清单） |
| `category_en` | 英文分类 | 所属分类的英文名 |
| `tags` | 标签列表 | YAML 列表（`- 标签`），建议取自该分类下的子标签 |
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

## 分类体系

每个 skill 必须归属下面 20 个分类之一（`category` 取中文名、`category_en` 取英文名）。`tags` 建议从对应分类的子标签中选取。

| 分类（category） | category_en |
| --- | --- |
| 软件研发与 IT | Software & IT |
| 数据、AI 与算法 | Data, AI & Algorithms |
| 科研与学术 | Research & Academia |
| 写作与内容创作 | Writing & Content |
| 办公与生产力 | Office & Productivity |
| 商业、运营与项目管理 | Business & Project Management |
| 金融与财会 | Finance & Accounting |
| 市场营销与销售 | Marketing & Sales |
| 客户服务与支持 | Customer Service |
| 人力资源与招聘 | HR & Recruitment |
| 法律、合规与安全 | Legal, Compliance & Security |
| 设计与创意 | Design & Creative |
| 教育与培训 | Education & Training |
| 医疗健康与生命科学 | Healthcare & Life Sciences |
| 媒体、娱乐与游戏 | Media & Entertainment |
| 电商与零售 | E-commerce & Retail |
| 翻译与本地化 | Translation & Localization |
| 生活、旅行与个人助理 | Lifestyle & Personal Assistant |
| 自动化、Agent 与工具调用 | Automation & Agent Tools |
| 行业垂直与公共部门 | Industry & Public Sector |

各分类的常见子标签（供 `tags` 参考）：

- **软件研发与 IT**：代码生成、代码审查、调试、测试、重构、架构设计、API 集成、DevOps、CI/CD、数据库、前端、后端、移动端、安全审计、技术文档
- **数据、AI 与算法**：数据分析、SQL、数据可视化、BI、ETL、数据清洗、特征工程、模型训练、模型评估、MLOps、A/B 测试、统计建模、爬虫、知识图谱
- **科研与学术**：文献检索、论文摘要、引用管理、文献综述、实验设计、学术写作、同行评审、专利检索、基金申请、数据分析
- **写作与内容创作**：博客、文案、新闻稿、剧本、小说、诗歌、邮件、报告、摘要、润色、校对、改写、标题、SEO 内容、社交媒体帖
- **办公与生产力**：日程管理、邮件处理、会议纪要、任务管理、笔记、知识管理、PPT、Excel、Word、PDF、表单、工作流自动化
- **商业、运营与项目管理**：市场调研、竞品分析、商业计划、战略分析、流程优化、项目管理、产品管理、供应链、物流、采购、库存管理
- **金融与财会**：财务分析、会计、审计、税务、估值、投资、交易、风控、反洗钱、保险、理赔、银行、支付、加密货币
- **市场营销与销售**：SEO、SEM、广告、社媒营销、邮件营销、内容营销、品牌、销售话术、线索挖掘、CRM、客户画像、渠道管理
- **客户服务与支持**：FAQ、工单分类、聊天机器人、语音助手、投诉处理、退货、升级处理、知识库、质检
- **人力资源与招聘**：招聘、简历筛选、面试、入职、培训、绩效、薪酬、员工关系、组织发展
- **法律、合规与安全**：合同审查、法律研究、判例检索、合规检查、隐私、GDPR、安全审计、威胁建模、漏洞扫描、事件响应
- **设计与创意**：UI/UX、平面设计、Logo、品牌、插画、头脑风暴、命名、配色、原型、设计评审
- **教育与培训**：K12、高等教育、语言学习、考试辅导、课程设计、题库、作业批改、学习计划、企业培训
- **医疗健康与生命科学**：诊断辅助、病历摘要、医学文献、药物发现、临床试验、健康咨询、心理支持、健身、营养、分诊
- **媒体、娱乐与游戏**：视频、音频、音乐、播客、字幕、剪辑、游戏 NPC、关卡设计、剧情、电竞、动漫
- **电商与零售**：产品上架、评论分析、客服、推荐、定价、库存、物流、退货、广告、用户运营
- **翻译与本地化**：翻译、校对、字幕、本地化、口译、术语管理、文化适配
- **生活、旅行与个人助理**：旅行规划、酒店、航班、烹饪、购物、比价、日程、理财、健康、育儿、宠物、家居
- **自动化、Agent 与工具调用**：浏览器操作、文件管理、网页抓取、API 调用、RPA、多步骤任务、工具调用、任务编排
- **行业垂直与公共部门**：制造、能源、农业、政府、公共安全、非营利、房地产、交通、电信、网络安全

## avatar.svg 约定

每个 skill 需提供一个 `avatar.svg`，技能市场用它作为卡片头像。推荐规格：

- 尺寸 `64 × 64`（`viewBox="0 0 64 64"`）
- 圆角彩色底 + 一个辨识度高的 emoji / 图标

示例：

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" width="64" height="64">
  <rect width="64" height="64" rx="14" fill="#0EA5E9"/>
  <text x="32" y="33" font-size="30" text-anchor="middle" dominant-baseline="central">🚀</text>
</svg>
```

## 添加新 skill（必须提交的文件）

每个 skill 至少提交 **两个文件**：

1. `skills/<skill-name>/SKILL.md` —— 含 `name` / `title` / `title_en` / `category` / `category_en` / `tags` / `description` 七个必需字段。
2. `skills/<skill-name>/avatar.svg` —— 头像。

其余（`README.md`、`scripts/`、`references/`）按需提交。

提交并推送到远端仓库后，技能市场刷新即可看到新 skill。
