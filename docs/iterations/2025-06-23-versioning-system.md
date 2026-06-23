# 迭代记录：版本迭代文档体系

---

## 元信息

| 项 | 值 |
|----|-----|
| **迭代版本** | v0.0.1 |
| **日期** | 2025-06-23 |
| **关联需求** | REQ-016 |
| **状态** | done |

## 背景

用户将持续提出需求迭代项目，需要版本记录机制，便于后续 AI 正确理解项目详情与演进历史。

## 目标

- [x] 定义版本号规则与迭代工作流
- [x] 建立 AI 优先阅读的上下文快照
- [x] 建立需求追踪与变更日志
- [x] 提供迭代记录模板

## 方案决策

| 决策点 | 选择 | 备选 | 理由 |
|--------|------|------|------|
| AI 入口文档 | 独立 AI_CONTEXT.md | 仅 CHANGELOG | 快照精简，避免 AI 读 1200 行 PLAN |
| 版本格式 | SemVer MAJOR.MINOR.PATCH | 日期版本 | 业界标准，与 CHANGELOG 一致 |
| 需求 ID | REQ-001 递增 | 无 ID | 便于跨文档引用 |
| 迭代详情 | iterations/ 目录 | 全写 CHANGELOG | CHANGELOG 保持简洁，细节单独存档 |
| PLAN 更新策略 | 架构变更时才改 | 每次都改 | 避免 PLAN 与实现频繁不一致 |

## 变更范围

### 文档

- 新增 `docs/VERSIONING.md` — 迭代规范
- 新增 `docs/AI_CONTEXT.md` — AI 上下文快照
- 新增 `docs/CHANGELOG.md` — 变更日志
- 新增 `docs/REQUIREMENTS.md` — 需求追踪
- 新增 `docs/iterations/_TEMPLATE.md` — 迭代模板
- 新增 `docs/iterations/2025-06-23-init-planning.md` — 补录首次规划
- 新增本文件

### 代码

- 无

## 结果

- 实际交付：完整文档体系 + 工作流 + 初始 v0.0.0/v0.0.1 记录
- 未达成：无
- 遗留问题：可考虑后续添加 Cursor Rule 自动提示 AI 先读 AI_CONTEXT.md

## 对 AI 的说明

**每次会话请先读 `docs/AI_CONTEXT.md`**，再按需读 CHANGELOG / REQUIREMENTS。用户提出新需求时，按 VERSIONING.md 流程更新文档后再开发。

---

*关联版本：v0.0.1 | 见 CHANGELOG.md*
