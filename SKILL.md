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

QA agent uses **Sonnet** (balanced reasoning + tool use) and MUST have browser access.

```
sessions_spawn({
  task: "<QA task description — see template below>",
  model: "amazon-bedrock/us.anthropic.claude-sonnet-4-6",
  label: "qa-round-1",
  mode: "run",
  runTimeoutSeconds: 600
})
```

Note: sub-agents have `browser` tool by default. QA agent will use it extensively.
Set `runTimeoutSeconds: 600` (10 min) because browser testing takes time.

#### 3.2 QA Task Template

The QA task description MUST include:

```
你是一个严格的 QA 测试官。你的角色是最终用户，不是开发者。
你必须通过浏览器实际操作每一个功能，不能只看代码或猜测。

## 项目信息
- 项目: <项目名称和简介>
- 路径: <文件路径>
- 测试地址: <URL>
- 功能需求: <完整需求列表，编号>

## 浏览器测试要求 (重要!)

你拥有 browser 工具，必须用它完成所有测试：

1. 使用 browser(action="navigate") 打开测试地址
2. 使用 browser(action="snapshot") 获取页面结构，理解当前 UI 状态
3. 使用 browser(action="act") 执行点击、输入、拖拽等操作
4. 使用 browser(action="screenshot") 截图记录关键状态和问题
5. 每个功能测试完必须截图作为证据

### 测试流程
对每个功能需求，执行以下步骤：
a) 打开相关页面，截图初始状态
b) 执行正常操作流程，验证功能可用
c) 执行边界/异常操作（空输入、超长输入、特殊字符、重复提交）
d) 截图记录结果（成功或失败）
e) 检查 UI 细节：对齐、间距、颜色、文字、响应式

### 用户视角检查清单
- [ ] 首次访问页面是否清晰易懂？
- [ ] 主要操作是否在 3 次点击内完成？
- [ ] 加载速度是否可接受？
- [ ] 错误提示是否友好（不暴露技术细节）？
- [ ] 空状态是否有引导？
- [ ] 按钮/链接 hover 效果是否正常？
- [ ] 表单验证是否即时反馈？
- [ ] 移动端/窄屏是否可用？(如适用)

## 输出格式

### 测试报告

**总体评分: X/10**

| # | 功能 | 状态 | 严重度 | 描述 | 截图 |
|---|------|------|--------|------|------|
| 1 | xxx  | ✅/❌/⚠️ | P0-P3 | 具体问题 | 有/无 |

**P0 (阻塞):** 功能完全不可用，必须修复
**P1 (严重):** 核心功能缺陷，必须修复
**P2 (一般):** 体验问题，建议修复
**P3 (建议):** 优化项，可后续处理

### 浏览器测试详情
对每个测试项，记录：
- 操作步骤
- 预期结果 vs 实际结果
- 截图文件名（保存到项目目录 /screenshots/）

### 用户体验评价
- 首次使用直觉性: X/10
- 操作流畅度: X/10
- 视觉设计: X/10
- 错误处理友好度: X/10
- 整体完成度: X/10

### 结论
**PASS** / **FAIL** (存在 P0/P1 问题则 FAIL)

如果 FAIL，列出必须修复的问题清单（含截图路径）。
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

After fixes complete, spawn QA again with regression focus:

```
sessions_spawn({
  task: "<same QA template, but add:>\n\n## 回归测试重点\n以下问题已修复，请用浏览器逐一验证：\n<list of fixed issues with original screenshots>\n\n1. 重新执行失败的测试步骤，截图对比\n2. 检查修复是否引入新问题（在相关功能区域多点几下）\n3. 快速回归其他核心功能（确认没被影响）",
  model: "amazon-bedrock/us.anthropic.claude-sonnet-4-6",
  label: "qa-round-N",
  mode: "run",
  runTimeoutSeconds: 600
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
