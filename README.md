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
tags:
  - 部署
  - 静态站点
  - 云端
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
| `tags` | 标签列表 | YAML 列表（`- 标签`），用于分类与筛选 |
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

1. `skills/<skill-name>/SKILL.md` —— 含 `name` / `title` / `title_en` / `tags` / `description` 五个必需字段。
2. `skills/<skill-name>/avatar.svg` —— 头像。

其余（`README.md`、`scripts/`、`references/`）按需提交。

提交并推送到远端仓库后，技能市场刷新即可看到新 skill。
