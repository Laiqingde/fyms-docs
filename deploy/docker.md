---
title: Docker Compose 部署
description: 使用 Docker Compose 一键部署 FYMS
published: true
date: 2026-04-07T00:00:00.000Z
tags: 部署, docker
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# Docker Compose 部署（推荐）

## 快速开始

```bash
# 下载 docker-compose.yml
curl -O https://raw.githubusercontent.com/ffoocn/fyms/main/docker-compose.yml

# 启动（包含 PostgreSQL + Redis）
docker compose up -d

# 访问
http://服务器IP:8961
```

## docker-compose.yml 示例

```yaml
services:
  fyms:
    image: eianz/fyms:latest
    ports:
      - "8961:8961"          # 左边可改为宿主机自定义端口
    volumes:
      - ./data:/app/data     # 应用数据目录
      - /mnt:/mnt:ro         # 媒体文件目录（建议只读）
    environment:
      - DB_HOST=db
      - REDIS_HOST=redis
      - REDIS_PASSWORD=fyms_redis_secret
```

## 数据目录权限

- 新版镜像默认**不再固定 uid=1000** 运行
- 宿主机的 `./data` 不需要再手工 chmod 777
- 普通目录权限即可，如 `755` 或 `775`

## 旧版升级注意事项

- 重建容器后建议执行一次媒体库**重扫**
- 历史条目的本地海报/背景图路径会被自动回填到数据库
- 平台库 logo 已直接内置到后端源码，发布目录不再依赖 `logo/` 资源目录

## 媒体目录挂载建议

```yaml
volumes:
  - /mnt/movies:/mnt/movies:ro    # 电影
  - /mnt/tv:/mnt/tv:ro            # 剧集
  - /mnt/strm:/mnt/strm:ro        # STRM 文件
```

只读挂载可避免扫描器误写媒体目录。如需写入 NFO/海报到媒体目录，则去掉 `:ro` 并参考[元数据保存位置](/config/metadata)。
