# 需求追踪

> 所有需求的唯一来源。提出新需求时在此新增行，完成后更新状态。  
> 状态：`planned` | `in_progress` | `done` | `cancelled` | `deferred`

**当前版本**：v0.0.1 | **最后更新**：2025-06-23

---

## 需求总览

| ID | 需求 | 优先级 | 状态 | 目标版本 | 说明 |
|----|------|--------|------|----------|------|
| REQ-001 | 跨平台小程序框架 | P0 | planned | v0.1.0 | Taro 4，首期编译为微信小程序 |
| REQ-002 | 微信登录 | P0 | planned | v0.1.0 | code2session，JWT 鉴权 |
| REQ-003 | 本地相册选择视频 | P0 | planned | v0.1.0 | `chooseMedia`，仅 album，≤60s/50MB |
| REQ-004 | 视频预览确认 | P0 | planned | v0.1.0 | 封面、时长、大小，确认后上传 |
| REQ-005 | 预设水印位置模板 | P0 | planned | v0.1.0 | 左上/右上/左下/右下/底部居中 |
| REQ-006 | 视频上传与进度展示 | P0 | planned | v0.1.0 | 直传 MinIO，上传+处理进度 |
| REQ-007 | FFmpeg delogo 去水印 | P0 | planned | v0.1.0 | 服务端异步处理固定区域 |
| REQ-008 | 结果预览与保存相册 | P0 | planned | v0.1.0 | `saveVideoToPhotosAlbum` |
| REQ-009 | Docker Compose 本地部署 | P0 | planned | v0.1.0 | api/worker/redis/minio 一键启动 |
| REQ-010 | 每日免费次数限制 | P1 | planned | v0.1.0 | 默认 5 次/天 |
| REQ-011 | 手动框选水印区域 | P1 | planned | v0.2.0 | 拖拽矩形，最多 3 区域 |
| REQ-012 | 多区域 delogo | P1 | planned | v0.2.0 | FFmpeg 滤镜链 |
| REQ-013 | OpenCV 自动检测水印 | P2 | planned | v0.3.0 | 半自动，用户确认后处理 |
| REQ-014 | AI 深度修复水印 | P3 | deferred | v0.4.0 | GPU 可选，建议付费/限次 |
| REQ-015 | 云服务器公网部署 | P1 | planned | v0.2.0 | Nginx + SSL + 微信域名白名单 |
| REQ-016 | 版本迭代文档体系 | P0 | done | v0.0.1 | VERSIONING / CHANGELOG / AI_CONTEXT 等 |

---

## 按阶段分组

### 阶段零：规划（v0.0.x）

| ID | 需求 | 状态 |
|----|------|------|
| — | 项目架构设计 | done |
| REQ-016 | 版本迭代文档体系 | done |

### 阶段一：MVP（v0.1.x）

| ID | 需求 | 状态 |
|----|------|------|
| REQ-001 | 跨平台小程序框架 | planned |
| REQ-002 | 微信登录 | planned |
| REQ-003 | 本地相册选择视频 | planned |
| REQ-004 | 视频预览确认 | planned |
| REQ-005 | 预设水印位置模板 | planned |
| REQ-006 | 视频上传与进度展示 | planned |
| REQ-007 | FFmpeg delogo 去水印 | planned |
| REQ-008 | 结果预览与保存相册 | planned |
| REQ-009 | Docker Compose 本地部署 | planned |
| REQ-010 | 每日免费次数限制 | planned |

### 阶段二：框选增强（v0.2.x）

| ID | 需求 | 状态 |
|----|------|------|
| REQ-011 | 手动框选水印区域 | planned |
| REQ-012 | 多区域 delogo | planned |
| REQ-015 | 云服务器公网部署 | planned |

### 阶段三：AI 能力（v0.3.x+）

| ID | 需求 | 状态 |
|----|------|------|
| REQ-013 | OpenCV 自动检测水印 | planned |
| REQ-014 | AI 深度修复水印 | deferred |

---

## 需求变更记录

| 日期 | ID | 变更 |
|------|-----|------|
| 2025-06-23 | REQ-003 | 明确为仅本地相册，不含拍摄 |
| 2025-06-23 | REQ-016 | 新增并完成 |

---

## 新增需求模板

复制以下行到「需求总览」表：

```markdown
| REQ-0XX | 需求标题 | P0/P1/P2 | planned | v0.x.0 | 简要描述 |
```

并在「需求变更记录」中追加一行说明来源（用户提出 / 迭代讨论 / 技术约束等）。

---

*维护说明：详见 [VERSIONING.md](VERSIONING.md)*
