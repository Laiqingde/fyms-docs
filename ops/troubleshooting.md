---
title: 故障排查
description: 常见问题与排查方法
published: true
date: 2026-04-07T00:00:00.000Z
tags: 运维
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 故障排查

## 日志位置

- **systemd 部署**：`journalctl -u fyms -f`
- **Docker 部署**：`docker logs -f fyms`
- **文件日志**：`data/logs/`（自动清理 7 天前的旧文件）

后端使用结构化日志（slog），包含 `error` / `warn` / `info` 级别。`status >= 500` 自动记 error，`status >= 400` 记 warn。

## 高频轮询请求不打印

为避免日志噪音，以下高频路径**不会输出请求日志**：

- `/Scan/Progress`
- `/Probe/Progress`
- `/Sessions`
- `/Ping`

排查这些路径相关问题时请直接看后端 SQL 日志或前端 Network 面板。

## 数据库连接失败

```
Failed to connect to database
```

排查清单：

1. PostgreSQL 是否在运行：`systemctl status postgresql`
2. `DB_HOST` / `DB_PORT` / `DB_USER` / `DB_PASSWORD` 是否正确
3. PostgreSQL 的 `pg_hba.conf` 是否允许该用户从对应来源连接
4. PostgreSQL 的 `listen_addresses` 是否包含 FYMS 所在网段
5. 数据库是否已创建（默认名 `media_server`）

## 图片返回 500

新版本已修复：

- 注册了 `golang.org/x/image/webp` 解码器，支持 WebP 缩放
- 缩放失败时不再返回 500，**自动退回原图**直接发送
- 已缩放图片缓存到 `data/cache/`，重复请求直接命中缓存
- 图片处理信号量从 3 提升到 10

如果仍然遇到，请检查：

- 媒体目录的图片文件是否可读
- `data/cache/` 是否有写入权限

## 客户端搜索结果为空

可能的原因：

- 客户端发送了 PascalCase 参数，旧版本没兼容 → 已修复，现在同时支持 PascalCase / camelCase / 全小写
- 客户端依赖 `ParentId` + `Recursive` → 已在 compat `/Items` 端点支持
- 客户端使用了 `StartIndex` 分页 → 已支持

## 客户端剧集顺序错乱

已修复：

- `buildOrderBy` 支持 `IndexNumber`（之前会退回到 `sort_name` 字母序）
- `getEpisodes` SQL 增加 `i.id ASC` 作为最终排序键，保证同集号的稳定排序

## 部分媒体信息获取不到

已修复（compat.go）：

- `GET /Items` 现在 JOIN 父级 Series 获取图片标签，Episode/Season 自身无图时会**回退到父剧集图片**
- `TotalRecordCount` 改为独立 COUNT 查询返回真实总数（之前误返回当前页长度，导致客户端以为已到末页）
- `GET /Search/Hints` 同样补充了图片回退

## 元数据写入媒体目录失败

如果配置为"媒体目录"模式，但媒体目录只读：

- 系统会**自动降级到 `data/metadata/`**，元数据不会丢失
- 后端日志会输出 `slog.Warn`，方便排查权限问题
- HTTP 路径（STRM 远程路径）会自动跳过

## 海报一直显示"无图"

旧条目首次入库时本地无图，后来补充了海报：

- 重新扫描该媒体库
- 系统会自动**回填图片路径与图片标签**到数据库
- 单文件电影也支持本地海报识别（同目录下的 `poster` / `cover` / `folder` / `thumb`）

## TMDB 代理不生效

修改代理配置后，正在执行的"刮削缺失元数据"批量任务**仍然使用旧代理**。

解决：**停止任务 → 等待结束 → 重新启动**。

后端日志会输出代理是否启用以及地址格式是否有效。

## Docker 数据目录权限问题

新版镜像不再固定 uid=1000：

- 宿主机的 `./data` **不需要** chmod 777
- 普通权限即可（`755` / `775`）
- 如果是从旧版升级，重建容器后建议执行一次媒体库重扫
