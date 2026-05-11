# /status - 查看任务看板

## 用途

扫描所有任务文件，生成最新的项目进度看板，写入 `tasks/BOARD.md`。

## 执行步骤

1. **扫描目录**：扫描 `tasks/` 下的 backlog, active, testing, done 目录。
2. **汇总信息**：提取每个任务的 ID、优先级、所属功能和最后更新时间。
3. **更新看板**：生成包含统计信息和分类列表的 `tasks/BOARD.md`。

## 看板模板

```markdown
# 项目任务看板

最后更新：<时间>

## 📊 统计
- BACKLOG: N | ACTIVE: N | TESTING: N | DONE: N

---

## 🔴 待处理 (BACKLOG)
...

## 🟡 进行中 (ACTIVE)
...

## 🔵 测试中 (TESTING)
...

## ✅ 已完成 (DONE)
...
```
