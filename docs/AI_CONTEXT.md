# AI 项目上下文快照

> **AI 请先读此文件**，了解项目当前状态。  
> 详细架构见 [PROJECT_PLAN.md](PROJECT_PLAN.md)，变更历史见 [CHANGELOG.md](CHANGELOG.md)。

---

## 元信息

| 项 | 值 |
|----|-----|
| **当前版本** | v0.0.1 |
| **项目阶段** | 规划期（文档就绪，代码未开始） |
| **最后更新** | 2025-06-23 |
| **项目代号** | shuiyin |

## 一句话描述

跨平台小程序（首期微信），用户从**本地相册**选择视频，指定水印区域后由服务端 FFmpeg 异步处理，保存无水印结果。

## 技术栈（当前）

| 层 | 技术 | 状态 |
|----|------|------|
| 小程序 | Taro 4 + React + TypeScript | 未初始化 |
| 后端 | Python FastAPI | 未初始化 |
| 队列 | Celery + Redis | 未初始化 |
| 视频处理 | FFmpeg delogo | 未实现 |
| 存储 | MinIO | 未部署 |
| 数据库 | SQLite | 未初始化 |
| 部署 | Docker Compose | 未编写 |

## 已实现

> 代码层面暂无，以下为已完成的 **规划/文档** 交付物。

- [x] 完整项目计划与架构设计（`docs/PROJECT_PLAN.md`）
- [x] 版本迭代规范（`docs/VERSIONING.md`）
- [x] 需求追踪表（`docs/REQUIREMENTS.md`）
- [x] 变更日志（`docs/CHANGELOG.md`）

## 进行中

- 无（等待开始 MVP 开发）

## 下一步（建议顺序）

1. 初始化 monorepo 目录（`apps/miniapp` + `services/api`）
2. 编写 `docker-compose.yml`
3. 实现后端 API + FFmpeg Worker
4. 实现小程序相册选视频 + 上传流程

## 关键决策（已确定）

| 决策 | 选择 | 原因 |
|------|------|------|
| 小程序框架 | Taro 跨平台 | 一套代码多端，首期微信 |
| 视频选源 | 仅本地相册 `chooseMedia` | 用户明确需求，MVP 不做拍摄 |
| 处理位置 | 服务端 | 小程序无法跑 FFmpeg |
| 上传方式 | 直传 MinIO | 减轻 API 带宽 |
| MVP 算法 | FFmpeg delogo | 零成本 CPU 即可 |
| 部署 | Docker Compose | 本地与云端统一 |
| 成本策略 | 开源免费优先 | 用户要求低成本 |

## 分阶段路线图

| 阶段 | 版本目标 | 核心能力 | 状态 |
|------|----------|----------|------|
| 规划 | v0.0.x | 文档、架构 | **当前** |
| 阶段一 MVP | v0.1.x | 相册选片 + 固定位置 delogo | planned |
| 阶段二 | v0.2.x | 手动框选多区域 | planned |
| 阶段三 | v0.3.x+ | OpenCV 检测 + AI 修复 | planned |
| 正式发布 | v1.0.0 | 稳定上线 | planned |

## 约束与限制（MVP）

- 视频时长 ≤ 60 秒
- 视频大小 ≤ 50 MB
- 格式：MP4 / MOV
- 结果保留 24 小时
- 每用户每日免费 5 次（可配置）

## 已知问题 / 遗留

- 无代码，暂无运行时问题
- 微信小程序审核存在「侵权工具」风险，需免责声明（见 PROJECT_PLAN §12）

## 最近变更摘要

| 版本 | 日期 | 摘要 |
|------|------|------|
| v0.0.1 | 2025-06-23 | 建立版本迭代体系（VERSIONING / CHANGELOG / REQUIREMENTS / iterations） |
| v0.0.0 | 2025-06-23 | 完成 PROJECT_PLAN 架构设计；确认相册选视频方案 |

## 文档索引

| 文档 | 说明 |
|------|------|
| [VERSIONING.md](VERSIONING.md) | 版本规范与迭代流程 |
| [REQUIREMENTS.md](REQUIREMENTS.md) | 需求清单与状态 |
| [CHANGELOG.md](CHANGELOG.md) | 版本变更日志 |
| [PROJECT_PLAN.md](PROJECT_PLAN.md) | 完整架构设计 |
| [iterations/](iterations/) | 历次迭代详细记录 |

## 目录现状

```
shuiyin/
├── docs/           # 全部文档
│   ├── AI_CONTEXT.md      ← 本文件
│   ├── VERSIONING.md
│   ├── REQUIREMENTS.md
│   ├── CHANGELOG.md
│   ├── PROJECT_PLAN.md
│   └── iterations/
└── index           # 空占位文件
```

代码目录（`apps/`、`services/`）**尚未创建**。

---

*维护说明：每次迭代完成后更新本文件，保持精简。详见 [VERSIONING.md](VERSIONING.md)。*
