# 版本迭代规范

> 本文档定义「需求迭代 → 版本记录 → AI 上下文同步」的工作方式。  
> 每次提出新需求或完成功能时，按此规范更新相关文档。

---

## 1. 文档体系

| 文档 | 路径 | 用途 | 更新时机 |
|------|------|------|----------|
| **AI 上下文快照** | [`AI_CONTEXT.md`](AI_CONTEXT.md) | 供 AI 快速了解项目当前状态 | **每次迭代必更新** |
| **变更日志** | [`CHANGELOG.md`](CHANGELOG.md) | 版本级变更记录（做了什么） | 每次发布/完成迭代 |
| **需求追踪** | [`REQUIREMENTS.md`](REQUIREMENTS.md) | 需求清单与状态（要做什么） | 提出/变更/完成需求时 |
| **架构设计** | [`PROJECT_PLAN.md`](PROJECT_PLAN.md) | 详细设计与架构（怎么做） | 架构或技术方案变更时 |
| **迭代记录** | [`iterations/`](iterations/) | 单次迭代的详细过程记录 | 每次迭代新建一条 |

### AI 阅读顺序（推荐）

后续 AI 接入项目时，按以下顺序阅读：

```
1. docs/AI_CONTEXT.md      ← 当前状态（最先读）
2. docs/CHANGELOG.md       ← 最近做了什么
3. docs/REQUIREMENTS.md    ← 需求全貌与优先级
4. docs/PROJECT_PLAN.md    ← 架构细节（需要时再读）
5. docs/iterations/最新一条 ← 最近一次迭代的决策过程
```

---

## 2. 版本号规则

采用 **语义化版本** `MAJOR.MINOR.PATCH`，前缀 `v`：

| 段 | 何时递增 | 示例 |
|----|----------|------|
| **MAJOR** | 不兼容的大改：技术栈更换、API 破坏性变更 | v1 → v2 |
| **MINOR** | 新功能、新需求迭代、阶段性交付 | v0.1 → v0.2 |
| **PATCH** | Bug 修复、文案调整、小优化 | v0.2.0 → v0.2.1 |

### 项目阶段与版本对应

| 阶段 | 版本范围 | 说明 |
|------|----------|------|
| 规划期 | v0.0.x | 仅有文档，无代码 |
| MVP 开发 | v0.1.x – v0.3.x | 阶段一～二功能 |
| 内测/公测 | v0.4.x – v0.9.x | 功能完善、AI 等高级能力 |
| 正式发布 | v1.0.0+ | 稳定可用、对外发布 |

当前版本见 [`AI_CONTEXT.md`](AI_CONTEXT.md) 顶部。

---

## 3. 迭代工作流

每次你提出新需求，按以下流程走：

```mermaid
flowchart TD
    A[用户提出需求] --> B[在 REQUIREMENTS.md 新增/更新需求项]
    B --> C{是否改变架构?}
    C -->|是| D[更新 PROJECT_PLAN.md 相关章节]
    C -->|否| E[开发实现]
    D --> E
    E --> F[新建 iterations/YYYY-MM-DD-简述.md]
    F --> G[更新 CHANGELOG.md]
    G --> H[更新 AI_CONTEXT.md 快照]
    H --> I[更新 REQUIREMENTS.md 状态]
```

### 3.1 提出需求时

在 [`REQUIREMENTS.md`](REQUIREMENTS.md) 中新增一条，格式：

```markdown
| REQ-00N | 需求标题 | P0/P1/P2 | planned | v0.x.x | 简要描述 |
```

状态枚举：`planned` → `in_progress` → `done` / `cancelled` / `deferred`

### 3.2 开发过程中

- 若架构/API/数据库有变更 → 同步修改 `PROJECT_PLAN.md` 对应章节
- 在 `iterations/` 下创建迭代记录（见模板）

### 3.3 迭代完成时

1. **CHANGELOG.md** — 在 `[Unreleased]` 或新版本下追加条目
2. **AI_CONTEXT.md** — 刷新「当前版本、已实现、进行中、关键决策」
3. **REQUIREMENTS.md** — 将对应需求状态改为 `done`
4. **iterations/** — 补全本次迭代的「结果」与「遗留项」

---

## 4. CHANGELOG 写法

遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/) 格式，分类：

- **Added** — 新功能
- **Changed** — 已有功能变更
- **Deprecated** — 即将废弃
- **Removed** — 已移除
- **Fixed** — Bug 修复
- **Docs** — 仅文档变更

每条写清楚 **用户可感知的变化**，而非仅写 commit 信息。

---

## 5. 迭代记录模板

每次迭代在 `docs/iterations/` 新建文件，命名：

```
YYYY-MM-DD-简短英文或拼音描述.md
```

示例：`2025-06-23-init-planning.md`

模板见 [`iterations/_TEMPLATE.md`](iterations/_TEMPLATE.md)。

---

## 6. AI_CONTEXT.md 维护要点

这是 **最重要的 AI 入口文档**，保持精简（建议 < 150 行），只放：

- 当前版本与阶段
- 一句话项目描述
- 技术栈（当前实际使用的，非计划）
- 已实现功能列表
- 进行中 / 下一步
- 关键架构决策（含「为什么」）
- 已知限制与遗留问题
- 文档索引链接

**不要**把 CHANGELOG 全文复制进来，只保留「最近 3 条变更摘要」。

---

## 7. 与 Git 的关系

| 场景 | 建议 |
|------|------|
| 完成一个迭代 | 单独 commit，message 含版本号，如 `release: v0.2.0 手动框选水印` |
| 仅文档更新 | `docs: update AI_CONTEXT for v0.2.0` |
| 打 Tag | 正式里程碑打 `v0.1.0` 等 Git tag，与 CHANGELOG 版本对齐 |

版本文档与代码 commit 应 **同一迭代内同步更新**，避免 AI 读到过期上下文。

---

## 8. 需求 ID 规则

- 格式：`REQ-001`、`REQ-002` … 三位数字，只增不删
- 取消的需求标记 `cancelled`，保留记录
- 拆分子需求：`REQ-002a`、`REQ-002b`
- 在 CHANGELOG 和 iterations 中引用需求 ID，便于追溯

---

## 9. 快速检查清单

每次迭代结束前确认：

- [ ] `REQUIREMENTS.md` 状态已更新
- [ ] `CHANGELOG.md` 已追加条目
- [ ] `AI_CONTEXT.md` 版本号与「已实现」列表已刷新
- [ ] `iterations/YYYY-MM-DD-*.md` 已创建并填写
- [ ] 若架构变更，`PROJECT_PLAN.md` 已同步
- [ ] （可选）Git tag 已打

---

*规范版本：v1.0 | 2025-06-23*
