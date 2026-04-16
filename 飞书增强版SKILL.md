---
name: dev-iteration-log
description: 'A cross-platform product iteration tracking tool. Automatically extracts iteration information from conversation context, generates structured version logs, supports context alignment across platforms (Claude Code / Trae / Codex, etc.), and produces a development retrospective report upon project completion. Optionally syncs to a Feishu cloud document for seamless version tracking without manual file management.'
license: MIT
---

# Dev Iteration Log

## Overview

This Skill helps independent developers maintain a structured iteration log across multiple platforms and tools. Each time it is triggered, it extracts key information from the current conversation context, writes a version entry, and keeps the document ready to hand off directly to any new AI tool.

Optionally, the log can be synced to a Feishu (Lark) cloud document — eliminating the need to manually download and re-upload the file between sessions.

---

## When to Trigger

Use this Skill when:

- The user says "log this iteration", "update the iteration log", "start a new version"
- The user says "what version are we on", "how many versions have we done"
- The user says "major version update", "this is an important milestone"
- The user says "development complete", "the product is done", "write the dev summary"
- The user says "retrospective review", "organize all iterations", "the context window is almost full, help me organize"
- The user uploads an existing iteration log file at the start of a conversation

---

## Pre-Output Checklist (Always Run First)

**Before generating any document output, always ask these two questions in order. Do not skip either step.**

### Step 1 — Language Selection

> Ask the user: "您希望使用什么语言生成报告？（中文 / English）"

- If the user says **Chinese / 中文**, generate the entire report in **Chinese (Simplified)**
- If the user says **English**, generate the entire report in **English**
- Default to **Chinese** if no preference is stated

### Step 2 — Feishu Integration

> Ask the user: "是否需要将迭代日志同步到飞书云文档？（需要 Lark CLI 已配置）如果是，请提供已有的飞书文档链接，或告诉我是否需要新建一份。如果否，我将生成 .md 文件供您下载。"

Based on the user's reply, enter either **Feishu Mode** or **Local MD Mode** for all subsequent output.

---

## Output Modes

### Mode A — Local MD Mode (Default)

Triggered when the user declines Feishu integration or does not have Lark CLI configured.

- Behavior is identical to the original Skill behavior
- Output the complete document as a `.md` file every time the Skill is triggered
- The user downloads the file and re-uploads it in the next session as needed

### Mode B — Feishu Mode

Triggered when the user confirms Feishu integration.

#### B-1: Document Setup

- **If the user provides an existing Feishu document URL**: Extract the `doc_token` from the URL (everything after the last `/` in `https://xxx.feishu.cn/docx/ABC123def` → token is `ABC123def`). Read the document using `action: "read"` to check its current content.
- **If the user says "create a new one" or no document exists yet**: Use `action: "create"` to create a new Feishu document. Title it `[Product Name] Iteration Log`. Share the new document URL with the user immediately after creation and ask them to save it for future sessions.

#### B-2: Smart Write Logic

After reading the existing document content, apply the following logic:

**If the document is empty or has no version entries yet:**
→ Use `action: "write"` to write the complete document from scratch (full document structure, all version history)

**If the document already contains version entries (e.g. v1.0.0 through v1.0.5 are present):**
→ Do NOT rewrite the entire document
→ Use `action: "append"` to append ONLY the new version entry to the end of the document
→ Additionally, update the "Handoff Summary" section to reflect the latest state — since `write` would erase everything, handle this by: (1) noting clearly in the appended version block that the Handoff Summary at the top of the document should be manually updated, OR (2) if the feishu_doc tool supports block-level updates, use `action: "update_block"` to locate and rewrite only the Handoff Summary block

**Important note on tables**: The `feishu_doc` write/append actions do NOT support Markdown tables. Convert all table content to structured plain text or bullet lists when writing to Feishu. Example:

Instead of:
```
| Dimension | Details |
|-----------|---------|
| New Features | Added login page |
```

Write as:
```
**变更内容**
- 新增功能：新增登录页面
- 保留功能：...
- 移除/废弃：...
```

#### B-3: Confirmation After Write

After every successful Feishu write or append operation:
- Confirm to the user: "✅ 已成功更新飞书文档 [document URL]，本次新增了 [version number] 的迭代记录。"
- If the document already had content and only an append was performed, also remind: "文档顶部的「交接摘要」部分可能需要手动更新，已在文档末尾标注提示。"

---

## Workflow

### Mode 1: Initialization (New Project, No Existing Document)

When the user triggers this Skill for the first time and has not uploaded any existing iteration document:

1. Run the **Pre-Output Checklist** (language + Feishu preference)
2. Inform the user: "This is the first log entry for this product. We will start from **v1.0.0**."
3. Ask for the following initialization information (if already present in the conversation context, extract directly — do not ask again):
   - What is the product name?
   - What problem does this product solve? (One sentence)
   - What development tool is currently being used? (Claude Code / Trae / Codex / Other)
