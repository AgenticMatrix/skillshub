# skillshub

AgentStation 技能（skill）仓库。每个 skill 是一个独立目录，可单独分发与下载。

## 目录结构

```
skills/
  <skill-name>/
    SKILL.md        # 必需：skill 的定义与说明（含 YAML frontmatter）
    README.md       # 可选：额外说明
    scripts/        # 可选：脚本
    references/     # 可选：参考资料
```

## SKILL.md 约定

`SKILL.md` 以一段 YAML frontmatter 开头（用 `---` 包裹），随后是 skill 的正文说明。

```markdown
---
name: cloudstudio-deploy
description: 部署静态站点到 CloudStudio 沙箱……
version: 1.0.0
author: csig-x2
license: Internal
allowed-tools: workbuddy_cloudstudio_deploy
---
# CloudStudio Deploy

……
```

字段说明：

| 字段 | 含义 |
| --- | --- |
| `name` | skill 名称（缺省时用目录名） |
| `description` | 一句话说明，展示在技能市场中 |
| `version` | 版本号（可选） |
| `author` | 作者（可选） |
| `license` | 许可证（可选） |
| `allowed-tools` | 允许使用的工具（可选） |

## 添加新 skill

1. 在 `skills/` 下新建目录 `<skill-name>/`。
2. 编写 `SKILL.md`（务必包含 frontmatter 与 `description`）。
3. 提交并推送到远端仓库，技能市场即会自动展示。
