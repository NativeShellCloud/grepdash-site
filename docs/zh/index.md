---
layout: home
title: "GrepDash 文档：使用指南与参考"
titleTemplate: false
description: "GrepDash 使用指南与参考：非官方的 GreptimeDB 桌面工作台，涵盖安装、HCL 看板、指标、日志、链路、数据任务与 MCP 服务。"
hero:
  name: GrepDash 文档
  text: 使用指南与参考
  tagline: 安装 GrepDash，连接 GreptimeDB，管理看板、指标、日志、链路与数据表。
  image:
    src: /assets/logo.png
    alt: GrepDash
  actions:
    - theme: brand
      text: 快速上手
      link: /zh/getting-started
    - theme: alt
      text: 了解 GrepDash
      link: https://nativeshellcloud.github.io/grepdash-site/zh/
features:
  - title: 安装与连接
    details: 下载 Windows、macOS 或 Linux 桌面版，连接 GreptimeDB 并写入演示数据。
    link: /zh/getting-started
    linkText: 快速上手
  - title: 在本机运行 GreptimeDB
    details: 由桌面版自动下载、校验并启动官方发布的 GreptimeDB。
    link: /zh/local-greptimedb
    linkText: 本机 GreptimeDB
  - title: HCL 看板
    details: 用 PromQL、SQL 或查询构建器编写面板，支持变量、Grafana 风格宏与实时预览。
    link: /zh/dashboards
    linkText: 看板参考
  - title: 指标、日志与链路
    details: 运行 PromQL，将任意表作为日志查看，从链路瀑布图直接跳转至关联日志。
    link: /zh/metrics-logs-traces
    linkText: 观测页面
  - title: 开始任务
    details: 分步完成导入 JSON 日志、按时间聚合、找异常、搜日志与设置数据保留期。
    link: /zh/tasks
    linkText: 任务模板
  - title: MCP 服务
    details: 让 Claude Code 等 MCP 客户端以只读方式访问 GreptimeDB、看板与任务草稿。
    link: /zh/mcp
    linkText: MCP 参考
---

本文档对应 [GrepDash v0.4.0](https://github.com/NativeShellCloud/GrepDash/releases/latest)。GrepDash 是社区项目，与 Greptime 无关联。

首次使用请先阅读[安装与连接](/zh/getting-started)。参考文档见 [HCL 看板格式](/zh/dashboards)、[设置与快捷键](/zh/settings)和[故障排查](/zh/troubleshooting)。
