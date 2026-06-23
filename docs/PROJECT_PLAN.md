# 视频去水印小程序 — 项目计划与架构设计

> 文档版本：v1.0（架构设计）  
> 项目版本：v0.0.1（见 [AI_CONTEXT.md](AI_CONTEXT.md)）  
> 更新日期：2025-06-23  
> 项目代号：shuiyin

**文档体系**：当前状态读 [AI_CONTEXT.md](AI_CONTEXT.md) → 变更读 [CHANGELOG.md](CHANGELOG.md) → 需求读 [REQUIREMENTS.md](REQUIREMENTS.md) → 迭代规范读 [VERSIONING.md](VERSIONING.md)

---

## 目录

1. [项目概述](#1-项目概述)
2. [产品需求](#2-产品需求)
3. [系统架构总览](#3-系统架构总览)
4. [技术选型](#4-技术选型)
5. [模块设计](#5-模块设计)
6. [API 设计](#6-api-设计)
7. [数据库设计](#7-数据库设计)
8. [小程序端设计](#8-小程序端设计)
9. [后端服务设计](#9-后端服务设计)
10. [视频处理引擎](#10-视频处理引擎)
11. [部署架构](#11-部署架构)
12. [安全与合规](#12-安全与合规)
13. [分阶段实施计划](#13-分阶段实施计划)
14. [测试策略](#14-测试策略)
15. [运维与监控](#15-运维与监控)
16. [成本估算](#16-成本估算)
17. [风险与应对](#17-风险与应对)
18. [项目目录结构](#18-项目目录结构)

---

## 1. 项目概述

### 1.1 项目背景

用户在使用手机拍摄或保存的视频中，常带有固定位置的平台角标、文字水印或 Logo。本项目提供一款跨平台小程序，让用户从**本地相册**选择视频，指定水印区域后由服务端处理，最终下载/保存无水印视频。

### 1.2 项目目标

| 目标 | 说明 |
|------|------|
| 快速上线 | 2–3 周内完成 MVP，验证完整业务链路 |
| 低成本 | 优先使用开源免费组件，本地可运行，云部署月成本 < 100 元 |
| 可扩展 | 架构支持从固定水印 → 手动框选 → AI 智能处理的渐进演进 |
| 跨平台 | Taro 一套代码，首期微信，后续扩展抖音/支付宝 |

### 1.3 核心用户流程

```
打开小程序 → 从相册选择视频 → 预览确认 → 选择/框选水印区域
→ 上传至服务端 → 异步处理 → 预览结果 → 保存到相册
```

### 1.4 不在范围内（Out of Scope）

- 批量处理、爬虫下载他人平台视频
- 去除 DRM 加密或版权保护水印
- 桌面端 / 原生 App（首期不做，H5 可作为 Taro 副产品）

---

## 2. 产品需求

### 2.1 功能需求矩阵

| 功能 | 阶段 | 优先级 | 说明 |
|------|------|--------|------|
| 微信登录 | 一 | P0 | 获取 openid，关联用户与用量 |
| 本地相册选视频 | 一 | P0 | `chooseMedia`，仅 album |
| 视频预览确认 | 一 | P0 | 封面、时长、大小，确认后上传 |
| 预设水印位置模板 | 一 | P0 | 左上/右上/左下/右下/底部居中 |
| 视频上传与进度 | 一 | P0 | 直传对象存储，显示上传/处理进度 |
| 结果预览与保存相册 | 一 | P0 | `saveVideoToPhotosAlbum` |
| 手动框选水印区域 | 二 | P1 | 拖拽矩形，最多 3 区域 |
| 多区域 delogo | 二 | P1 | FFmpeg 滤镜链 |
| 自动检测水印位置 | 三 | P2 | OpenCV 半自动 |
| AI 深度修复 | 三 | P3 | GPU 可选，付费/限次 |
| 处理历史记录 | 二 | P2 | 24h 内可重新下载 |
| 每日免费次数限制 | 一 | P1 | 默认 5 次/天 |

### 2.2 约束条件

| 约束项 | MVP 默认值 | 可配置 |
|--------|-----------|--------|
| 视频最大时长 | 60 秒 | 是 |
| 视频最大体积 | 50 MB | 是 |
| 支持格式 | MP4、MOV | 后端 FFmpeg 可转码 |
| 结果保留时间 | 24 小时 | 是 |
| 单用户日限额 | 5 次 | 是 |
| 并发处理 | 1–2 任务/Worker | 按 CPU 调整 |

### 2.3 合规要求

- 用户协议明确：仅处理自有或已授权内容
- 禁止去除他人平台版权保护水印
- 微信隐私保护指引勾选「选中的视频」
- 视频文件 24h 自动删除，降低数据留存风险
- 小程序审核材料：功能说明 + 免责声明 + 无批量/侵权功能

---

## 3. 系统架构总览

### 3.1 逻辑架构

```mermaid
flowchart TB
    subgraph clientLayer [客户端层]
        WeChatMP[微信小程序]
        OtherMP[抖音/支付宝 二期]
    end

    subgraph gatewayLayer [接入层]
        Nginx[Nginx 反向代理]
        SSL[HTTPS / SSL]
    end

    subgraph appLayer [应用层]
        API[FastAPI 服务]
        Auth[微信登录鉴权]
        TaskMgr[任务管理]
    end

    subgraph asyncLayer [异步层]
        Redis[(Redis)]
        Celery[Celery Worker]
    end

    subgraph processLayer [处理层]
        FFmpegProc[FFmpeg delogo]
        OpenCVProc[OpenCV 检测]
        AIProc[AI 修复模型]
    end

    subgraph dataLayer [数据层]
        SQLite[(SQLite / PostgreSQL)]
        MinIO[(MinIO 对象存储)]
    end

    WeChatMP --> Nginx
    OtherMP --> Nginx
    Nginx --> SSL --> API
    API --> Auth
    API --> TaskMgr
    API --> Redis
    API --> SQLite
    API --> MinIO
    Redis --> Celery
    Celery --> FFmpegProc
    Celery --> OpenCVProc
    Celery --> AIProc
    Celery --> MinIO
    Celery --> SQLite
```

### 3.2 部署架构（本地 / 云端统一）

```mermaid
flowchart LR
    subgraph host [单机 Docker Compose]
        direction TB
        nginx[Nginx :443]
        api[api :8000]
        worker[worker]
        redis[redis :6379]
        minio[minio :9000]
        db[(sqlite volume)]
    end

    User[用户手机] --> nginx
    nginx --> api
    api --> redis
    api --> minio
    api --> db
    redis --> worker
    worker --> minio
```

### 3.3 核心设计原则

1. **重计算在服务端**：小程序仅负责选片、预览、上传、展示，FFmpeg/AI 全部在后端 Worker 执行
2. **异步解耦**：上传与处理分离，Celery 队列削峰，避免 API 阻塞
3. **直传存储**：小程序直传 MinIO/OSS，减轻 API 带宽压力
4. **环境一致**：Docker Compose 本地与云服务器同一套配置，降低迁移成本
5. **分阶段演进**：处理引擎可插拔，MVP 仅 FFmpeg，后续叠加 OpenCV/AI

---

## 4. 技术选型

### 4.1 技术栈一览

| 层级 | 技术 | 版本建议 | 选型理由 |
|------|------|----------|----------|
| 小程序框架 | Taro + React + TypeScript | Taro 4.x | 跨端、生态成熟、TS 类型安全 |
| UI 组件 | Taro UI / NutUI | 最新稳定版 | 微信小程序风格组件 |
| 后端框架 | Python FastAPI | 0.110+ | 异步、OpenAPI 文档、AI 生态 |
| ORM | SQLAlchemy 2.x | — | 支持 SQLite → PostgreSQL 迁移 |
| 任务队列 | Celery + Redis | Celery 5.x | 成熟稳定，视频任务天然异步 |
| 视频处理 | FFmpeg | 6.x | delogo 滤镜，CPU 即可，零授权费 |
| 图像检测 | OpenCV | 4.x | 模板匹配，CPU 可行 |
| AI 修复 | ProPainter / LaMa | 三期 | 开源，需 GPU 加速 |
| 对象存储 | MinIO | 最新 | S3 兼容，自托管免费 |
| 数据库 | SQLite → PostgreSQL | — | 本地零配置，上云再迁移 |
| 反向代理 | Nginx | — | SSL 终结、静态资源 |
| 容器化 | Docker + Compose | — | 一键本地/云端部署 |

### 4.2 为什么不选其他方案

| 方案 | 不选原因 |
|------|----------|
| 纯前端 Canvas 处理 | 性能不足，无法处理长视频，小程序内存限制 |
| Node.js 后端 | Python 在 FFmpeg/OpenCV/AI 生态更成熟 |
| uni-app | Taro 与 React 生态对 TS 支持更好（均可，非硬性） |
| 同步 API 处理 | 30s 视频处理可能 30–60s，会超时 |
| 视频存 API 服务器 | 带宽与磁盘压力大，应直传对象存储 |

---

## 5. 模块设计

### 5.1 模块划分

```mermaid
flowchart TB
    subgraph miniapp [apps/miniapp]
        Pages[页面模块]
        Components[组件模块]
        Services[API/选片服务]
        Store[状态管理]
    end

    subgraph api [services/api]
        Routers[路由层]
        ServicesBE[业务服务层]
        Repos[数据访问层]
        Processors[处理引擎]
        Tasks[Celery 任务]
    end

    Pages --> Components
    Pages --> Services
    Pages --> Store
    Services --> Routers
    Routers --> ServicesBE
    ServicesBE --> Repos
    ServicesBE --> Tasks
    Tasks --> Processors
    Repos --> DB[(Database)]
    Processors --> Storage[(MinIO)]
```

### 5.2 小程序模块

| 模块 | 职责 | 关键文件 |
|------|------|----------|
| 首页 | 选视频入口、功能说明 | `pages/index/` |
| 预览页 | 展示选中视频信息、确认/重选 | `pages/preview/` |
| 水印设置 | 预设模板 / 框选区域 | `pages/watermark/` |
| 处理页 | 上传进度、处理进度轮询 | `pages/process/` |
| 结果页 | 预览、保存相册、再处理 | `pages/result/` |
| video-picker | 封装 chooseMedia + 校验 | `services/video-picker.ts` |
| api-client | HTTP 请求、Token 管理 | `services/api.ts` |
| RegionSelector | 可拖拽框选组件（阶段二） | `components/RegionSelector/` |

### 5.3 后端模块

| 模块 | 职责 | 关键文件 |
|------|------|----------|
| auth | 微信 code2session、JWT 签发 | `routers/auth.py` |
| tasks | 任务 CRUD、上传凭证、状态查询 | `routers/tasks.py` |
| upload | 预签名 URL 生成 | `services/upload.py` |
| processor | 处理引擎抽象与实现 | `processors/` |
| celery_tasks | 异步任务定义 | `tasks/video_tasks.py` |
| cleanup | 过期文件定时清理 | `tasks/cleanup_tasks.py` |
| rate_limit | 用户日限额校验 | `services/rate_limit.py` |

### 5.4 处理引擎插件架构

```python
# 抽象接口（processors/base.py）
class VideoProcessor(Protocol):
    def process(
        self,
        input_path: str,
        output_path: str,
        regions: list[Region],
        options: dict | None = None,
    ) -> ProcessResult: ...

# 实现
processors/ffmpeg_delogo.py   # 阶段一、二
processors/opencv_detect.py   # 阶段三a
processors/ai_inpaint.py      # 阶段三b
```

引擎选择由任务的 `mode` 字段决定：

| mode | 引擎 | 说明 |
|------|------|------|
| `template` | FFmpeg delogo | 预设位置模板 |
| `manual` | FFmpeg delogo | 用户框选坐标 |
| `auto_detect` | OpenCV + FFmpeg | 自动检测 + 确认 |
| `ai_inpaint` | ProPainter 等 | 深度修复 |

---

## 6. API 设计

### 6.1 通用约定

- Base URL：`https://api.example.com/api/v1`
- 认证：`Authorization: Bearer <jwt_token>`
- 响应格式：

```json
{
  "code": 0,
  "message": "ok",
  "data": { }
}
```

- 错误码：

| code | 含义 |
|------|------|
| 0 | 成功 |
| 40001 | 参数错误 |
| 40101 | 未登录 |
| 40301 | 超出日限额 |
| 40401 | 任务不存在 |
| 50001 | 服务器内部错误 |
| 50002 | 视频处理失败 |

### 6.2 接口列表

#### POST /auth/login

微信登录，换取 JWT。

**请求：**
```json
{ "code": "wx_login_code" }
```

**响应：**
```json
{
  "token": "eyJ...",
  "user": { "id": "uuid", "openid": "..." }
}
```

#### POST /tasks

创建去水印任务，返回上传凭证。

**请求：**
```json
{
  "filename": "video.mp4",
  "file_size": 12345678,
  "duration": 30,
  "mode": "template",
  "regions": [
    { "x": 0.85, "y": 0.02, "w": 0.12, "h": 0.08 }
  ]
}
```

> `regions` 使用归一化坐标（0–1），相对于视频原始宽高。

**响应：**
```json
{
  "task_id": "uuid",
  "upload_url": "https://minio.../presigned",
  "upload_headers": {},
  "expires_in": 3600
}
```

#### PUT /tasks/{task_id}/upload-complete

确认上传完成，触发异步处理。

**响应：**
```json
{ "task_id": "uuid", "status": "queued" }
```

#### GET /tasks/{task_id}

查询任务状态与进度。

**响应：**
```json
{
  "task_id": "uuid",
  "status": "processing",
  "progress": 65,
  "stage": "processing",
  "result_url": null,
  "error_message": null,
  "created_at": "2025-06-23T10:00:00Z",
  "expires_at": "2025-06-24T10:00:00Z"
}
```

**status 枚举：** `pending` | `uploading` | `queued` | `processing` | `completed` | `failed`

**stage 枚举（progress 细分）：** `upload` | `download` | `processing` | `upload_result`

#### GET /tasks/{task_id}/result

获取结果视频下载 URL（completed 状态可用）。

**响应：**
```json
{
  "result_url": "https://...",
  "expires_in": 3600
}
```

#### GET /users/me/quota

查询当日剩余次数。

**响应：**
```json
{ "daily_limit": 5, "used": 2, "remaining": 3 }
```

### 6.3 任务状态机

```mermaid
stateDiagram-v2
    [*] --> pending: 创建任务
    pending --> uploading: 返回上传URL
    uploading --> queued: 确认上传完成
    queued --> processing: Worker 消费
    processing --> completed: 处理成功
    processing --> failed: 处理失败
    failed --> queued: 自动重试1次
    completed --> [*]
    failed --> [*]
```

---

## 7. 数据库设计

### 7.1 ER 关系

```mermaid
erDiagram
    users ||--o{ tasks : creates
    users ||--o{ usage_logs : has
    tasks ||--o| usage_logs : records

    users {
        uuid id PK
        string openid UK
        string platform
        datetime created_at
        datetime updated_at
    }

    tasks {
        uuid id PK
        uuid user_id FK
        string status
        string mode
        json regions
        string input_key
        string output_key
        int progress
        string stage
        string error_message
        int duration_sec
        int file_size
        datetime created_at
        datetime updated_at
        datetime expires_at
    }

    usage_logs {
        uuid id PK
        uuid user_id FK
        uuid task_id FK
        int duration_sec
        datetime created_at
    }
```

### 7.2 表结构详情

#### users

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID PK | 用户 ID |
| openid | VARCHAR(64) UNIQUE | 微信 openid |
| platform | VARCHAR(20) | wechat / douyin / alipay |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### tasks

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID PK | 任务 ID |
| user_id | UUID FK | 所属用户 |
| status | VARCHAR(20) | 任务状态 |
| mode | VARCHAR(20) | template / manual / auto_detect / ai_inpaint |
| regions | JSON | 水印区域数组 |
| input_key | VARCHAR(255) | MinIO 输入对象键 |
| output_key | VARCHAR(255) | MinIO 输出对象键 |
| progress | INT | 0–100 |
| stage | VARCHAR(20) | 当前阶段 |
| error_message | TEXT | 失败原因 |
| duration_sec | INT | 视频时长 |
| file_size | BIGINT | 文件大小字节 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |
| expires_at | TIMESTAMP | 结果过期时间 |

#### usage_logs

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID PK | 记录 ID |
| user_id | UUID FK | 用户 |
| task_id | UUID FK | 关联任务 |
| duration_sec | INT | 视频时长 |
| created_at | TIMESTAMP | 使用时间 |

### 7.3 索引

```sql
CREATE INDEX idx_tasks_user_id ON tasks(user_id);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_expires_at ON tasks(expires_at);
CREATE INDEX idx_usage_logs_user_created ON usage_logs(user_id, created_at);
```

---

## 8. 小程序端设计

### 8.1 页面路由

| 路径 | 页面 | 阶段 |
|------|------|------|
| /pages/index/index | 首页 | 一 |
| /pages/preview/index | 视频预览确认 | 一 |
| /pages/watermark/index | 水印位置设置 | 一/二 |
| /pages/process/index | 处理进度 | 一 |
| /pages/result/index | 结果展示 | 一 |

### 8.2 本地相册选视频（核心）

**API：** `Taro.chooseMedia`

```typescript
// services/video-picker.ts
export interface PickedVideo {
  tempFilePath: string
  thumbTempFilePath: string
  duration: number      // 秒
  size: number          // 字节
}

export async function pickVideoFromAlbum(): Promise<PickedVideo | null> {
  try {
    const res = await Taro.chooseMedia({
      count: 1,
      mediaType: ['video'],
      sourceType: ['album'],
      maxDuration: 60,
      sizeType: ['original'],
    })
    const file = res.tempFiles[0]
    return {
      tempFilePath: file.tempFilePath,
      thumbTempFilePath: file.thumbTempFilePath,
      duration: file.duration,
      size: file.size,
    }
  } catch (err) {
    if (isUserCancel(err)) return null
    throw err
  }
}

export function validateVideo(video: PickedVideo): string | null {
  if (video.duration > 60) return '请选择 60 秒以内的视频'
  if (video.size > 50 * 1024 * 1024) return '视频过大，请先压缩或剪辑后重试'
  return null
}
```

### 8.3 交互流程

```mermaid
flowchart TD
    Start([进入首页]) --> Login{已登录?}
    Login -->|否| WxLogin[微信登录]
    WxLogin --> SelectBtn
    Login -->|是| SelectBtn[点击从相册选择视频]
    SelectBtn --> ChooseMedia[Taro.chooseMedia]
    ChooseMedia --> Cancel{用户取消?}
    Cancel -->|是| Start
    Cancel -->|否| Validate{本地校验}
    Validate -->|失败| Toast[提示错误] --> SelectBtn
    Validate -->|通过| Preview[预览页]
    Preview --> ReSelect{重新选择?}
    ReSelect -->|是| ChooseMedia
    ReSelect -->|否| Watermark[选择水印位置]
    Watermark --> CreateTask[创建任务+获取上传URL]
    CreateTask --> Upload[上传视频到MinIO]
    Upload --> Confirm[确认上传完成]
    Confirm --> Poll[轮询处理进度]
    Poll --> Done{处理完成?}
    Done -->|失败| ErrorPage[错误提示+重试]
    Done -->|成功| Result[结果预览]
    Result --> Save[保存到相册]
    Save --> End([完成])
```

### 8.4 预设水印位置模板

区域以归一化坐标表示，后端按视频实际分辨率换算像素：

| 模板 ID | 位置 | 默认 region (x, y, w, h) |
|---------|------|--------------------------|
| top_left | 左上角 | (0.02, 0.02, 0.15, 0.08) |
| top_right | 右上角 | (0.83, 0.02, 0.15, 0.08) |
| bottom_left | 左下角 | (0.02, 0.90, 0.15, 0.08) |
| bottom_right | 右下角 | (0.83, 0.90, 0.15, 0.08) |
| bottom_center | 底部居中 | (0.30, 0.90, 0.40, 0.08) |

### 8.5 框选组件设计（阶段二）

- 在视频首帧 `<Video>` 或 `<Image>` 上叠加 `<Canvas>` 或绝对定位 div
- 用户拖拽生成矩形，支持 8 方向缩放
- 显示坐标时：`pixelCoord = normalizedCoord × videoOriginalSize`
- 小程序端获取原始分辨率：通过 `Taro.getVideoInfo({ src })`

### 8.6 权限配置

**app.config.ts：**
```typescript
export default defineAppConfig({
  permission: {
    'scope.writePhotosAlbum': {
      desc: '保存处理后的视频到您的相册',
    },
  },
  requiredPrivateInfos: [], // chooseMedia 在隐私指引中配置
})
```

**微信后台隐私保护指引：** 勾选「选中的视频」

---

## 9. 后端服务设计

### 9.1 服务分层

```
routers/          # HTTP 入口，参数校验
  ├── auth.py
  └── tasks.py
services/         # 业务逻辑
  ├── auth_service.py
  ├── task_service.py
  ├── upload_service.py
  └── rate_limit_service.py
repositories/     # 数据访问
  ├── user_repo.py
  └── task_repo.py
processors/       # 视频处理引擎
  ├── base.py
  └── ffmpeg_delogo.py
tasks/            # Celery 异步任务
  ├── video_tasks.py
  └── cleanup_tasks.py
models/           # SQLAlchemy ORM
schemas/          # Pydantic 请求/响应模型
core/             # 配置、依赖注入、安全
```

### 9.2 Celery 任务流程

```python
@celery_app.task(bind=True, max_retries=1)
def process_video_task(self, task_id: str):
    task = get_task(task_id)
    update_task(task_id, status="processing", progress=10, stage="download")

    # 1. 从 MinIO 下载
    input_path = download_to_temp(task.input_key)
    update_task(task_id, progress=30)

    # 2. 选择处理引擎
    processor = get_processor(task.mode)
    output_path = f"/tmp/{task_id}_out.mp4"
    update_task(task_id, progress=40, stage="processing")

    # 3. 执行处理
    result = processor.process(input_path, output_path, task.regions)
    update_task(task_id, progress=80, stage="upload_result")

    # 4. 上传结果
    output_key = upload_result(task_id, output_path)
    update_task(task_id, status="completed", progress=100, output_key=output_key)

    # 5. 清理临时文件
    cleanup_temp(input_path, output_path)
```

### 9.3 进度映射

| progress | stage | 说明 |
|----------|-------|------|
| 0–10 | upload | 小程序上传中（前端维护） |
| 10–30 | download | Worker 下载原视频 |
| 30–80 | processing | FFmpeg/AI 处理中 |
| 80–100 | upload_result | 上传结果到 MinIO |

### 9.4 定时清理任务

Celery Beat 每小时执行：

1. 查询 `expires_at < now()` 的任务
2. 删除 MinIO 中对应的 input/output 对象
3. 更新任务记录（可选软删除或标记 expired）

---

## 10. 视频处理引擎

### 10.1 阶段一/二：FFmpeg delogo

**原理：** 对指定矩形区域进行插值模糊填充，适合固定位置、不透明水印。

**坐标换算：**
```python
def to_pixel_region(region: NormalizedRegion, width: int, height: int) -> PixelRegion:
    return PixelRegion(
        x=int(region.x * width),
        y=int(region.y * height),
        w=int(region.w * width),
        h=int(region.h * height),
    )
```

**单区域命令：**
```bash
ffmpeg -y -i input.mp4 \
  -vf "delogo=x=10:y=10:w=120:h=40:show=0" \
  -c:a copy \
  output.mp4
```

**多区域滤镜链：**
```bash
-vf "delogo=x=10:y=10:w=120:h=40,delogo=x=800:y=500:w=200:h=60"
```

**限制：**
- 区域不能贴边（delogo 要求 x/y/w/h 留 1–2 像素边距）
- 半透明/动态水印效果差，需阶段三 AI

### 10.2 阶段三a：OpenCV 自动检测

**流程：**
1. 抽取视频首帧或前 N 帧
2. 边缘检测 + 轮廓分析，或使用用户提供的模板图做 `matchTemplate`
3. 返回候选区域列表
4. 用户在小程序确认后再调用 FFmpeg delogo

### 10.3 阶段三b：AI 深度修复

**适用：** 半透明动态水印、大面积水印

**候选模型：**

| 模型 | 特点 | 算力 |
|------|------|------|
| ProPainter | 视频 inpainting，效果较好 | GPU 推荐 |
| E2FGVI-HQ | 时序一致性较好 | GPU 推荐 |
| LaMa | 单帧修复，可逐帧处理 | CPU 可行但慢 |

**部署建议：**
- 独立 GPU Worker 容器，按需启停
- 作为付费/限次功能（如 1 次/天免费，超出需积分）
- 处理超时设为 10 分钟

---

## 11. 部署架构

### 11.1 Docker Compose 服务

```yaml
# docker-compose.yml 结构概览
services:
  nginx:
    ports: ["443:443", "80:80"]
    depends_on: [api]

  api:
    build: ./services/api
    ports: ["8000:8000"]
    environment:
      - DATABASE_URL=sqlite:///data/app.db
      - REDIS_URL=redis://redis:6379/0
      - MINIO_ENDPOINT=minio:9000
      - WECHAT_APP_ID=${WECHAT_APP_ID}
      - WECHAT_APP_SECRET=${WECHAT_APP_SECRET}
    volumes:
      - app_data:/data

  worker:
    build: ./services/api
    command: celery -A app.tasks worker -l info -c 2
    depends_on: [redis, minio]

  beat:
    build: ./services/api
    command: celery -A app.tasks beat -l info

  redis:
    image: redis:7-alpine

  minio:
    image: minio/minio
    ports: ["9000:9000", "9001:9001"]
    command: server /data --console-address ":9001"
    volumes:
      - minio_data:/data

volumes:
  app_data:
  minio_data:
```

### 11.2 环境变量

| 变量 | 说明 | 示例 |
|------|------|------|
| WECHAT_APP_ID | 微信小程序 AppID | wx... |
| WECHAT_APP_SECRET | 微信小程序 Secret | — |
| JWT_SECRET | JWT 签名密钥 | 随机 32+ 字符 |
| DATABASE_URL | 数据库连接 | sqlite:///data/app.db |
| REDIS_URL | Redis 连接 | redis://redis:6379/0 |
| MINIO_ENDPOINT | MinIO 地址 | minio:9000 |
| MINIO_ACCESS_KEY | MinIO 密钥 | minioadmin |
| MINIO_SECRET_KEY | MinIO 密钥 | minioadmin |
| MINIO_BUCKET | 存储桶名 | shuiyin |
| MAX_VIDEO_DURATION | 最大时长秒 | 60 |
| MAX_VIDEO_SIZE | 最大体积字节 | 52428800 |
| DAILY_QUOTA | 日免费次数 | 5 |
| RESULT_TTL_HOURS | 结果保留小时 | 24 |

### 11.3 本地开发

```bash
# 1. 复制环境变量
cp .env.example .env

# 2. 启动所有服务
docker compose up -d

# 3. 小程序开发
cd apps/miniapp && npm run dev:weapp

# 4. 微信开发者工具导入 dist 目录
# 勾选「不校验合法域名」进行本地联调
```

### 11.4 云服务器部署

```mermaid
flowchart TB
    DNS[域名 DNS] --> Server[云服务器 2C4G]
    Server --> Nginx
    Nginx --> DockerCompose[Docker Compose]
    DockerCompose --> Services[api/worker/redis/minio]

    MP[微信小程序] -->|HTTPS| Nginx
    MP -->|直传| MinIO

    subgraph wechat [微信后台配置]
        RequestDomain[request 合法域名]
        UploadDomain[uploadFile 合法域名]
        DownloadDomain[downloadFile 合法域名]
    end
```

**步骤：**
1. 购买云服务器（2核4G 起）+ 备案域名
2. 安装 Docker & Docker Compose
3. 配置 Nginx + Let's Encrypt（certbot）
4. `docker compose up -d` 启动服务
5. 微信后台配置服务器域名白名单
6. 提交小程序审核

### 11.5 扩展路径

| 阶段 | 扩展方式 |
|------|----------|
| 流量增大 | 水平增加 Worker 容器 `-c` 并发 |
| 存储增大 | MinIO → 阿里云 OSS（S3 兼容，改 endpoint） |
| 数据库 | SQLite → 托管 PostgreSQL |
| AI 功能 | 独立 GPU 节点，仅 ai_inpaint 任务路由到 GPU Worker |

---

## 12. 安全与合规

### 12.1 安全措施

| 措施 | 说明 |
|------|------|
| HTTPS 全链路 | Nginx SSL 终结，MinIO 内网通信 |
| JWT 鉴权 | 所有 API 需 Token，过期时间 7 天 |
| 预签名 URL | 上传/下载限时有效（默认 1h） |
| 文件类型校验 | 后端 Magic Number 校验，不仅看扩展名 |
| 坐标边界校验 | regions 值域 0–1，像素坐标不越界 |
| 速率限制 | 用户日配额 + IP 级全局 QPS 限制 |
| 临时文件清理 | Worker 处理完立即删除 /tmp 文件 |

### 12.2 数据隐私

- 视频文件最长保留 24 小时
- 不持久化用户视频内容到数据库（仅存对象键）
- 用户注销时可删除关联 tasks 和 storage 对象
- 隐私政策说明数据收集范围与保留策略

### 12.3 微信小程序审核要点

- 类目选择：工具 → 图片/音视频处理 或 办公
- 功能描述强调「用户自有内容编辑」
- 不提供 URL 粘贴下载、批量处理功能
- 首页展示用户协议与免责声明入口

---

## 13. 分阶段实施计划

### 13.1 里程碑

```mermaid
gantt
    title 开发里程碑
    dateFormat YYYY-MM-DD
    section 阶段一 MVP
    项目初始化与Docker环境       :m1a, 2025-06-24, 3d
    后端API与FFmpeg Worker         :m1b, after m1a, 5d
    小程序相册选片与上传           :m1c, after m1a, 5d
    本地端到端联调                 :m1d, after m1b, 2d
    微信审核准备与内测             :m1e, after m1d, 3d
    section 阶段二 框选
    框选UI组件开发                 :m2a, after m1e, 4d
    多区域delogo与坐标换算         :m2b, after m1e, 3d
    进度优化与错误处理             :m2c, after m2a, 2d
    section 阶段三 AI
    OpenCV自动检测                 :m3a, after m2c, 7d
    AI修复模型PoC                  :m3b, after m3a, 14d
    section 部署
    云服务器部署与域名配置         :m4a, after m1e, 3d
```

### 13.2 阶段一：MVP（第 1–3 周）

**交付物：**
- [ ] Docker Compose 一键启动环境
- [ ] FastAPI：登录、创建任务、上传、查询状态
- [ ] Celery Worker：FFmpeg delogo 固定模板
- [ ] Taro 小程序：相册选视频 → 预览 → 选模板 → 上传 → 结果保存
- [ ] 本地端到端联调通过

**验收标准：**
- 60 秒内 720p MP4，固定右下角水印，处理时间 < 90 秒
- 结果可保存到手机相册
- 超限/格式错误有明确提示

### 13.3 阶段二：手动框选（第 4–5 周）

**交付物：**
- [ ] RegionSelector 框选组件
- [ ] 多区域（最多 3 个）delogo
- [ ] 归一化坐标 ↔ 像素坐标换算
- [ ] 处理进度细分展示

### 13.4 阶段三：AI 智能（第 6–8 周，可选）

**交付物：**
- [ ] OpenCV 自动检测 + 用户确认
- [ ] AI 修复 PoC（GPU 环境）
- [ ] 付费/限次策略（可选）

### 13.5 任务清单

| ID | 任务 | 阶段 | 状态 |
|----|------|------|------|
| T1 | 初始化 monorepo 目录结构 | 一 | 待开始 |
| T2 | Docker Compose 环境搭建 | 一 | 待开始 |
| T3 | 后端 API + FFmpeg Worker | 一 | 待开始 |
| T4 | 小程序相册选视频 + 上传 | 一 | 待开始 |
| T5 | 本地端到端联调 | 一 | 待开始 |
| T6 | 框选 UI + 多区域处理 | 二 | 待开始 |
| T7 | 云服务器部署 + 域名 | 一/二 | 待开始 |
| T8 | OpenCV + AI 模型集成 | 三 | 待开始 |

---

## 14. 测试策略

### 14.1 测试分层

| 层级 | 范围 | 工具 |
|------|------|------|
| 单元测试 | processor 坐标换算、regions 校验 | pytest |
| 集成测试 | API + DB + Redis | pytest + httpx |
| 端到端测试 | 上传 → 处理 → 下载完整链路 | pytest + MinIO test container |
| 小程序测试 | 选片、上传、保存 | 微信开发者工具 + 真机 |

### 14.2 关键测试用例

| 用例 | 输入 | 期望 |
|------|------|------|
| 正常 delogo | 30s MP4 + 右下水印 | completed，水印区域模糊消失 |
| 超长视频 | 90s 视频 | 前端拦截，提示超时长 |
| 超大文件 | 80MB 视频 | 前端拦截，提示过大 |
| 越界坐标 | x=0.99, w=0.05 | 后端校验失败，400 |
| 日限额 | 第 6 次请求 | 403，提示超出限额 |
| 处理超时 | 5 分钟+ 视频 | failed，可重试 |
| 用户取消选片 | chooseMedia cancel | 静默返回，无报错 |

### 14.3 测试视频样本

准备以下样本集（存于 `tests/fixtures/`）：
- 720p 30s MP4，右下角固定 Logo
- 1080p 15s MOV，左上角文字水印
- 无水印对照组
- 多水印（两个角标）

---

## 15. 运维与监控

### 15.1 日志

- 结构化 JSON 日志（Python `structlog`）
- 每任务记录：task_id、耗时、输入大小、处理引擎、成功/失败

### 15.2 健康检查

| 端点 | 说明 |
|------|------|
| GET /health | API 存活 |
| GET /health/ready | DB + Redis + MinIO 连通性 |

### 15.3 监控指标（初期可人工，后期接入 Prometheus）

| 指标 | 告警阈值 |
|------|----------|
| 任务队列长度 | > 20 |
| 任务失败率 | > 10% / 小时 |
| 平均处理耗时 | > 120s |
| MinIO 磁盘使用率 | > 80% |
| Worker 内存 | > 85% |

### 15.4 备份

- SQLite：每日 volume 快照（上云后改 PostgreSQL 自动备份）
- MinIO：非持久核心数据，24h 清理；无需长期备份

---

## 16. 成本估算

### 16.1 开发阶段

| 项目 | 成本 |
|------|------|
| 本地 Docker 开发 | 免费 |
| 微信小程程序号 | 免费（个人）/ 300 元/年（企业） |
| 域名 + 备案 | 域名 ~50 元/年 |

### 16.2 生产运行（MVP）

| 项目 | 规格 | 月成本 |
|------|------|--------|
| 云服务器 | 2核4G 轻量 | 50–80 元 |
| 域名 | 已有 | — |
| SSL 证书 | Let's Encrypt | 免费 |
| 对象存储 | MinIO 自建 | 含在服务器 |
| **合计** | | **约 50–80 元/月** |

### 16.3 AI 阶段增量

| 项目 | 规格 | 月成本 |
|------|------|--------|
| GPU 云服务器 | 1×T4 按量 | 500–2000 元 |
| 或 Serverless GPU | 按调用 | 视用量 |

建议 AI 功能作为增值，用限次/付费覆盖 GPU 成本。

---

## 17. 风险与应对

| 风险 | 影响 | 概率 | 应对 |
|------|------|------|------|
| 微信小程序审核不通过 | 无法上线 | 中 | 强调工具定位、免责声明、无侵权功能 |
| delogo 效果不理想 | 用户满意度低 | 高 | 管理预期；阶段二框选；阶段三 AI |
| 视频处理超时 | 任务失败 | 中 | 限制时长/体积；排队提示；加 Worker |
| 服务器 CPU 不足 | 排队时间长 | 中 | 限流；水平扩展 Worker |
| 版权法律纠纷 | 法律风险 | 低 | 用户协议；24h 删除；举报机制 |
| 微信 API 变更 | 选片失败 | 低 | 关注官方文档；Taro 及时升级 |
| MinIO 磁盘满 | 上传失败 | 中 | 定时清理；磁盘监控告警 |

---

## 18. 项目目录结构

```
shuiyin/
├── apps/
│   └── miniapp/                    # Taro 小程序
│       ├── config/
│       │   ├── index.ts
│       │   └── dev.ts
│       ├── src/
│       │   ├── app.config.ts
│       │   ├── app.ts
│       │   ├── pages/
│       │   │   ├── index/          # 首页
│       │   │   ├── preview/        # 预览确认
│       │   │   ├── watermark/      # 水印设置
│       │   │   ├── process/        # 处理进度
│       │   │   └── result/         # 结果页
│       │   ├── components/
│       │   │   └── RegionSelector/ # 框选组件（阶段二）
│       │   ├── services/
│       │   │   ├── api.ts
│       │   │   └── video-picker.ts
│       │   ├── stores/
│       │   │   └── task.ts
│       │   └── utils/
│       │       └── format.ts
│       ├── package.json
│       └── project.config.json
├── services/
│   └── api/                        # FastAPI 后端
│       ├── app/
│       │   ├── main.py
│       │   ├── core/
│       │   │   ├── config.py
│       │   │   ├── security.py
│       │   │   └── deps.py
│       │   ├── routers/
│       │   │   ├── auth.py
│       │   │   └── tasks.py
│       │   ├── services/
│       │   │   ├── auth_service.py
│       │   │   ├── task_service.py
│       │   │   ├── upload_service.py
│       │   │   └── rate_limit_service.py
│       │   ├── repositories/
│       │   │   ├── user_repo.py
│       │   │   └── task_repo.py
│       │   ├── models/
│       │   │   ├── user.py
│       │   │   └── task.py
│       │   ├── schemas/
│       │   │   ├── auth.py
│       │   │   └── task.py
│       │   ├── processors/
│       │   │   ├── base.py
│       │   │   ├── ffmpeg_delogo.py
│       │   │   ├── opencv_detect.py    # 阶段三
│       │   │   └── ai_inpaint.py       # 阶段三
│       │   └── tasks/
│       │       ├── celery_app.py
│       │       ├── video_tasks.py
│       │       └── cleanup_tasks.py
│       ├── tests/
│       │   ├── fixtures/
│       │   └── test_processors.py
│       ├── requirements.txt
│       └── Dockerfile
├── deploy/
│   ├── nginx/
│   │   └── nginx.conf
│   └── certbot/
├── docs/
│   └── PROJECT_PLAN.md             # 本文档
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env.example
└── README.md
```

---

## 附录 A：核心数据流时序图

```mermaid
sequenceDiagram
    participant User as 用户
    participant MP as 小程序
    participant API as FastAPI
    participant Redis as Redis
    participant Worker as CeleryWorker
    participant MinIO as MinIO
    participant DB as Database

    User->>MP: 从相册选择视频
    MP->>MP: 本地校验时长/大小
    User->>MP: 确认预览+选择水印位置
    MP->>API: POST /auth/login
    API-->>MP: JWT Token
    MP->>API: POST /tasks
    API->>DB: 创建任务记录
    API->>MinIO: 生成预签名上传URL
    API-->>MP: task_id + upload_url
    MP->>MinIO: PUT 上传视频文件
    MP->>API: PUT /tasks/{id}/upload-complete
    API->>Redis: 入队 process_video_task
    API-->>MP: status=queued

    loop 每2秒轮询
        MP->>API: GET /tasks/{id}
        API-->>MP: progress + status
    end

    Redis->>Worker: 消费任务
    Worker->>MinIO: 下载原视频
    Worker->>Worker: FFmpeg delogo 处理
    Worker->>MinIO: 上传结果视频
    Worker->>DB: 更新 status=completed

    MP->>API: GET /tasks/{id}
    API-->>MP: result_url
    User->>MP: 预览结果
    User->>MP: 保存到相册
    MP->>MP: saveVideoToPhotosAlbum
```

---

## 附录 B：第一期开工 Checklist

- [ ] 注册微信小程序，获取 AppID / AppSecret
- [ ] 初始化 monorepo 目录
- [ ] 编写 `docker-compose.yml` 与 `.env.example`
- [ ] 实现 FastAPI 最小 API（login + tasks）
- [ ] 实现 Celery Worker + FFmpeg delogo
- [ ] 初始化 Taro 项目，实现 chooseMedia 选片
- [ ] 本地 Docker 联调通过
- [ ] 购买域名 + 备案（可与开发并行）
- [ ] 云服务器部署 + SSL
- [ ] 微信后台配置服务器域名
- [ ] 配置隐私保护指引
- [ ] 提交审核

---

*文档结束。如需进入开发阶段，可从「附录 B Checklist」第一项开始执行。*
