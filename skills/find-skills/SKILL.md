---
name: find-skills
title: 查找技能
title_en: Find Skills
category: 自动化、Agent 与工具调用
category_en: Automation & Agent Tools
subcategory: 工具调用
description: "当用户想找某个任务的现成技能（“有没有能做 X 的 skill”“帮我找技能”），或想扩展 Agent 能力时，帮助在技能生态（skills.sh / npx skills）中检索、筛选并安装合适的 skill。"
author: skillshub
license: Original
---
> 原创（Original）：skillshub 依据开源技能生态（skills.sh / `npx skills` CLI）的公开用法自行撰写，未复制任何无许可来源的文本。

# Find Skills

帮助用户在一个技能生态中**发现并安装**合适的现成技能。当用户问“有没有能做 X 的技能”“帮我找个 skill”“能不能做 X（某种专门能力）”，或想扩展 Agent 的能力时使用。

## 何时使用

- 用户描述一个常见但专门的任务，可能已有成熟 skill（如写测试、做动画、审 PR、部署）。
- 用户明确说“找个 skill”“有没有现成的”“装个技能”。
- 用户想扩展 Agent 能力，或提到某个具体领域（设计、测试、部署……）。

## 技能生态与 CLI

技能是模块化包，用技能 CLI 作为“包管理器”检索与安装：

```bash
npx skills find [query]     # 交互式或按关键词搜索技能
npx skills add <package>    # 从 GitHub 或其他来源安装
npx skills check            # 检查更新
npx skills update           # 升级已安装技能
npx skills list             # 列出已安装
```

- 技能目录 / 榜单：<https://skills.sh/>
- 生态中热门来源包括 `anthropics/skills`、`vercel-labs/agent-skills`、`obra/superpowers`、`mattpocock/skills` 等。

## 工作步骤

1. **弄清需求**：识别领域（如 React、测试、设计、部署）、具体任务、以及这是不是“很可能已有 skill”的常见任务。
2. **先查榜单**：在 skills.sh 排行榜上看该领域是否已有高安装量、久经考验的技能，优先推荐头部方案。
3. **再检索**：榜单未覆盖时运行 `npx skills find <关键词>`，把候选列给用户。
4. **核实来源与质量**：确认候选来自可信仓库、查看其说明与许可；对质量存疑的明确标注，不要盲目推荐。
5. **确认后安装**：向用户说明将要安装什么、来自哪里，得到确认后再 `npx skills add <package>`。
6. **装后验证**：确认技能已出现在可用技能列表中、能正常触发。

## 原则

- **读先行**：先搜索、先解释，安装等带副作用的操作前先征得用户同意。
- **按需推荐**：没有合适技能时如实说明，不要硬凑或编造技能名。
- **来源透明**：推荐时给出来源仓库与许可，便于用户自行判断。
