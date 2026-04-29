# phase-prompt-writer

一个用于生成「阶段执行 Prompt」的 AI Coding Agent Skill。

它适合在使用 Codex / Claude Code 等 AI 编程助手时，把一个粗略的开发阶段目标，整理成结构清晰、可直接交给 AI 执行的 Prompt。

输出结构固定包含：

1. 目标
2. 范围
3. 不做什么
4. 修改步骤
5. 验证方式
6. 完成标准

---

## 适用场景

当你要让 AI 编程助手处理一个阶段性任务时，可以使用这个 skill。

例如：

- 为某个 feature 分支生成执行 Prompt
- 为部署阶段生成执行 Prompt
- 为重构阶段生成执行 Prompt
- 为验证 / 测试阶段生成执行 Prompt
- 为项目里程碑生成清晰任务说明
- 把零散想法整理成可执行的 Codex / Claude Code Prompt

---

## 仓库结构

```txt
phase-prompt-writer/
  SKILL.md
  README.md