---
title: "GrepDash 里的指标、日志与链路"
description: "用 GrepDash 的 Metrics 页跑 PromQL，用 Logs 页把任意表当日志看并实时追踪，用 Traces 页看瀑布图和服务拓扑。"
---

# 指标、日志与链路

侧边栏的 **Observe**（观测）分组包含四个页面：**Dashboards**（见 [HCL 看板](/zh/dashboards)）、**Metrics**、**Logs** 和 **Traces**。每个页面查询顶栏中选中的连接和数据库。在某个页面设置的查询、时间范围和过滤条件，切换页面后再返回时仍会保留。

## 指标 {#metrics}

**Metrics**（指标）页执行 PromQL 区间查询，并把结果画成图。

### 指标列表

左侧面板列出当前数据库里的所有指标：

- GreptimeDB 的 Prometheus API 报告的指标名，比如通过 Prometheus remote write 写入的表；
- 所有带数值字段的表。只有一个数值字段的表按表名列出；有多个数值字段的表，每个字段列一次，写作 `table{__field__="field"}`，这是 GreptimeDB 的 PromQL 读取多字段表中某个字段的写法。

在 **Search metrics** 中输入文字可以过滤列表。点击名称即可执行查询。

### 执行查询

在 **PromQL** 输入框里写 PromQL，然后回车、点 **Run**，或者按 `Ctrl+Enter`（macOS 上是 `Cmd+Enter`）。用时间范围菜单（**Last 5 minutes** 到 **Last 30 days**）设置范围，用旁边的菜单设置自动刷新。

步长输入框显示 GrepDash 选的步长，大约是整个范围分成 300 个点。输入秒数可以改用自己的步长。

图表上方显示序列数和步长。放大图表后，点 **Reset zoom** 可以回到完整范围。图表下方的表格列出前 50 条序列，以及它们的 **Last**（最新值）、**Min**（最小值）、**Max**（最大值）和 **Mean**（平均值）。

### 标签浏览

查询是一个单纯的选择器时，比如 `host_stats{__field__="cpu"}`，它的标签名会以标签块的形式显示在查询下方。点一个标签块，可以看到该标签在当前时间范围内的取值；选一个值，GrepDash 会把 `label="value"` 加到选择器里（同一标签上已有的匹配器会被替换），然后重新执行查询。

只有单纯的选择器才能这样添加匹配器。像 `rate(…)` 这样的表达式，需要手动修改查询。

## 日志 {#logs}

**Logs**（日志）页可以把任何带时间戳列和文本列的表当作日志来读。

### 选择表

表菜单列出当前数据库的表，不含指标引擎的表和链路表。GrepDash 默认打开第一张名字里带 `log` 的表。

GrepDash 按列名识别各列的用途：

| 用途 | 列 |
| --- | --- |
| 时间 | 表的时间索引列 |
| 消息 | `message`、`msg`、`body`、`log`、`line`、`content` 或 `text`；都没有时，取第一个不是 tag 的文本列 |
| 级别 | `level`、`severity`、`severity_text`、`log_level`、`loglevel` 或 `lvl` |
| 服务 | `service`、`service_name`、`app`、`application` 或 `source` |
| 链路 | `trace_id`、`traceid` 或 `trace` |
| Span | `span_id` 或 `spanid` |

鼠标悬停在行数旁边的信息图标上，可以看到选中了哪些列。`warning`、`err`、`critical` 这类级别名会归到常见的级别，OpenTelemetry 的 severity 数值也一样。

### 搜索

- **Search messages…**：查找消息里包含这段文字的行，不区分大小写。
- **WHERE**：任意 SQL 条件，比如 `"level" = 'error' AND "service" = 'payments'`。
- **Limit**：最多读取多少行，默认 2000。
- 时间范围菜单：往前读多久。

在任一输入框里回车，或点 **Search**。

日志视图在日志上方按级别显示日志量，并且可以显示或隐藏某个级别。

**Live tail**（实时追踪）每 3 秒读取一次新日志，追加到视图里。点 **Live** 停止。

WHERE 那一行末尾的 SQL 按钮，会在 **Data → SQL** 里打开本页执行的查询。

### 日志详情

点击一行日志可查看详情：级别、时间、消息及其他所有列。复制按钮将这行日志复制为 JSON。

如果该行日志包含 trace ID 且数据库中有 `opentelemetry_traces` 表，点击 **View trace** 会在 **Traces** 页打开该链路。在日志视图中直接点击 trace ID 效果相同。

## 链路 {#traces}

**Traces**（链路）页读取 GreptimeDB 的 OTLP 接口写入的 `opentelemetry_traces` 表。如果当前数据库没有这张表，页面会显示 **No traces in this database**，并说明链路该发往哪里：`<你的 GreptimeDB 地址>/v1/otlp/v1/traces`，使用 protobuf 格式，并带上请求头 `x-greptime-pipeline-name: greptime_trace_v1`。

### 搜索

| 过滤条件 | 找出含有这样一个 span 的链路 |
| --- | --- |
| **All services** | 属于该服务 |
| **All operations**（先选服务） | 操作名为该值 |
| **min ms** | 持续时间至少为这么多毫秒 |
| **All** / **Errors** | 任意状态，或错误状态 |
| **WHERE** | 满足针对 span 列的 SQL 条件，比如 `"span_attributes.http.route" = '/api/cart'` |
| 时间范围 | 开始时间在范围内 |

点 **Search**。列表最多显示 100 条链路，包括根 span、耗时、span 数、错误数和开始时间。有错误的链路显示为红色。搜索完成后，GrepDash 会打开第一条有错误的链路；没有的话打开第一条。

要按 ID 打开链路，将 ID 粘贴到 **Go to trace ID…** 后回车。

过滤条件行末尾的 SQL 按钮会在 **Data → SQL** 中打开搜索查询。

### 链路视图

链路视图显示根 span、耗时、span 数、服务数和错误数，以及各 span 的瀑布图并标出关键路径。如果有失败的 span，GrepDash 会默认选中最深的一个。

点击某个 span，瀑布图下方会显示其服务、类型（kind）、各项 ID、开始时间、属性和事件。

链路标题旁的按钮用于复制 trace ID，以及打开该链路的日志：跳转到 **Logs** 页，选中 `app_logs` 表并带上条件 `"trace_id" = '<id>'`。

### 服务拓扑

**Service map**（服务拓扑）根据时间范围内最近的至多 20,000 个 span，画出服务之间的调用关系。点一个服务，会把它设为服务过滤条件。**Back to trace** 返回瀑布图。
