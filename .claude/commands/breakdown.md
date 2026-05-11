# /breakdown - 拆解需求为任务

## 用途

读取功能规格文档，将其拆解为原子任务文件，写入 `tasks/backlog/`。

## 参数

- `<feature-name>` (必需): 规格文件名（不含 .md），如 "auth-system"

## 执行步骤

1. **读取规格文档**：从 `docs/specs/<feature-name>.md` 提取验收标准和技术要求。
2. **拆解原则**：
   - 每个任务应在 2-4 小时内完成。
   - 任务间依赖关系明确。
   - 包含清晰的验收标准。
3. **创建任务文件**：路径为 `tasks/backlog/TASK-<序号>-<简短描述>.md`。

## 任务模板

```markdown
---
id: TASK-XXX
status: BACKLOG
type: feature  # feature | test | refactor | debug | docs
priority: P1   # P0 | P1 | P2 | P3
feature: <feature-name>
depends_on: []
created_at: <日期>
---

# TASK-XXX: <任务标题>

## 需求描述

<详细描述要实现的功能或修复的问题>

## 验收标准

- [ ] 1. <具体条件1>
- [ ] 2. <具体条件2>

## 技术上下文

### 相关文件
- `<文件路径>` - <说明>

### 技术要求
- 遵循 `CLAUDE.md` 中的项目配置和语言规范。
- 确保符合项目的架构模式。

## 进度检查点

- [ ] 阶段1：实现核心逻辑
- [ ] 阶段2：编写并运行测试
- [ ] 阶段3：更新文档和注释
- [ ] 阶段4：提交 Checkpoint 并更新任务文件

## 实现记录
_（由 Developer Subagent 填写）_

## 测试记录
_（由 Tester Subagent 填写）_

## 消息
_（Agent 间沟通）_
```
