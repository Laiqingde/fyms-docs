---
title: 应用内自更新
description: 在管理后台直接检查并升级 Docker 镜像
published: true
date: 2026-04-07T00:00:00.000Z
tags: 部署, 升级
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 应用内自更新

FYMS 支持在后台 `管理 → 总览` 中检查更新、提示新版本并直接发起更新。**该功能仅面向 Docker 部署**。

## 前置条件

- `fyms` 容器需挂载 Docker Socket：`/var/run/docker.sock:/var/run/docker.sock`
- `fyms` 容器必须使用持久化的 `/app/data`（保存更新状态和更新前备份）
- 当前实例应为**单容器主实例**，不建议在多副本/编排集群中直接使用

## docker-compose.yml 示例

```yaml
services:
  fyms:
    image: eianz/fyms:latest
    volumes:
      - ./data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FYMS_UPDATE_IMAGE_REPO=eianz/fyms
      - FYMS_UPDATE_DOCKER_SOCKET=/var/run/docker.sock
```

## 更新流程

1. 管理员在后台点击 **检查更新**
2. 有新版本时点击 **立即更新**
3. FYMS 自动创建一份更新前**备份**
4. 通过 Docker API 拉取目标镜像并重建当前容器
5. 新容器启动后自动执行数据库迁移

## 注意事项

- 更新过程中页面连接**短暂中断是正常现象**
- 自更新本质上授予了容器**对 Docker 宿主机的控制权限**，安全风险高于外部 updater
- 首版仅支持 `stable` / `beta` 两个通道
- `FYMS_UPDATE_GITHUB_REPO` 是可选项，不配置时仍可正常按 Docker 镜像检查和更新
- 若更新失败，可先查看后台**更新日志**，再回退到旧镜像手工重启
