# NanoFlow 全局规则

## 项目简介

[在此处简述项目目标和核心功能]

## 项目配置

- **语言**: [如: TypeScript, Python, Go]
- **框架**: [如: Next.js, FastAPI, Gin]
- **AI 提供商**: 
  - [列出本项目使用的 AI 提供商和模型]
- **包管理**: [如: npm, pip, cargo]

## 语言规范

- **回复语言**: 所有 Agent 必须使用中文回复
- **Commit 消息**: 使用中文描述，保留 conventional commits 前缀
  - 格式：`<type>: <中文描述>`
- **代码注释**: 中文（除非项目另有规定）
- **UI 文本**: 中文（或根据目标用户确定）

## Git 提交规范

### 自动提交要求

- **每完成一个检查点（Checkpoint）必须立即提交**
- **任务完成后必须提交**
- **所有 commit 消息必须使用中文**
- **遵循 conventional commits 格式**

### Commit 消息格式

```bash
<type>: <中文描述>

[可选的详细描述]

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

### Type 类型

- `feat`: 新功能
- `fix`: Bug 修复
- `refactor`: 代码重构
- `test`: 添加/修改测试
- `docs`: 文档更新
- `style`: 代码格式调整（不影响逻辑）
- `chore`: 构建、工具、依赖项变动

## 角色约束

### CC 编排者（主 IDE/CLI 实例）
- **职责**: 规划需求、拆解任务、生成规格文档、审查代码质量、启动 subagent
- **权限**: 拥有项目全局视角，负责最终的集成和质量把关

### Developer Subagent
- **职责**: 实现具体功能、编写单元测试、更新任务文件进度
- **约束**: 仅修改任务范围外的代码，严禁跳过测试或修改验收标准

### Tester Subagent
- **职责**: 运行测试套件、记录测试结果、发现 bug 时创建 DEBUG 任务
- **约束**: 严禁虚假测试，必须确保测试覆盖验收标准

### Debugger Subagent
- **职责**: 调查 bug 根因、实施修复方案、添加回归测试
- **约束**: 必须先定位根本原因，而非仅修复表面症状

## 任务状态机

```
BACKLOG (待办) -> ACTIVE (进行中) -> TESTING (测试中) -> REVIEW (审查中) -> DONE (完成)
                                    |
                                 测试失败
                                    |
                                 FAILED (失败) -> 创建 DEBUG 任务 -> 修复后回到 TESTING
```

## 目录结构规范

```
[ProjectRoot]/
├── CLAUDE.md                     # AI 工作流全局规则
├── .claude/                      # AI 配置目录
│   ├── commands/                 # 编排命令定义
│   └── agents/                   # Agent 角色定义
├── docs/                         # 文档目录
│   ├── specs/                    # 功能规格/需求文档
│   └── guides/                   # 开发/配置指南
├── tasks/                        # 任务管理目录
│   ├── BOARD.md                  # 任务看板 (唯一真相来源)
│   ├── backlog/                  # 待处理任务
│   ├── active/                   # 进行中任务
│   ├── testing/                  # 测试中任务
│   └── done/                     # 已完成任务
├── src/                          # 源代码 (根据语言调整，如 app/, lib/ 等)
├── tests/                        # 测试代码
└── package.json                  # 项目配置 (或相应语言的配置文件)
```

## 核心原则

1. **任务驱动**: 任何开发行为必须关联到一个任务文件。
2. **Checkpoint 提交**: 将大任务拆分为多个可验证的 Checkpoint，每完成一个即提交 Git。
3. **测试先行/伴随**: 功能实现必须配有相应的自动化测试。
4. **看板真相**: `tasks/BOARD.md` 必须实时反映项目进度。
5. **小步快跑**: 避免长时间的大型重构，保持代码始终处于可工作状态。

## 常用命令流程

- `/breakdown <需求名称>` - 将 `docs/specs/` 中的需求拆解为具体任务。
- `/status` - 查看当前看板状态和进度。
- `/assign <任务 ID>` - 分配任务给 Developer Subagent。
- `/review <任务 ID>` - 审查已完成任务的代码质量。
- `/stats` - 查看项目统计数据。
