---
title: 架构与目录
description: 项目源码结构
published: true
date: 2026-04-07T00:00:00.000Z
tags: 架构
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 架构与目录

## 源码结构

```
fyms/
├── main.go             # Go 后端入口
├── internal/           # Go 后端源码
│   ├── apperror/       # 错误类型
│   ├── assets/         # 内置资源（平台 logo 等）
│   ├── config/         # 配置加载
│   ├── database/       # 连接池与迁移
│   ├── dto/            # 数据传输对象
│   ├── gateway/        # Gateway 重定向引擎
│   ├── handlers/       # HTTP 路由处理
│   ├── middleware/     # 中间件（鉴权等）
│   ├── models/         # 数据模型
│   ├── services/       # 业务服务（扫描、TMDB、缓存等）
│   └── utils/          # 工具函数
├── migrations/         # PostgreSQL 数据库迁移（24 个 SQL）
├── web/                # Vue 3 前端
│   ├── src/            # 前端组件与页面
│   ├── package.json
│   └── dist/           # 构建产物
├── go.mod / go.sum
├── Dockerfile          # 多阶段构建
├── docker-compose.yml  # 一键部署
└── README.md
```

## 路由分组

后端注册了两套路由前缀：

- **根路径 `/`**：原生 FYMS API
- **`/emby`**：完全兼容的 Emby API（供 Infuse、Emby 客户端使用）

每组都注册了以下处理器：

- `RegisterSystemRoutes` — 系统状态、配置
- `RegisterUserRoutes` — 用户、登录、策略
- `RegisterLibraryRoutes` — 媒体库、扫描
- `RegisterPlaybackRoutes` — 播放会话、进度
- `RegisterVideoRoutes` — 视频流
- `RegisterImageRoutes` — 图片、海报、缩略图
- `RegisterCompatRoutes` — Emby 兼容路由（Items、Search 等）
- `RegisterStatsRoutes` — 统计与观测
- `RegisterWebhookRoutes` — Webhook
- `gateway.RegisterAPIRoutes` — 网关管理 API

## 前端打包方式

前端打包后，`web/dist` 通过 Go 的 `embed` 直接嵌入到二进制中，运行时无需额外文件。如果 `embed` 中没有打包，则回退到当前工作目录的 `web/dist/`。

## 数据库迁移

`migrations/` 下共 24 个 SQL 文件，按编号顺序自动执行，每个文件对应一个功能演进：

| 编号 | 内容 |
|------|------|
| 001 | 初始化 |
| 002 | 用户管理 |
| 003 | 元数据 |
| 004 | 多版本媒体 |
| 005 | mediainfo JSON |
| 006 | 扫描线程 |
| 007 | 去重 |
| 008 | API Keys |
| 009-011 | 播放活动 |
| 012 | 首页索引 |
| 013 | 解析路径 |
| 014 | 媒体库图片 |
| 015 | updated_at 索引 |
| 016-017 | Emby 密码与 ID |
| 018 | 网关配置 |
| 019 | studio 平台 |
| 020 | 媒体库排序 |
| 021 | 平台扫描状态 |
| 022 | TMDB 去重索引 |
| 023 | 项目合并 |
| 024 | 策略文件夹 |

启动时若工作目录存在 `migrations/` 则自动运行。
