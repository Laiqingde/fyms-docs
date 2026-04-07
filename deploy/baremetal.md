---
title: 裸机部署
description: 不使用 Docker 直接运行 FYMS
published: true
date: 2026-04-07T00:00:00.000Z
tags: 部署
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 裸机部署

## 前置要求

- PostgreSQL 16+
- Redis 7+
- Linux x86_64

## 步骤

1. 从 [Releases](https://github.com/ffoocn/fyms/releases) 下载最新版本压缩包
2. 解压到目标目录，例如 `/opt/fyms`
3. 创建 PostgreSQL 数据库与用户
4. 配置环境变量
5. 启动二进制

## 配置环境变量

```bash
export PORT=8961
export DB_HOST=localhost
export DB_PORT=5432
export DB_NAME=media_server
export DB_USER=postgres
export DB_PASSWORD=postgres
export REDIS_HOST=127.0.0.1
export REDIS_PORT=6379
```

## 启动

```bash
cd /opt/fyms
./fyms
```

## systemd 服务

创建 `/etc/systemd/system/fyms.service`：

```ini
[Unit]
Description=FYMS Media Server
After=network.target postgresql.service redis.service

[Service]
Type=simple
WorkingDirectory=/opt/fyms
EnvironmentFile=/opt/fyms/.env
ExecStart=/opt/fyms/fyms
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

启用：

```bash
systemctl daemon-reload
systemctl enable --now fyms
systemctl status fyms
```

## 日志

后端使用结构化日志（slog），默认输出到 stdout。systemd 部署时通过 `journalctl -u fyms -f` 查看。

数据目录下还会保留 `data/logs/` 文件日志，自动清理 7 天前的旧文件。
