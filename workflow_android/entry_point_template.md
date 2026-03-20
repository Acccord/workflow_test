# Project Instructions

本项目使用 AI 辅助开发，启动任何任务前，必须先读取以下三个文件：

1. `workflow_android/coding_standards.md` — 编码规范，所有代码必须遵守
2. `workflow_android/start_workflow.md` — 开发流程，按 Phase 分阶段执行
3. `workflow_android/workflow_rules.md` — 执行规则（分阶段汇报、编译验证、Git 提交、错误恢复等）

## 启动流程

当用户说"按照 start_workflow.md 执行"或"开始"时：
1. 读取以上三个文件
2. 从 Phase 0 开始执行
3. 如果存在 `PROGRESS.md`，先读取它，从上次中断处继续

## 核心约束

- 每个 Phase 完成后必须停下汇报，等用户确认才能继续
- 每个 Checkpoint 前必须验证编译
- 每个 Checkpoint 后必须更新 `PROGRESS.md`
