---
title: 项目简介
description: FYMS 是什么、能做什么
published: true
date: 2026-04-07T00:00:00.000Z
tags: 简介
editor: markdown
dateCreated: 2026-04-07T00:00:00.000Z
---

# 项目简介

FYMS 是一款 Emby API 兼容的媒体服务器，专为高性能场景设计。后端使用 Go + Gin，前端使用 Vue 3，数据存储使用 PostgreSQL + Redis。

## 核心功能

- **Emby API 兼容**：Infuse、Emby 客户端、Emby Gateway 可直接连接，无需改造
- **STRM 虚拟文件支持**：支持 STRM 文件 302 直链播放，适合云盘媒体场景
- **TMDB 元数据刮削**：内置 TMDB 客户端，支持代理（HTTP/HTTPS/SOCKS5）
- **NFO 文件解析**：识别本地 NFO 文件作为元数据来源
- **多版本媒体源选择**：同一电影的多个物理版本自动合并为多 MediaSources
- **用户管理与权限策略**：完整的用户/策略/媒体库授权体系
- **播放进度同步**：跨客户端同步观看进度
- **Emby 用户迁移**：支持从原 Emby 的 `users.db` 导入用户
- **媒体库实时文件监听**：基于 fsnotify 的增量扫描
- **备份与恢复**：内置数据库备份恢复
- **Emby Gateway 兼容**：可作为 Emby Gateway 上游
- **网关请求与 IP 观测**：内置 Gateway 流量统计与最近播放面板

## 适用场景

- 自建家庭媒体服务器
- 多用户共享媒体平台
- 云盘 + STRM 直链播放架构
- Emby 现有部署的高性能替代

## 技术栈

| 组件 | 选型 |
|------|------|
| 后端语言 | Go 1.23+ |
| Web 框架 | Gin |
| 前端 | Vue 3 + Vite + TypeScript |
| 数据库 | PostgreSQL 16+ |
| 缓存 | Redis 7+ |
| 容器 | Docker |
