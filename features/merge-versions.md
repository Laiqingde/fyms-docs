---
title: 多版本合并
description: 同一电影多版本自动合并机制
published: true
date: 2026-04-07T00:00:00.000Z
tags: 特性
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 多版本合并

FYMS 参考 Jellyfin 核心源码（`Video.cs`、`BaseItemRepository.cs`、`DtoService.cs`）实现了完整的持久化多版本合并功能。

## 核心设计

### 按 studio 分组合并

合并**仅在相同平台（studio）内进行**，不再跨平台合并。

> Netflix 的电影和 HBO 的同一电影**不会**被合并，各自在各自的平台库中保持可见。

### 仅合并 Movie 类型

**Series（剧集）不参与合并**。

> Series 合并会导致 secondary 的剧集/季成为孤儿（无法通过 primary Series 访问），这是 Jellyfin 也未解决的已知限制，因此 FYMS 选择不合并剧集。

### 普通用户媒体库优先展示合并结果

普通媒体库浏览、最新内容与 Emby 兼容 `/Items` 列表会优先按当前库选择**一个代表项**——同一电影的多个物理版本只显示一条。进入详情/播放后再聚合为多个 `MediaSources`。

### 避免跨库主版本导致条目消失

如果某个合并组的 global primary 落在别的物理库，当前库**不会直接把本库版本过滤掉**，而是会从本库 secondary 中挑一个代表项显示。

### 平台虚拟库继续复用合并结果

平台库仍按 `studio` 分组，但**展示层不再是唯一的合并入口**。普通用户媒体库会先得到正确的一条展示结果，再由平台库复用同一套聚合能力。

### 全量重置 + 重算

每次执行合并时**先重置所有旧合并**，然后按新规则重新计算，保证幂等性。

## 元数据与 MediaSources

### 元数据同步

合并后 primary 从组内成员**继承最佳元数据**（图片、概览、评分等）。SQL 使用 `NULLIF` 同时处理 NULL 和空字符串，避免被空值覆盖有效值。

### 图片回退

`serveImage` 对 Movie/Series 增加了 merged 回退链：当前条目无图 → 父级图 → merged primary 图 → fallback。

### PlaybackInfo 聚合

`getPlaybackInfo` 会聚合 primary + 所有 merged secondary 的 MediaSources，客户端能在播放选择对话框中看到所有版本。

### 电影版本回填

电影目录扫描现在会像剧集一样写入 `media_versions`。对**已存在的老电影条目**再次扫库时，也会自动补回缺失的版本记录，不再只能看到单个默认源。

### 剧集版本并入补齐

同库同剧同季同集但来自不同目录时，扫描阶段会**复用已有 Episode**，并把新目录里的视频继续并入同一个 Episode 的 `media_versions`，避免只保留首个目录版本。

### secondary 透明重定向

详情和播放请求会自动重定向到 primary，对客户端完全透明。

## 触发合并

```http
POST /Library/MergeVersions
```

返回值包含合并诊断：

```json
{
  "merged": 123,
  "total_primaries": 1000,
  "total_secondaries": 234
}
```
