# Git 提交规范

## 核心原则

1. **自动提交**：每完成一个检查点（Checkpoint）必须立即提交。
2. **中文消息**：所有 commit 消息必须使用中文。
3. **规范格式**：遵循 Conventional Commits 格式。
4. **协同标签**：包含 `Co-Authored-By` 标签。

## Commit 消息格式

```bash
<type>: <中文描述>

[可选的详细说明]

Co-Authored-By: AI Assistant <noreply@example.com>
```

## Type 类型说明

- `feat`: 新功能
- `fix`: Bug 修复
- `refactor`: 代码重构
- `test`: 测试相关
- `docs`: 文档更新
- `style`: 样式调整
- `chore`: 工具/依赖项变动

## 提交时机

- **检查点提交**：将任务拆分为多个小阶段，每阶段完成后提交。
- **任务完成提交**：任务全部完成并通过测试后的最终确认。
- **修复提交**：针对 DEBUG 任务的专项修复提交。
