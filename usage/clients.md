---
title: 客户端接入
description: 各类播放客户端连接 FYMS
published: true
date: 2026-04-07T00:00:00.000Z
tags: 使用, 客户端
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 客户端接入

FYMS 提供完整的 Emby API 兼容层，所有支持 Emby 的客户端都可以直接连接，**无需任何改造**。

## 支持的客户端

| 客户端 | 服务器地址填写 | 备注 |
|--------|---------------|------|
| **Infuse**（iOS/macOS/tvOS） | `http://服务器IP:8961` | 推荐 |
| **Emby for iOS / Android** | `http://服务器IP:8961` | |
| **Emby for Apple TV** | `http://服务器IP:8961` | |
| **Emby Theater (PC)** | `http://服务器IP:8961` | |
| **Emby Gateway** | upstream `http://服务器IP:8961` | 作为下游媒体源 |

## 登录方式

使用在 FYMS 后台创建的用户名和密码即可登录。如果是从原 Emby 迁移过来的，导入 `users.db` 后原密码也可继续使用。

## API Key 使用

FYMS 支持创建 API Key 用于第三方集成（如 Tautulli、自定义脚本等）：

1. 进入 `管理 → API Keys`
2. 创建新 Key 并复制
3. 调用时通过 `X-Emby-Token` Header 或 `api_key` Query 参数传递

## 反向代理

如果将 FYMS 部署在 Nginx 后面，请确保：

```nginx
location / {
    proxy_pass http://127.0.0.1:8961;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # WebSocket
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    # 大文件上传 / 长连接
    client_max_body_size 0;
    proxy_buffering off;
    proxy_read_timeout 86400;
}
```

FYMS 后端的请求日志会自动从 `X-Forwarded-For` / `X-Real-IP` 取真实客户端 IP。
