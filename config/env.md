---
title: 环境变量参考
description: FYMS 全部环境变量说明
published: true
date: 2026-04-07T00:00:00.000Z
tags: 配置
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 环境变量参考

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `PORT` | `8961` | 服务监听端口 |
| `SERVER_NAME` | `FYMS` | 服务器名称（出现在客户端连接列表中） |
| `DB_HOST` | `localhost` | PostgreSQL 地址 |
| `DB_PORT` | `5432` | PostgreSQL 端口 |
| `DB_NAME` | `media_server` | 数据库名 |
| `DB_USER` | `postgres` | 数据库用户 |
| `DB_PASSWORD` | `postgres` | 数据库密码 |
| `DB_POOL_MAX` | `400` | 数据库连接池上限 |
| `REDIS_HOST` | `127.0.0.1` | Redis 地址 |
| `REDIS_PORT` | `6379` | Redis 端口 |
| `REDIS_PASSWORD` | *(空)* | Redis 密码（可选） |
| `FYMS_UPDATE_IMAGE_REPO` | `eianz/fyms` | 应用内更新使用的 Docker 镜像仓库 |
| `FYMS_UPDATE_GITHUB_REPO` | *(空)* | 可选，配置后后台显示对应 GitHub Releases 链接 |
| `FYMS_UPDATE_DOCKER_SOCKET` | `/var/run/docker.sock` | 应用内更新访问 Docker Engine 的 Socket 路径 |

## 调优建议

- **大用户量场景**：`DB_POOL_MAX` 默认 400 已经足以支撑约 4000 用户级别。PostgreSQL 端 `max_connections` 需相应调高（建议 500+）。
- **多客户端并发播放**：Redis 用于会话与缓存，无需特殊调优，但建议**单独部署**而不是与 PG 抢内存。
- **Docker Socket 安全**：仅在确实需要应用内自更新时才挂载 socket，其他场景下不要挂。
