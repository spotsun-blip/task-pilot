---
name: task-pilot
description: "Multi-agent task orchestration with automatic model selection and QA testing loop. Use when: (1) user gives a brief/simple task description that requires multiple steps or skills, (2) user wants to parallelize work across sub-agents, (3) a complex task needs decomposition into subtasks with appropriate model assignment. Decomposes tasks, selects optimal models, spawns sub-agents, runs QA testing from end-user perspective, iterates fixes until all tests pass, and delivers verified results."
---

# TaskPilot — Multi-Agent Task Orchestration

Simple description → decompose → assign models → spawn agents → **QA test → fix loop** → deliver verified results.

## Core Workflow

### Phase 1: Plan

#### 1.1 Decompose

Break the user's request into independent subtasks. Each subtask should be:
- **Self-contained**: completable without waiting for other subtasks (unless explicitly dependent)
- **Clear**: one well-defined goal per subtask
- **Appropriately scoped**: not too large (>10 min) or too small (<30 sec)

#### 1.2 Assign Models

Select the best model for each subtask based on complexity. Consult [references/model-guide.md](references/model-guide.md) for the model selection matrix.

Quick rules:
- **Opus** → architecture design, complex multi-file refactors, planning, nuanced analysis
- **Sonnet** → standard coding, testing, deployment, debugging, most tasks
- **Haiku/Nova** → simple lookups, formatting, file operations, repetitive tasks

Default to Sonnet when unsure.

#### 1.3 Present Plan

```
📋 任务分解：

1. [Sonnet] 实现后端 API → label: backend
2. [Sonnet] 实现前端页面 → label: frontend
3. [Haiku] 编写部署脚本 → label: deploy
4. [Sonnet] 🧪 QA 全功能验收测试 → label: qa-test

⏱ 执行顺序: #1 #2 并行 → #3 → #4 (QA)
🔄 QA 不通过则进入修复循环，最多 3 轮
```

Wait for user confirmation (or auto-proceed if they gave a clear directive).

### Phase 2: Build

#### 2.1 Spawn Dev Agents

Use `sessions_spawn` for each subtask:

```
sessions_spawn({
  task: "<clear subtask description with full context>",
  model: "amazon-bedrock/<model-id>",
  label: "<short-label>",
  mode: "run"
})
```

**Critical rules:**
- Include ALL necessary context in the task string (file paths, requirements, constraints)
- Sub-agents have NO access to parent conversation history
- For dependent tasks, wait for predecessor completion before spawning
- Spawn independent subtasks simultaneously

#### 2.2 Monitor

- Sub-agents auto-announce when done — no polling needed
- If a subtask fails, diagnose and decide: retry, handle yourself, or escalate
- Report progress to user after each batch completes

### Phase 3: QA Test (Critical)

After ALL dev subtasks complete, spawn a **QA Test Agent**. This agent acts as the **end user**, not the developer.

#### 3.1 QA Agent Spawn

```
sessions_spawn({
  task: "<QA task description — see template below>",
  model: "amazon-bedrock/us.anthropic.claude-sonnet-4-6",
  label: "qa-round-1",
  mode: "run"
})
```

#### 3.2 QA Task Template

The QA task description MUST include:

```
你是一个严格的 QA 测试官。你的角色是最终用户，不是开发者。

## 项目信息
- 项目: <项目名称和简介>
- 路径: <文件路径>
- 测试地址: <URL 或启动命令>
- 功能需求: <完整需求列表>

## 测试要求
1. 以真实用户的视角测试每一个功能
2. 不仅测试"能不能用"，更要测试"好不好用"
3. 检查边界情况和异常输入
4. 验证 UI/UX 是否符合用户直觉
5. 测试完成后输出标准报告

## 输出格式
### 测试报告

**总体评分: X/10**

| # | 功能 | 状态 | 严重度 | 描述 |
|---|------|------|--------|------|
| 1 | xxx  | ✅/❌/⚠️ | P0-P3 | 具体问题 |

**P0 (阻塞):** 必须修复才能发布
**P1 (严重):** 核心功能缺陷
**P2 (一般):** 体验问题，建议修复
**P3 (建议):** 优化项，可后续处理

### 用户体验评价
- 首次使用直觉性: X/10
- 操作流畅度: X/10
- 错误处理友好度: X/10
- 整体完成度: X/10

### 结论
**PASS** / **FAIL** (存在 P0/P1 问题则 FAIL)

如果 FAIL，列出必须修复的问题清单。
```

#### 3.3 QA Severity Levels

| Level | Meaning | Action |
|-------|---------|--------|
| P0 阻塞 | 功能完全不可用 | 必须修复，进入修复循环 |
| P1 严重 | 核心功能有缺陷 | 必须修复，进入修复循环 |
| P2 一般 | 体验问题，不影响核心 | 建议修复，可选修复 |
| P3 建议 | 优化项 | 记录，不阻塞发布 |

### Phase 4: Fix Loop

If QA result is **FAIL** (has P0 or P1 issues):

#### 4.1 Parse QA Report

Extract all P0 and P1 issues from the QA report.

#### 4.2 Spawn Fix Agents

For each issue (or group of related issues), spawn a fix agent:

```
sessions_spawn({
  task: "修复以下问题:\n<issue details from QA report>\n\n项目路径: <path>\n相关文件: <files>",
  model: "<appropriate model>",
  label: "fix-round-N-issue-X",
  mode: "run"
})
```

Model selection for fixes:
- P0 bugs (architecture/logic) → Opus
- P1 bugs (implementation) → Sonnet
- P2 fixes (UX tweaks) → Sonnet or Haiku

#### 4.3 Re-test

After fixes complete, spawn QA again:

```
sessions_spawn({
  task: "<same QA template, but add:>\n\n## 上轮问题\n<list of issues that were fixed>\n请重点验证这些问题是否已解决，同时检查是否引入新问题。",
  label: "qa-round-N",
  mode: "run"
})
```

#### 4.4 Loop Control

```
max_qa_rounds = 3

Round 1: Full QA → FAIL → Fix
Round 2: Regression QA → FAIL → Fix  
Round 3: Final QA → FAIL → Escalate to user with report
```

- **Max 3 rounds**. If still FAIL after round 3, stop and report to user with full details.
- **Each round** report progress: "🔄 QA 第 N 轮: X 个问题待修复"
- P2/P3 issues do NOT trigger fix loops (report them but don't block)

### Phase 5: Deliver

When QA passes (or max rounds reached):

```
✅ 项目完成

📊 QA 报告:
- 总体评分: 9/10
- QA 轮次: 2 轮 (第1轮发现3个P1，已全部修复)
- 剩余 P2/P3: 2 个优化建议

📁 产出文件:
- <file list>

🔗 访问: <URL>
```

## When NOT to Decompose

Skip full workflow and handle directly when:
- Task is a single clear action (e.g., "fix this bug", "rename that file")
- Task would produce only 1 subtask
- User explicitly asks YOU to do it
- Task requires tight conversational context

Still run QA if the task produces user-facing output.

## Error Handling

- **Sub-agent timeout**: Default 5 min. For large tasks, set `runTimeoutSeconds` higher.
- **Sub-agent failure**: Read history via `sessions_history`, diagnose, retry or escalate.
- **Model unavailable**: Fall back to Sonnet.
- **QA agent finds catastrophic issues**: Escalate to user immediately, don't auto-fix.