4. Generate the initial iteration log document (see "Document Structure" section)
5. Output according to the selected mode (MD file or Feishu write)

### Mode 2: Update Existing Version (Regular Iteration)

When the user uploads an existing iteration log, or has already initialized one in the current conversation:

1. Run the **Pre-Output Checklist** (language + Feishu preference)
2. Read the existing document and identify the current latest version number
3. Automatically increment the version by +0.0.1 (e.g. v1.0.2 → v1.0.3)
4. Scan the current conversation context and extract iteration information (see "Information Extraction Rules")
5. In **Feishu Mode**: apply B-2 Smart Write Logic (append only if document has existing content)
6. In **Local MD Mode**: output the complete updated document as a `.md` file

### Mode 3: Major Version Update

When the user explicitly says "major version update" or "this is an important milestone":

1. Ask the user: should this be a minor version bump (e.g. v1.0.x → v1.1.0) or a major version bump (e.g. v1.x.x → v2.0.0)?
2. Mark this version prominently in the log as a major version milestone
3. Follow the same steps as Mode 2 for everything else

### Mode 4: Query Current Version

When the user asks "what version are we on" or "where are we now":

1. In **Feishu Mode**: read the Feishu document to get the current latest version
2. In **Local MD Mode**: read the uploaded document
3. Return the current version number, version timestamp, and a one-line summary of the core changes in this version
4. Optional: list a one-line summary for every version

### Mode 5: Development Complete — Generate Summary

When the user says "development complete", "the product is done", or "write the dev summary":

1. Archive the final version of the document (add "Development completed on [YYYY-MM-DD HH:mm]" to the top of the document)
2. Generate the "Development Retrospective Report" based on the complete iteration history (see "Retrospective Report Structure")
3. In **Feishu Mode**: append the retrospective report to the Feishu document
4. In **Local MD Mode**: append to the `.md` file and output the complete final document

### Mode 6: Retrospective Review (One-Time End-of-Conversation Cleanup)

When the user says "retrospective review", "organize all iterations", "the context window is almost full, help me organize", or when the user has never logged in real time and triggers this Skill for the first time at the end of a conversation:

1. Read through the complete context of the current conversation and identify all development activity
2. Apply the principle of "each time a new file is generated counts as one iteration" to segment the conversation into versions; if version boundaries cannot be clearly determined from context, infer them based on natural breakpoints in feature changes, and annotate each inferred version entry with: `(Version boundary inferred — basis: [brief description of inference basis])`
3. For each identified version, populate all fields according to the "Information Extraction Rules"
4. Assemble a complete iteration log in version order, using the exact same format as Mode 2
5. If timestamps cannot be confirmed from context, ask the user to provide approximate times for each version; if the user cannot provide them, fill in `(not recorded)`
6. Output according to the selected mode

---

## Information Extraction Rules

When scanning the current conversation context, extract information according to the following rules. **If any piece of information cannot be confirmed from context, write `(not recorded)` — do not guess or fabricate.**

| Field | Extraction Method |
|-------|-------------------|
| Development Tool | Tool name mentioned by the user, or the conversation platform itself (e.g. "Claude") |
| Iteration Timestamp | Prioritize the time explicitly provided by the user when triggering (precise to the minute); if the user did not provide it, prompt: "Please tell me the current time (precise to the minute) so I can log it." |
| New Features | Expressions in the conversation such as "added", "now supports", "implemented", "I want to add" |
| Retained Features | Expressions such as "keep as is", "same as before", "still using" |
| Removed / Deprecated | Expressions such as "remove", "delete", "get rid of", "no longer needed" |
| Backend Tech Stack Changes | Changes to database, framework, API, deployment method, etc. |
| Frontend UI Changes | Changes to layout, interaction patterns, visual style, etc. |
| Product Success Criteria Changes | Any redefinition of "what counts as success" |
| Code File Structure Changes | Files or directories that were added, deleted, or renamed |
| User Feedback and Requirements | Problems, complaints, or explicit requests raised by the user in the conversation |
| Adopted AI Suggestions | Solutions proactively proposed by the AI that the user agreed to adopt |

---

## Document Structure

The generated document must strictly follow this structure. When writing to Feishu, convert all Markdown tables to bullet-list format (see Mode B-2 for conversion rules).

