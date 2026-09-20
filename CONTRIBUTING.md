# 加入 skillshub 的标准

本文件是 skillshub 的收录标准。**不满足下述要求的 skill 一律不收录。**

## 一、核心原则：专业且完整

每个 skill 必须是**可直接使用、内容完整**的专业技能，**严禁只放一段简要说明或占位**。

- 「完整」意味着 `SKILL.md` 正文包含可执行的指引（适用场景、使用步骤、关键要点），并视需要提供 `scripts/`、`references/` 等支撑文件。
- 「专业」意味着内容准确、可复现、可验证，能真正帮 agent 完成该类任务。
- 只有 frontmatter 元数据、正文为空或仅一句话的，属于占位，**不收录**。

## 二、必须提交的文件

每个 skill 至少包含：

```
skills/<skill-name>/
  SKILL.md        # 必需：完整内容（frontmatter + 可执行正文），不是只有元数据
  avatar.png      # 必需：头像（64×64 位图，见 README「avatar.png 约定」）
  scripts/        # 可选但推荐：涉及可执行操作时提供脚本
  references/     # 可选但推荐：参考资料、规则、模板等
  README.md       # 可选：补充说明
```

## 三、frontmatter 模板（必需字段）

`SKILL.md` 开头 `---` 块必须包含以下 **7 个必需字段**，缺一不可：

```yaml
---
name: cloudstudio-deploy          # skill 标识（英文目录名）
title: 云工作室部署               # 中文标题
title_en: CloudStudio Deploy      # 英文标题
category: 软件研发与 IT           # 一级分类（必须来自 categories.json）
category_en: Software & IT        # 一级分类英文名
subcategory: DevOps               # 二级分类（必须来自该一级分类的子标签）
description: 部署静态站点到……     # 简要描述：准确的用途与触发场景
---
```

规则：

- `category` / `category_en` / `subcategory` 必须严格遵循根目录 `categories.json` 的两级分类体系。
- 不属于任何现有分类的，`category` 填 `其他`、`category_en` 填 `Other`，`subcategory` 可留空或填自定义词。
- `description` 必须是准确的「用途 + 触发场景」，不是营销式空话。

## 四、完整性判定标准

一个「专业完整」的 skill 应满足：

1. **正文有实质内容**：至少包含「适用场景 / 使用方法 / 关键要点」等小节，而非仅一句话。
2. **有支撑**：涉及具体操作（脚本、命令行、数据处理）时，提供可运行的 `scripts/` 或 `references/`。
3. **可复现**：按照正文步骤能实际完成该任务。
4. **描述准确**：`description` 让 agent 知道何时该用、何时不该用。

## 五、不接受的情况

以下情况**不收录**：

- 只有 frontmatter 元数据，正文为空或仅一句占位说明。
- 营销式、空泛描述，无任何可执行内容。
- 与已有 skill 高度重复（先查 `skills/` 目录）。
- 无法复现、无法验证的「伪技能」。

## 六、提交步骤

1. 在 `skills/` 下新建 `skills/<skill-name>/` 目录。
2. 按上述模板写好 `SKILL.md`（完整正文 + 7 个必需字段）与 `avatar.png`，必要时补 `scripts/`、`references/`。
3. 本地自检：能否按正文实际跑通该 skill。
4. 提交 PR / 推送，等待 review 合入。

> 简单地说：**要么是完整可用的专业技能，要么不要提交。**
