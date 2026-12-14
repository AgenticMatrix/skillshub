---
name: handoff
title: 会话交接
title_en: Handoff
category: 自动化、Agent 与工具调用
category_en: Automation & Agent Tools
subcategory: 任务编排
description: "把当前对话压缩成一份交接文档，让另一个 Agent 能接着干。写入系统临时目录，含时间戳、状态需复核的提示与“建议调用的技能”，并做敏感信息脱敏。"
author: Matt Pocock
license: MIT
---
> 来源（Source）：mattpocock/skills（MIT）。

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) - not the current workspace.

Start the document with the date and time you wrote it, and tell the next agent that every claim was true then but may have moved on: check any state (branches, PRs, issues) before acting on it.

Include a "suggested skills" section in the document, naming which skills the next agent should call the Skill tool for.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