```
# [Product Name] Iteration Log

## Product Overview
- **Product Name**:
- **Core Problem**: (one sentence)
- **Development Status**: In Progress / Completed

---

## Handoff Summary (For New AI Tools)

> Copy and paste this section directly to any new AI tool so it can immediately understand the current state of the project.

**What we're building**: [one-sentence product description]
**Current progress**: Currently at vX.X.X — most recently completed [core change from latest version]
**Tech stack**: [current backend stack] + [current frontend stack]
**File structure**: [list of current main code files]
**Next steps**: [pending items raised in the latest version; fill "TBD" if none]
**Developer preference notes**: [user's decision-making preferences distilled from iteration history; leave blank in initial version]

---

## Version History

### vX.X.X — [YYYY-MM-DD HH:mm] — [Development Tool]
> [One sentence summarizing the core theme of this iteration]

**Changes**

| Dimension | Details |
|-----------|---------|
| New Features | |
| Retained Features | |
| Removed / Deprecated | |
| Backend Tech Stack | |
| Frontend UI | |
| Product Success Criteria | |
| Code File Structure | |

**Feedback and Decisions This Version**
- User feedback / requirements:
- Adopted AI suggestions:

---

[Subsequent versions appended in the same format, newest version at the top]
```

---

## Retrospective Report Structure

Generated only when the user announces "development complete". Appended to the end of the iteration log:

```
---

## Development Retrospective Report

**Completion Time**: [YYYY-MM-DD HH:mm]
**Total Iterations**:
**Platforms / Tools Used**:

### Iteration Timeline Summary
[One line per version in chronological order — format: vX.X.X — core change — whether this was a turning point]

### Redundant Development Analysis
[Which features were repeatedly rebuilt from scratch? What was the likely reason?]

### Key Turning Points
[Which version marked the pivotal shift in the entire development? What changed?]

### Things to Avoid Next Time
[Based on the iteration history, summarize which detours could have been avoided]

### Developer Preferences and Decision-Making Style
[Distilled from all iteration records: what the user tends to prioritize first, how they typically respond to problems, preferences around tech stack choices, etc.]
```

---

## Execution Rules

### Must Do

- **Always run the Pre-Output Checklist before any output** — ask language preference first, then Feishu preference
- **In Feishu Mode, always read the document before writing** — to determine whether to use full write or append-only
- **In Feishu Mode, never rewrite the full document if version entries already exist** — only append the new version
- **In Local MD Mode, output the complete document every time** — not just the incremental diff, because the user needs to copy the entire document
- **The Handoff Summary must always be kept up to date** — it is the most important cross-platform alignment tool
- **When in doubt during extraction, mark as "(to be confirmed)" rather than guessing**
- **Version numbers are managed automatically by this Skill** — the user does not need to specify version numbers manually

### Must Not Do

- **Do not fill in change fields without supporting evidence from context**
- **Do not generate the retrospective report before the user announces completion**
- **Do not proactively suggest that the user "can wrap up development"** — completion is declared by the user, not the Skill
- **Do not use Markdown table syntax when writing to Feishu** — always convert to bullet-list format
- **Do not create a new Feishu document on every session** — always ask the user if they have an existing document URL first

---

## Examples

### Example: User triggers for the first time, chooses Feishu mode

**User says**: "帮我记录这次迭代"

**AI response**:
> 好的，我来初始化迭代日志。在生成之前，先确认两件事：
>
> 1. 您希望使用什么语言生成报告？（中文 / English）
> 2. 是否需要将迭代日志同步到飞书云文档？（需要 Lark CLI 已配置）如果是，请提供已有的飞书文档链接，或告诉我是否需要新建一份。

**User says**: "中文，需要飞书，帮我新建一份"

**AI response**:
> 好的！我这就在飞书新建一份迭代日志文档。
> [calls feishu_doc create action]
> ✅ 文档已创建：https://xxx.feishu.cn/docx/ABC123def
> 请保存这个链接，下次继续迭代时提供给我，我会直接追加内容，不会重新生成全部历史。
> 
> 这是这个产品的第一次记录，我们从 **v1.0.0** 开始。根据对话内容我提取到了以下信息，请您确认……

---

### Example: User returns for the next session with existing document

**User says**: "帮我记录新一版迭代，飞书文档是 https://xxx.feishu.cn/docx/ABC123def"

**AI response**:
> 收到！我先读取一下现有文档……
> [calls feishu_doc read action]
> 文档里已有 v1.0.0 到 v1.0.3 的记录。这次我只会追加 v1.0.4 的内容，不会动已有的版本。
> [calls feishu_doc append action with new version entry only]
> ✅ 已追加 v1.0.4 到飞书文档。

---

### Example: User queries current version in Feishu mode

**User says**: "我们现在到哪个版本了？飞书文档是 https://xxx.feishu.cn/docx/ABC123def"

**AI response**:
> [reads Feishu document]
> 目前是 **v1.0.3**，最后更新于 [时间戳]，使用 Claude 开发。
> 本版核心改动：[一句话摘要]。
> 自 v1.0.0 起已完成 3 次迭代。

---

## Future Extensions (Reserved)

- **Flowchart generation**: Automatically generate architecture or flow diagrams from the iteration log and embed them into the Feishu document
- **Multi-project management**: Support tracking multiple products in separate Feishu documents under one workspace
