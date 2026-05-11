# /assign - 分配任务给 Subagent

## 用途

将 backlog 中的任务分配给 Developer Subagent 执行。CC 负责启动 subagent 并监控进度。

## 参数

- `<task-id>` (必需): 任务 ID，如 "TASK-001"

## 使用方法

```
/assign TASK-001
/assign TASK-002
```

## 执行步骤

### 1. 检查任务就绪

读取 `tasks/backlog/<task-id>-*.md`，确认：
- 状态为 BACKLOG
- 依赖任务（depends_on）均已 DONE
- 验收标准清晰

### 2. 移动任务文件

```bash
mv tasks/backlog/<task-id>-*.md tasks/active/
```

更新任务文件头部：
```yaml
status: ACTIVE
updated_at: <当前时间>
```

### 3. 启动 Developer Subagent

CC 使用 Agent 工具启动 subagent，传入以下 prompt：

```
你是 Developer Subagent，请阅读并执行以下任务文件：
tasks/active/<task-id>-*.md

按照 .claude/agents/developer.md 中的规范执行。
严格按照验收标准实现，完成后更新任务文件状态为 TESTING。
```

### 4. 监控进度

- Subagent 执行期间，CC 可处理其他任务
- Subagent 完成后，任务状态变为 TESTING
- CC 收到通知后运行 `/review <task-id>`

### 5. 并行分配

无依赖关系的任务可同时分配给多个 subagent 并行执行：

```
/assign TASK-001  # 启动 subagent-1
/assign TASK-002  # 启动 subagent-2（与 TASK-001 无依赖）
```

## 注意事项

- 同一时间最多并行 3 个 subagent，避免资源竞争
- 有文件依赖的任务必须串行执行
- Subagent 不应修改其他任务的文件

## 相关命令

- `/status` - 查看所有任务状态
- `/review <task-id>` - 审查已完成任务
- `/breakdown <feature>` - 拆解更多任务
