# 变更日志

本文件记录项目所有版本的变更。格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

**AI 提示**：读最新版本条目 + `[Unreleased]` 即可了解近期变化；完整上下文见 [AI_CONTEXT.md](AI_CONTEXT.md)。

---

## [Unreleased]

<!-- 进行中的变更写在这里，发布时移到对应版本下 -->

_暂无进行中的变更。_

---

## [v0.0.1] - 2025-06-23

### Docs

- 新增版本迭代规范 [`VERSIONING.md`](VERSIONING.md)
- 新增 AI 上下文快照 [`AI_CONTEXT.md`](AI_CONTEXT.md)
- 新增需求追踪表 [`REQUIREMENTS.md`](REQUIREMENTS.md)
- 新增迭代记录目录 [`iterations/`](iterations/) 及模板
- 定义语义化版本规则、迭代工作流、AI 阅读顺序

---

## [v0.0.0] - 2025-06-23

### Docs

- 初始项目计划与架构设计 [`PROJECT_PLAN.md`](PROJECT_PLAN.md)
- 确定技术栈：Taro + FastAPI + Celery + FFmpeg + MinIO + Docker Compose
- 确定三阶段路线图：固定水印 → 手动框选 → AI 智能
- 确定 MVP 核心交互：从本地相册选择视频（`chooseMedia`，仅 album）
- 确定低成本部署策略：本地 Docker + 可选云服务器（约 50–80 元/月）

### Added

- 需求 REQ-001 ~ REQ-012 写入需求追踪表（见 [`REQUIREMENTS.md`](REQUIREMENTS.md)）

---

## 版本对照表

| 版本 | 日期 | 阶段 | 摘要 |
|------|------|------|------|
| v0.0.1 | 2025-06-23 | 规划期 | 版本迭代体系建立 |
| v0.0.0 | 2025-06-23 | 规划期 | 架构设计完成 |

---

[v0.0.1]: https://github.com/your-org/shuiyin/compare/v0.0.0...v0.0.1
[v0.0.0]: https://github.com/your-org/shuiyin/releases/tag/v0.0.0
