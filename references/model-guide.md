# Model Selection Guide

## Available Models (Bedrock us-west-2)

### Tier 1: Heavy Reasoning (高质量/复杂任务)
| Model | ID | Best For |
|-------|----|----------|
| Claude Opus 4.6 | `amazon-bedrock/us.anthropic.claude-opus-4-6-v1` | 架构设计、复杂分析、规划、创意写作 |
| DeepSeek R1 | `amazon-bedrock/us.deepseek.r1-v1:0` | 数学推理、逻辑推导、代码竞赛 |

### Tier 2: Balanced (日常编码/主力)
| Model | ID | Best For |
|-------|----|----------|
| Claude Sonnet 4.6 | `amazon-bedrock/us.anthropic.claude-sonnet-4-6` | 编码、测试、调试、部署、通用任务 |
| Claude Sonnet 4.5 | `amazon-bedrock/us.anthropic.claude-sonnet-4-5-20250929-v1:0` | 编码、分析（上一代，备选） |
| Llama 3.3 70B | `amazon-bedrock/us.meta.llama3-3-70b-instruct-v1:0` | 开源替代、多语言、通用 |
| Llama 4 Maverick | `amazon-bedrock/us.meta.llama4-maverick-17b-instruct-v1:0` | 轻量高效、快速响应 |

### Tier 3: Fast & Cheap (简单/批量任务)
| Model | ID | Best For |
|-------|----|----------|
| Claude Haiku 4.5 | `amazon-bedrock/us.anthropic.claude-haiku-4-5-20251001-v1:0` | 简单任务、格式化、快速查询 |
| Nova Pro | `amazon-bedrock/us.amazon.nova-pro-v1:0` | 平衡性能/成本、文档处理 |
| Nova Lite | `amazon-bedrock/us.amazon.nova-lite-v1:0` | 轻量任务、模板填充 |
| Nova Micro | `amazon-bedrock/us.amazon.nova-micro-v1:0` | 最快最便宜、简单文本操作 |

## Selection Matrix

### Use Opus when:
- 设计系统架构或做关键技术决策
- 复杂多文件重构（微妙依赖关系）
- 深度分析（安全审计、代码审查、性能分析）
- 高质量创意写作、长文
- 规划和分解非常复杂的项目
- 调试隐蔽、难复现的问题
- 出错代价高的任务（生产部署、数据迁移）

### Use DeepSeek R1 when:
- 数学证明或推导
- 算法设计、竞赛编程
- 需要长链条逻辑推理
- 科学计算相关任务

### Use Sonnet 4.6 when (default):
- 标准功能开发（CRUD、API、UI 组件）
- 编写测试（单元、集成、端到端）
- 有明确错误信息的调试
- 数据处理和转换脚本
- 部署和运维任务
- 文档编写
- 数据库查询和迁移
- **不确定用什么时，默认 Sonnet**

### Use Haiku when:
- 简单文件操作（复制、移动、重命名）
- 文本格式化和模板填充
- 简单信息查询
- 重复性批量操作
- 快速数据提取

### Use Nova/Llama when:
- 需要特别快速的响应
- 简单到不需要 Claude 能力的任务
- 批量处理大量简单请求
- 预算敏感的场景

## Decision Flowchart

```
任务是否机械/简单？
├─ Yes → Haiku 或 Nova Micro
└─ No
   ├─ 需要深度推理或架构设计？
   │  ├─ Yes → Opus
   │  └─ No
   │     ├─ 数学/逻辑推理密集？
   │     │  ├─ Yes → DeepSeek R1
   │     │  └─ No → Sonnet 4.6
   │     └─ 预算敏感且任务中等？
   │        ├─ Yes → Nova Pro / Llama 3.3
   │        └─ No → Sonnet 4.6
   └─ 正确性至关重要？
      ├─ Yes → Opus
      └─ No → Sonnet 4.6
```

## User Intent Signals

| 用户说... | 选择 |
|-----------|------|
| "快速"、"简单"、"随便" | Haiku / Nova |
| "仔细"、"高质量"、"认真" | Opus |
| "算法"、"推导"、"证明" | DeepSeek R1 |
| (无特殊说明) | Sonnet 4.6 |
