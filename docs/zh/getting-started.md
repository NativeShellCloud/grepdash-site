---
title: "安装 GrepDash 并连接 GreptimeDB"
description: "下载 Windows、macOS 或 Linux 版 GrepDash，完成首次打开、连接 GreptimeDB 与写入演示数据，并用五分钟熟悉各个页面。"
---

# 安装与连接

GrepDash 是面向 GreptimeDB 的桌面应用，通过 GreptimeDB 的 HTTP API 读写数据，与官方 dashboard 使用同一套接口。本页带你从下载应用到打开有数据的看板。

## 1. 下载 {#download}

从[最新发布页](https://github.com/NativeShellCloud/GrepDash/releases/latest)下载对应系统的压缩包。本文档对应 v0.4.0。

| 系统 | 文件 |
| --- | --- |
| macOS（Apple 芯片） | `GrepDash-0.4.0-macos-arm64.zip` |
| Windows（x86-64） | `GrepDash-0.4.0-windows-x86_64.zip` |
| Linux（x86-64） | `GrepDash-0.4.0-linux-x86_64.tar.gz` |

发布页同时提供 `SHA256SUMS`，列出每个压缩包的 SHA-256 校验值。校验下载文件时，计算哈希并与 `SHA256SUMS` 中对应行比对：

```sh
shasum -a 256 GrepDash-0.4.0-macos-arm64.zip          # macOS
sha256sum GrepDash-0.4.0-linux-x86_64.tar.gz          # Linux
certutil -hashfile GrepDash-0.4.0-windows-x86_64.zip SHA256   # Windows
```

目前不提供 Intel Mac 版，也没有 ARM 架构的 Windows 或 Linux 版。

## 2. 首次打开 {#first-open}

### macOS

1. 解压，得到 `GrepDash.app`。
2. 将 `GrepDash.app` 拖入“应用程序”（**Applications**）。
3. 打开应用。首次打开时 macOS 会拦截，因为应用仅做 ad hoc 签名，未经 Apple 公证。
4. 手动放行一次：右键（或按住 Control 点击）`GrepDash.app`，选择 **打开**，再次点击 **打开**。若 macOS 仍拦截，打开 **系统设置 → 隐私与安全性**，找到关于 GrepDash 的提示并点击 **仍要打开**。

之后即可像其他应用一样正常打开。

### Windows

解压 ZIP 并运行 `GrepDash\GrepDash.exe`。应用直接从解压目录运行，无需安装程序。

### Linux

```sh
tar -xzf GrepDash-0.4.0-linux-x86_64.tar.gz
./GrepDash/GrepDash
```

应用直接从解压目录运行。

::: details 从源码构建，以及浏览器版
GrepDash 用 [NSH](https://nsh.dev) 构建。装好 NSH 0.10.0 或更新版本以及 Rust 之后，在仓库目录里执行 `nsh run .` 即可启动桌面版；`nsh run . --target web` 则在浏览器里运行，浏览器版还需要仓库 README 里列出的 WebAssembly 工具。正式发布的只有三个桌面版。
:::

## 3. 连接 GreptimeDB {#connect}

GrepDash 自带一个名为 **Local** 的连接：

| 设置 | 默认值 |
| --- | --- |
| HTTP endpoint（HTTP 地址） | `http://localhost:4000` |
| Default database（默认数据库） | `public` |
| 用户名和密码 | 空（不认证） |
| Timezone（时区） | 本机的 UTC 偏移，例如 `+08:00` |

顶栏中的圆点表示连接状态：检查中显示 **Connecting…**，失败显示 **Disconnected**，GreptimeDB 响应后变绿。悬停可查看版本与地址，或错误信息；圆点为红色时点击可打开 **Settings**（设置）。

要连接其他 GreptimeDB，打开 **Settings**，修改现有连接或点击 **Add** 新建连接，点击 **Test connection** 测试，再点击 **Save** 保存。各字段说明见[设置](/zh/settings#connections)。

### localhost 上没有响应 {#no-greptimedb}

如果连接指向 `localhost` 且没有任何服务响应，每个页面顶部都会显示一条横幅：

> Nothing answers at `http://localhost:4000`. GrepDash can install GreptimeDB on this computer and start it.

点击 **Set up GreptimeDB** 打开 **Settings → GreptimeDB on this computer**，即可由 GrepDash 下载官方 GreptimeDB 发布包、校验、启动并自动连接，详见[在本机运行 GreptimeDB](/zh/local-greptimedb)。点击 **×** 可关闭横幅。

你也可以自己启动 GreptimeDB，比如用 Docker：

```sh
docker run -p 127.0.0.1:4000-4003:4000-4003 \
  -v greptimedb_data:/greptimedb_data --name greptime --rm \
  greptime/greptimedb:latest standalone start \
  --http-addr 0.0.0.0:4000 --rpc-bind-addr 0.0.0.0:4001 \
  --mysql-addr 0.0.0.0:4002 --postgres-addr 0.0.0.0:4003
```

## 4. 写入演示数据 {#demo-data}

仓库里有一个写演示数据的脚本。它不在桌面版下载包里，所以需要先克隆仓库，并安装 [Bun](https://bun.sh)：

```sh
git clone https://github.com/NativeShellCloud/GrepDash
cd GrepDash
bun scripts/datagen.ts --backfill-minutes 60
```

脚本先往 `public` 数据库写入一小时的历史数据，之后每 5 秒写一次，直到你停止它：

| 数据 | 表 | 写入方式 |
| --- | --- | --- |
| 主机指标：按 `host`、`region` 区分的 `cpu`、`mem_mb`、`disk_pct` | `host_stats` | InfluxDB 行协议 |
| 按 `host`、`route`、`status` 区分的请求计数 | `http_requests_total` | InfluxDB 行协议 |
| 按 `host` 区分的延迟 `p50`、`p95`、`p99` | `http_latency_ms` | InfluxDB 行协议 |
| 应用日志，含 `level`、`service`、`host`、`message`、`trace_id` | `app_logs` | SQL |
| 横跨五个服务的请求链路 | `opentelemetry_traces` | OTLP protobuf |

参数：

| 参数 | 默认值 | 作用 |
| --- | --- | --- |
| 一个 URL，例如 `http://localhost:4000` | `http://localhost:4000` | 写入哪个 GreptimeDB |
| `--backfill-minutes <n>` | `60` | 先补写多少分钟的历史数据 |
| `--once` | 关 | 写完历史数据就退出 |

脚本不发送用户名和密码。

## 5. 五分钟导览 {#tour}

侧边栏分两组：**Observe**（观测）和 **Data tools**（数据工具），**Settings** 在最下面。

1. **Dashboards**（看板）预置了一个示例 **Service overview**，打开它。写入演示数据后，页面会显示请求量、错误率、延迟、各主机 CPU 和最近错误。点击 **Edit** 可在 **Graph** 视图中拖动、缩放或删除面板，切换到 **Code** 可查看对应的 HCL。详见 [HCL 看板](/zh/dashboards)。
2. **Metrics**（指标）列出指标名和带数值列的表。点击 `host_stats{__field__="cpu"}`，再点击 `host` 标签块并选定取值即可缩小查询范围。详见[指标](/zh/metrics-logs-traces#metrics)。
3. **Logs**（日志）默认打开 `app_logs`。在 **Search messages…** 输入关键词，或在 **WHERE** 输入 SQL 条件（如 `"level" = 'error'`）后回车。点开一行日志，再点击 **View trace**。详见[日志](/zh/metrics-logs-traces#logs)。
4. **Traces**（链路）列出最近链路，并优先打开含错误的链路。点击 **Service map** 查看五个服务之间的调用关系。详见[链路](/zh/metrics-logs-traces#traces)。
5. **Start a task**（开始任务）提供六个模板。打开 **Aggregate over time**，源表选 `host_stats`，点击 **Preview**。在点击 **Create continuous aggregation** 之前不会创建任何对象。详见[开始任务](/zh/tasks)。
6. **Data**（数据）包含五个标签页：**Tables**、**SQL**、**Write**、**Pipelines** 和 **Flows**。在 **Tables** 中选 `app_logs` 并点击 **Query table**。详见[数据](/zh/data)。

## 接下来

- [在本机运行 GreptimeDB](/zh/local-greptimedb)：在应用内安装并启动 GreptimeDB
- [HCL 看板](/zh/dashboards)：完整的看板格式参考
- [从 Grafana 导入](/zh/grafana-import)：将 Grafana 看板转为 HCL
- [MCP 服务](/zh/mcp)：让 AI 助手通过 GrepDash 查询 GreptimeDB
- [故障排查](/zh/troubleshooting)：遇到问题时查阅
