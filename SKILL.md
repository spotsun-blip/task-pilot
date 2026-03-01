---
name: task-pilot
description: "Multi-agent task orchestration with automatic model selection. Use when: (1) user gives a brief/simple task description that requires multiple steps or skills, (2) user wants to parallelize work across sub-agents, (3) a complex task needs decomposition into subtasks with appropriate model assignment. Decomposes tasks, selects optimal models (Opus for architecture/planning, Sonnet for coding/execution, Haiku for simple lookups), spawns sub-agents, monitors progress, and synthesizes final results."
---

# TaskPilot — Multi-Agent Task Orchestration

Receive a simple task description → decompose → assign models → spawn agents → deliver results.

## Core Workflow

### 1. Decompose

Break the user's request into independent subtasks. Each subtask should be:
- **Self-contained**: completable without waiting for other subtasks (unless explicitly dependent)
- **Clear**: one well-defined goal per subtask
- **Appropriately scoped**: not too large (>10 min) or too small (<30 sec)

Output a task plan as a numbered list before executing. Include estimated complexity per subtask.

### 2. Assign Models

Select the best model for each subtask based on complexity. Consult [references/model-guide.md](references/model-guide.md) for the model selection matrix.

Quick rules:
- **Opus** → architecture design, complex multi-file refactors, planning, nuanced analysis, creative writing
- **Sonnet** → standard coding, testing, deployment, debugging, data processing, most tasks
- **Haiku** → simple lookups, formatting, file operations, repetitive transformations

Default to Sonnet when unsure. Prefer Haiku for simple tasks to save cost/time.

### 3. Spawn

Use `sessions_spawn` for each subtask:

```
sessions_spawn({
  task: "<clear subtask description with full context>",
  model: "amazon-bedrock/<model-id>",
  label: "<short-label>",
  mode: "run"
})
```

**Critical rules for subtask descriptions:**
- Include ALL necessary context in the task string (file paths, requirements, constraints)
- Sub-agents have NO access to parent conversation history
- Never assume the sub-agent "knows" what you discussed with the user
- For dependent tasks, wait for predecessor completion before spawning

**Parallelism:**
- Spawn independent subtasks simultaneously (don't wait for each one)
- Only serialize tasks with true data dependencies
- Max concurrent: respect `agents.defaults.subagents.maxConcurrent` (default 8)

### 4. Monitor & Report

- After spawning, inform the user what's running and estimated completion
- Sub-agents auto-announce when done — no polling needed
- Only check `subagents list` if the user asks for status or something seems stuck
- If a subtask fails, assess whether to retry, skip, or escalate to user

### 5. Synthesize

After all subtasks complete:
- Summarize what was accomplished
- Flag any issues or partial failures
- If subtasks produced files/artifacts, list them with paths
- Provide the user a clear "done" status

## Task Plan Format

Present the plan to the user before executing:

```
📋 任务分解：

1. [Sonnet] 搜索并分析竞品 → label: research
2. [Opus] 设计系统架构 → label: architecture  
3. [Sonnet] 实现后端 API (依赖 #2) → label: backend
4. [Sonnet] 实现前端页面 (依赖 #2) → label: frontend
5. [Haiku] 编写部署脚本 → label: deploy-script

⏱ 预计: #1 #2 并行 → #3 #4 并行 → #5
```

Wait for user confirmation (or auto-proceed if they said "just do it" / gave a clear directive).

## When NOT to Decompose

Skip decomposition and handle directly when:
- Task is a single clear action (e.g., "fix this bug", "rename that file")
- Task would produce only 1 subtask
- User explicitly asks YOU to do it (not delegate)
- Task requires tight conversational context that sub-agents lack

## Error Handling

- **Sub-agent timeout**: Default 5 min. For large tasks, set `runTimeoutSeconds` higher.
- **Sub-agent failure**: Read its history via `sessions_history`, diagnose, and decide: retry with better instructions, handle yourself, or ask user.
- **Model unavailable**: Fall back to Sonnet (always available).
