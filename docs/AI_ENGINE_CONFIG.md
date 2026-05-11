# AI 工作流程引擎配置指南

## 概述

本项目使用的 AI 自动化工作流程系统（Developer, Tester, Debugger Agent）本身可以使用不同的 AI 引擎来执行开发、测试和调试任务。

## 支持的 AI 引擎

- **Claude (推荐)**: 适合复杂任务拆解、架构设计和高质量代码实现。
- **OpenAI GPT/Codex**: 适合快速原型开发和标准功能实现。
- **Google Gemini**: 适合大型代码库分析和跨文件重构。

## 引擎选择建议

| 任务类型 | 推荐引擎 | 原因 |
|---------|---------|------|
| 新功能开发 | Claude | 逻辑严密，代码质量高 |
| 快速原型 | OpenAI | 生成速度快 |
| 大型分析 | Gemini | 超长上下文支持 |
| Bug 修复 | Claude | 根因分析能力强 |

## 切换方式

在 `.claude/commands/assign.md` 或 Agent 启动 prompt 中指定 `model` 参数。
