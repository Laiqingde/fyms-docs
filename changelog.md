---
title: 变更与修复记录
description: Bug 修复与性能优化历史
published: true
date: 2026-04-07T00:00:00.000Z
tags: 变更
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 变更与修复记录

## Bug 修复

### 图片服务 500 错误（images.go）

- **WebP 支持**：注册 `golang.org/x/image/webp` 解码器，解决 WebP 在缩放时解码失败返回 500 的问题
- **缩放降级策略**：`resizeImage` 失败时不再 500，改为退回原图直接发送
- **缩放缓存**：缩放后的图片缓存到 `data/cache/`，避免 SMB/NFS 上重复 IO
- **并发提升**：图片处理信号量从 3 提升到 10

### Docker 封面权限与本地海报回填（Dockerfile / scanner.go）

- 容器不再固定 uid=1000，避免 bind mount 必须 777
- 单文件电影支持本地海报识别
- 重扫自动回填新增的本地海报路径

### 剧集排序（compat.go / item.go / scanner.go）

- `buildOrderBy` 支持 `IndexNumber`
- `getEpisodes` SQL 增加 `i.id ASC` 稳定排序键
- `ApplyNfoData` 不再用 NFO 标题覆盖 Episode 的 `sort_name`

### 搜索空白（library.go / compat.go）

- 同时支持 PascalCase / camelCase / 全小写参数名
- `GET /Items` 增加 `ParentId` + `Recursive` 支持
- `GET /Items` 增加 `StartIndex` 分页支持

### 元数据刮削保存（tmdb.go）

- 媒体目录写入失败时降级到 `data/metadata/`
- Season 海报写入同步增加降级保护
- 跳过以 `http` 开头的 STRM 远程路径
- 增强失败日志

### 任务总数实时统计（library.go / tmdb.go / probe_task.go）

- 刮削/探测总数在非运行态实时按数据库计算
- 任务快照与实时待处理数分离
- 统一统计口径
- 新增 `GET /Library/Tasks/Summary` 统一任务汇总入口

### 播放软件媒体信息获取（compat.go）

- `GET /Items` 增加父级 Series 图片标签 JOIN，Episode/Season 自动回退到父剧集图
- `TotalRecordCount` 改为独立 COUNT 查询返回真实总数
- `GET /Search/Hints` 同样补充图片回退

### 多版本合并深度修复（item.go / images.go / videos.go / compat.go / library.go）

参考 Jellyfin 核心源码全面重构，详见[多版本合并](/features/merge-versions)。

## 性能优化

### 媒体库扫描（scanner.go）

| 优化项 | 优化前 | 优化后 | 影响 |
|--------|--------|--------|------|
| 文件系统遍历 | countMediaEntries 预遍历 + 扫描再遍历 | 一次遍历收集 → 设总数 → 直接扫描 | NFS I/O 减半 |
| 扫描并发度 | 5 个 goroutine | 10 个 goroutine | 吞吐量翻倍 |
| ApplyNfoData | 每个 item 7+ 次独立 UPDATE | 1 次合并 UPDATE + 子查询 | DB 往返减少 ~70% |
| IsVideoExt | slice O(n) 线性搜索 | map O(1) 查找 | 高频调用开销消除 |
| NFO 正则解析 | 每个 NFO 编译 18+ 个正则 | 包级别预编译复用 | 消除重复编译 |
