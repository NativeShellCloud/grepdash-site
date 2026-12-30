---
title: "开始任务：GrepDash 里分步完成的数据工具"
description: "GrepDash 的任务模板：导入 JSON 日志、按时间聚合、浏览表、找异常、搜日志、设置数据保留期。编辑步骤，先预览，再写入。"
---

# 开始任务

**Start a task**（开始任务）把常见的 GreptimeDB 操作拆成几个步骤。每个任务打开时都带一个能直接跑的示例。你调整步骤、预览结果，再决定要不要写入。

| 任务 | 做什么 | 唯一会改动数据库的操作 |
| --- | --- | --- |
| [Import JSON logs](#import-json-logs)（导入 JSON 日志） | 通过生成的 pipeline 把 JSON 记录映射到一张表 | **Write these records** |
| [Aggregate over time](#aggregate-over-time)（按时间聚合） | 按时间窗口对指标分桶，并可以用 Flow 让结果持续更新 | **Create continuous aggregation** |
| [Browse a table](#browse-a-table)（浏览表） | 选列、过滤行，然后把查询交给 SQL | 无 |
| [Find anomalies](#find-anomalies)（找异常） | 把每个值和所在序列的历史比较打分，列出离群值 | 无 |
| [Search logs](#search-logs)（搜日志） | 在限定的时间范围内按关键词和标签查找日志 | 无 |
| [Set data retention](#set-data-retention)（设置数据保留期） | 读取并修改表或数据库的 TTL | **Apply retention**，需要确认 |

**Preview**、**Show rows** 等只读操作永远不会写入。后三个任务参照了 GreptimeDB 博客上的文章，每张卡片都链接到对应的文章。

## 任务怎么用 {#how-it-works}

点任务卡片打开任务。卡片上列出任务的步骤；有未完成的草稿时，会显示 **draft**。

任务视图分三部分：

- 左边是 **Steps**（步骤）：从上到下连起来的步骤序列。每一步显示标题和设置摘要。有问题的步骤会显示红色标记和问题数。步骤上方显示草稿所用的连接、数据库和修订号。
- 右上是 **Settings**（设置）：当前选中步骤的设置，下面是它的示例输入和输出。导入任务显示的是前几条记录；其他任务显示的是进入和离开这一步的列。
- 右下是 **Run**（运行）：查询或预览、结果，以及任务的操作按钮。

每个任务的草稿保存在本机（每个任务一份），再次打开时会回到上次编辑的位置，并跟随顶栏中选中的连接和数据库。如需恢复默认示例，点击步骤上方的刷新按钮：**Start again from the example**。

### 编辑步骤 {#editing-steps}

- **插入**：两个步骤之间的 **Insert** 会列出当前任务可用、且尚未加入序列的模块。新步骤的配置会根据上游传入的字段自动填充。
- **调整顺序**：拖动步骤把手，或选中步骤使用上移/下移按钮，或按 `Alt+↑`、`Alt+↓`。
- **删除**：选中可选步骤并点击垃圾桶按钮。

部分步骤位置固定：第一步（记录、表或范围）始终在最前，最后一步（目标表、结果表、行数限制或保留期）始终在最后。必需步骤没有删除按钮。

如果移动、插入或删除导致某一步排在所需字段来源之前，GrepDash 会拒绝该操作，指明缺失字段并保持原顺序，例如：

> Can't move Parse timestamp there: Parse timestamp needs the field time, which no step before it provides. The steps are as they were.

表的列尚未加载完成时，编辑会被暂缓：**Wait until the table's columns are available. The steps are as they were.**

## 导入 JSON 日志 {#import-json-logs}

步骤：**File or pasted records** → **Map fields** → **Parse timestamp** → **Target table**。其中 **Map fields** 和 **Parse timestamp** 可选。

| 步骤 | 设置 |
| --- | --- |
| **File or pasted records**（文件或粘贴的记录） | NDJSON（每行一个对象）或 JSON 数组。可以粘贴，点 **Open file…** 打开文件，或点 **Example** 使用示例日志 |
| **Map fields**（字段映射） | 每个字段：保留还是丢弃、列名、类型（`string`、`int64`、`float64`、`boolean`、`json`），以及作为 tag 还是 field。名为 `service`、`host`、`level`、`env`、`region` 之类的字段默认作为 tag |
| **Parse timestamp**（解析时间戳） | 作为时间索引的字段及其格式：RFC 3339，或以秒、毫秒、微秒、纳秒为单位的 Unix 时间 |
| **Target table**（目标表） | 写入哪张表（默认 `imported_logs`），以及 **Save the pipeline as**（pipeline 保存名），默认为 `import_<table>`。以 `greptime_` 开头的名字是保留名 |

编辑过程中，GrepDash 会实时映射记录并在右侧显示结果行。类型不匹配的值会逐条列出，附带记录序号、字段名和原因，例如 `latency_ms: "fast" is not a number`。在旁边输入修正值并点击 **Apply**，改动会直接写回原始记录。

没有 **Parse timestamp** 这一步时，GreptimeDB 会自动添加 `greptime_timestamp` 列。

**Preview** 将生成的 pipeline 和记录发送至 GreptimeDB 的 pipeline dry run，展示将要写入的行，不会写入任何数据。

对当前步骤完成预览且无错误后，**Write these records** 才可用。它会先保存生成的 pipeline（仅在有变更时），再通过该 pipeline 一次性写入记录。每个修订仅写入一次；如需再次写入，需先修改某个步骤。

写入之后，**Open target table** 会在 **Data → Tables** 里打开这张表，**Write more with this pipeline** 会打开 **Data → Write** 并选好这个 pipeline。

## 按时间聚合 {#aggregate-over-time}

步骤：**Source table** → **Time column** → **Window** → **Group by** → **Aggregate** → **Result table**。其中 **Group by** 可选。

| 步骤 | 设置 |
| --- | --- |
| **Source table**（源表） | 要聚合的表 |
| **Time column**（时间列） | 决定每一行落在哪个窗口的列 |
| **Window**（窗口） | 桶的长度（10 秒到 1 天），以及 **Preview the last**（预览最近多久，15 分钟到 7 天） |
| **Group by**（分组） | 把结果拆成多条序列的列。在你修改之前，默认用表的 tag 列 |
| **Aggregate**（聚合） | 对某一列做 `avg`、`min`、`max`、`sum` 或 `count`。除 `count` 外都需要数值列 |
| **Result table**（结果表） | Flow 写入的表和 Flow 的名字。两者都会根据源表自动填写，例如 `host_stats_avg_5m` 和 `host_stats_avg_5m_flow` |

**Preview** 执行一个有边界的查询：只看 **Preview the last** 设定的时段，最多 200 行。不会创建任何东西。**Show Flow SQL** 显示下一个按钮将要执行的语句。

**Create continuous aggregation** 是唯一会创建 Flow 的操作。它执行 `CREATE FLOW IF NOT EXISTS … SINK TO …`，之后 Flow 会随着新数据到达持续更新结果表。**Open flow** 和 **Open result table** 会跳到 **Data**。

## 浏览表 {#browse-a-table}

步骤：**Table** → **Columns** → **Filter** → **Row limit**。其中 **Columns** 和 **Filter** 可选。

| 步骤 | 设置 |
| --- | --- |
| **Table**（表） | 要读取的表 |
| **Columns**（列） | 要显示的列；一个都不选时显示全部 |
| **Filter**（过滤） | 用 AND 连接的条件。点 **Add condition**，再选列、运算符（`=`、`!=`、`>`、`>=`、`<`、`<=`、`contains`、`is null`、`is not null`）和值 |
| **Row limit**（行数限制） | 1 到 100,000 行，默认 100 |

查询显示在结果上方；表有时间索引时，最新的行在前。**Show rows** 执行查询。**Continue in SQL** 在 **Data → SQL** 里打开并执行它。

## 找异常 {#find-anomalies}

参照文章：[Anomaly detection in SQL: GreptimeDB's three scoring functions](https://greptime.com/blogs/2026-06-03-greptimedb-anomaly-detection-functions.html)。

步骤：**Source table** → **Time column** → **Group by** → **Anomaly score** → **Time range** → **Row limit**。其中 **Group by** 可选。

**Anomaly score**（异常分数）的设置：

| 设置 | 选项 |
| --- | --- |
| **Column** | 一个数值列 |
| 方法 | **MAD score**（`anomaly_score_mad`，默认）、**Z-score**（`anomaly_score_zscore`）或 **IQR fences**（`anomaly_score_iqr`） |
| **Keep scores above** | 1.5、2、2.5、3（默认）、4、5 或 10 |
| **k**（仅 IQR） | 1.5 对应 Tukey 围栏，3 对应极端离群值 |
| **Compare with** | **Every earlier row in range**（范围内之前的所有行），或之前的 10、30、60、100、500 行 |

每条序列（每组一条）按时间顺序单独打分。序列开头的几行历史太少，没有分数。**Time range** 限制查询往前读多久。

**Show rows** 列出超过阈值的值，分数最高的在前。不会写入任何数据。应用里会注明：这些打分函数在 GreptimeDB 1.x 中还是实验功能。

## 搜日志 {#search-logs}

参照文章：[From Loki to GreptimeDB: a practical dual-write migration](https://greptime.com/blogs/2026-07-23-from-loki-to-greptimedb-dual-write-migration.html)。

步骤：**Table** → **Time column** → **Text search** → **Filter** → **Time range** → **Row limit**。其中 **Filter** 可选。

**Text search**（文本搜索）的设置：

- **Log text column**：要搜索的文本列。
- **Words**：每个词都必须匹配。用双引号把短语括起来，让其中的词连在一起匹配，例如 `timeout "connection reset"`。
- **Whole words**（整词）使用 `matches_term`，有全文索引时速度很快。这一步会显示添加全文索引的语句，例如 `ALTER TABLE "app_logs" MODIFY COLUMN "message" SET FULLTEXT INDEX;`。
- **Anywhere**（任意位置）使用 `LIKE`，也能匹配长词中间的部分，但会读取范围内的每一行。
- **Ignore case**（不区分大小写）或 **Match case**（区分大小写）。

`level`、`service` 这类 tag 用 **Filter** 过滤。**Show rows** 列出匹配的日志，最新的在前。不会写入任何数据。

## 设置数据保留期 {#set-data-retention}

参照文章：[3+ billion rows per experiment: moving from InfluxDB to GreptimeDB](https://greptime.com/blogs/2026-10-19-satellite-rd-influxdb-to-greptimedb.html)。

步骤：**Table or database** → **Keep data for**。

- **Table or database**：**One table**（单张表）或 **Whole database**（整个数据库）。表自身的保留期优先于所属数据库的保留期；表未单独设置时继承数据库策略；两者均未设置时数据永久保留。
- **Keep data for**：`1d`、`7d`、`30d`、`90d`、`365d`、`forever`，或者 **follow database**（跟随数据库，用于表）/ **unset**（取消设置，用于数据库）。**Or a duration** 可以填自定义时长，例如 `12h`、`2w` 或 `1h 30m`。GrepDash 不会设置 `instant`。

选好目标后，GrepDash 会用 `SHOW CREATE TABLE` 或 `SHOW CREATE DATABASE` 读取它当前的保留期并显示出来。**Check again** 重新读取。GrepDash 将要执行的语句显示在 **The change** 下面：`ALTER TABLE … SET 'ttl' = '…'`，或 `UNSET 'ttl'`。

GreptimeDB 1.3 不能用加了引号的名字修改数据库。所以像 `public`、`app_logs` 这样的数据库名，GrepDash 直接写原名；需要引号的名字（比如带大写字母或连字符），GrepDash 会提示这次修改可能失败。

在你点 **Apply retention** 之前，什么都不会改变。点了之后 GrepDash 会先确认，说明将要发生什么，例如 **Delete data older than 30d in app_logs?** 删除的行无法恢复。GreptimeDB 在后台清理过期的行，所以删除可能不会立刻体现出来。

只有应用本身能执行保留期修改。[MCP 服务](/zh/mcp#drafts)可以准备保留期草稿并显示语句，但会拒绝执行。
