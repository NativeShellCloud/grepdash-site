---
title: "GrepDash HCL 看板格式参考"
description: "用 HCL 编写 GrepDash 看板：dashboard、variable、row、panel 块，面板类型与属性，宏，变量与多选格式，文件夹，以及支持拖拽布局的编辑器。"
---

# HCL 看板

GrepDash 看板就是一份 HCL 文本：一个 `dashboard` 块，内含变量和按行排列的面板，每个面板使用 PromQL、SQL 或查询构建器。HCL 本身就是看板定义：既可以直接编辑文本，也可以拖动面板调整布局，由 GrepDash 把改动写回 HCL。你可以复制它、纳入 Git 版本管理，或让 AI 助手起草并[校验](/zh/mcp#tools)。

```hcl
dashboard "service-overview" {
  title      = "Service overview"
  time_range = "1h"            # 5m 15m 30m 1h 3h 6h 12h 24h 2d 7d 30d
  refresh    = "30s"           # off 5s 10s 30s 1m

  variable "host" {
    query = "SELECT DISTINCT host FROM host_stats ORDER BY host"
    multi = true
    all   = true
  }

  row "Golden signals" {
    panel "p99" {
      title      = "p99 latency"
      type       = "stat"
      width      = 6             # 共 24 列
      height     = 4             # 每行 30 点
      unit       = "ms"
      thresholds = [{ value = 250, color = "#e34948" }]
      promql     = "max(http_latency_ms{__field__=\"p99\", host=~\"$host\"})"
    }

    panel "cpu" {
      type = "timeseries"
      sql  = <<-SQL
        SELECT date_bin('$__interval'::INTERVAL, greptime_timestamp) AS t, host, avg(cpu) AS cpu
        FROM host_stats
        WHERE $__timeFilter(greptime_timestamp) AND host = '$host'
        GROUP BY 1, 2 ORDER BY 1
      SQL
    }
  }
}
```

## 语法 {#syntax}

GrepDash 支持看板所需的 HCL 子集：

- 带标签的块：`panel "cpu" { … }`
- 属性：`title = "CPU"`
- 双引号字符串，支持 `\n`、`\t`、`\"`、`\\` 和 `\uXXXX` 转义
- 长文本用 heredoc：`<<SQL … SQL`，或用 `<<-SQL … SQL` 去掉公共缩进
- 数字、`true`、`false`、`null`、列表 `[…]` 和对象 `{ key = value }`
- 注释：`#`、`//` 和 `/* … */`

字符串按原样读取。字符串里的 `${host}` 是 GrepDash 的[变量](#variables)，不是 HCL 插值，查询执行时由 GrepDash 替换。不支持 HCL 的函数和运算符。

## dashboard 块 {#dashboard}

每个看板有且只有一个 `dashboard` 块，块的标签就是看板的 ID。

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `title` | 标签 | 显示在列表和面板上方 |
| `description` | 无 | 显示在列表中 |
| `tags` | 无 | 字符串列表，显示在列表中 |
| `time_range` | `"1h"` | `5m`、`15m`、`30m`、`1h`、`3h`、`6h`、`12h`、`24h`、`2d`、`7d`、`30d` 之一 |
| `refresh` | `"off"` | `off`、`5s`、`10s`、`30s`、`1m` 之一 |

块内可包含 `variable`、`row` 和 `panel`。不在任何 row 中的面板排在最前面，归入无标题行。

## 行 {#rows}

```hcl
row "Hosts" {
  collapsed = true
  panel "cpu" { … }
}
```

行的标签即行标题。`collapsed = true` 表示默认折叠。点击行标题可折叠或展开。

面板在 24 列网格中从左到右排列，排满后自动换行，顺序与书写顺序一致。

## 面板 {#panels}

面板的标签即其 ID，同一个看板内 ID 不可重复。

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `title` | ID（其中 `_` 和 `-` 替换为空格） | 显示在面板顶部 |
| `type` | `"timeseries"` | `timeseries`、`stat`、`table`、`logs`、`bar` 或 `text` |
| `width` | 12（stat 为 6） | 占 24 列中的几列，范围 1 到 24 |
| `height` | 8（stat 为 4） | 以 30 点为一行的高度，范围 2 到 40 |
| `description` | 无 | 显示为信息图标上的提示 |
| `unit` | 无 | 数值的显示单位，例如 `percent`、`ms`、`s`、`bytes`、`reqps`、`ops`、`short` |
| `decimals` | 无 | 小数位数，0 到 10 |
| `min`、`max` | 无 | 时序图的 y 轴范围 |
| `stacked` | `false` | 为 `true` 时填充每条序列下方的面积 |
| `thresholds` | 无 | 阈值列表，形如 `{ value = 90, color = "#e34948" }` |
| `content` | 无 | `text` 面板的文字 |
| `histogram` | `false` | 用于 `logs` 面板：在日志上方显示按级别统计的日志量 |
| `promql`、`sql` | 无 | 面板的单个查询，见[查询](#queries) |
| `legend` | 无 | `promql` 或 `sql` 的序列名，见[图例](#legends) |

### 面板类型 {#panel-types}

| 类型 | 显示内容 |
| --- | --- |
| `timeseries` | 随时间变化的折线。阈值画成水平线。有多条序列时显示图例 |
| `stat` | 一个数字：第一条序列的最新值，或者 SQL 结果第一行里的第一个数值。数据点多于一个时，背后会画一条迷你趋势线。数字的颜色取它达到的最高阈值的颜色 |
| `table` | SQL 结果的各行。PromQL 结果则每条序列一行，显示最新值 |
| `logs` | 把 SQL 结果当作日志显示。时间、级别、消息、服务和 trace 列按列名识别，规则和[日志页](/zh/metrics-logs-traces#logs)一样 |
| `bar` | 横向条形图。PromQL 取每条序列的最新值；SQL 用第一个文本列作标签、第一个数值列作长度（取前 50 行）。条形使用阈值颜色 |
| `text` | 显示 `content` 属性，不需要查询 |

一个面板最多画 30 条序列。

### 查询 {#queries}

除了 `text`，每个面板都需要查询。单个查询直接写成属性：

```hcl
promql = "sum(rate(http_requests_total[$__rate_interval]))"
# 或
sql = "SELECT count(*) FROM app_logs WHERE $__timeFilter(ts)"
```

面板需要多个查询时，重复编写 `query` 块。每个块里写 `promql` 或 `sql` 之一，`legend` 可选：

```hcl
panel "latency" {
  type = "timeseries"
  unit = "ms"
  query {
    promql = "avg(http_latency_ms{__field__=\"p50\", host=~\"$host\"})"
    legend = "p50"
  }
  query {
    promql = "avg(http_latency_ms{__field__=\"p99\", host=~\"$host\"})"
    legend = "p99"
  }
}
```

不想写 SQL，可以用 `builder` 块描述查询，见[查询构建器](/zh/query-builder)。

PromQL 按看板的时间范围做区间查询。有多个数值字段的表，在 PromQL 里写成 `table{__field__="column"}`。

SQL 画时序图时，GrepDash 会找出时间列，把每个数值列画成一条序列，并按文本列拆分。

### 图例 {#legends}

`legend` 用来给查询的序列命名。<code v-pre>{{label}}</code> 取 PromQL 标签的值，或者取用来拆分序列的 SQL 列的值：

```hcl
query {
  promql = "sum by (route) (rate(http_requests_total[$__rate_interval]))"
  legend = "{{route}}"
}
```

## 变量 {#variables}

`variable` 块会在面板上方加一个下拉菜单。块的标签就是查询里引用的变量名。

```hcl
variable "host" {
  label   = "Host"
  query   = "SELECT DISTINCT host FROM host_stats ORDER BY host"
  multi   = true
  all     = true
  default = ["web-1", "web-2"]
}
```

变量的候选值只能来自下面的某一种来源：

| 来源 | 候选值 |
| --- | --- |
| `values = ["a", "b"]` | 列出的这些值 |
| `query = "SELECT …"` | SQL 结果的第一列 |
| `promql = "label_values(up, host)"` | 某个标签的取值，写作 `label_values(metric, label)` 或 `label_values(label)` |
| `databases = true` | 当前连接的所有数据库，不含系统库 |
| `tables = true` | 当前数据库的所有表 |
| `columns = "host_stats"` | 某张表的列名；写成 `"db.table"` 可以指定其他数据库 |
| `table = "host_stats"` 加 `column = "host"` | 某一列的去重值，最多 1000 个 |

其他属性：

| 属性 | 含义 |
| --- | --- |
| `label` | 菜单的标签。不写则显示 `$name` |
| `all` | 增加一个 **All** 选项 |
| `multi` | 允许多选 |
| `default` | 初始选中的值；`multi = true` 时写成列表。不写则选第一个候选值，`all = true` 时选 **All** |

变量名只能用字母、数字和 `_`。

### 引用变量 {#variable-references}

在查询里写 `$host`、`${host}` 或 `[[host]]`。

- **SQL 里**，值按原样插入，单引号会被双写转义，所以要放在字面量里：`host = '$host'`。
- **PromQL 里**，值插在标签匹配器里：`host=~"$host"`。

选中 **All** 时：

- SQL 里，和变量比较的条件（`host = '$host'`）变成 `TRUE`，相当于从过滤条件中去掉；单独的 `$host` 变成空；
- PromQL 里，变量变成 `.*`，`=` 匹配器变成 `=~`。

`multi = true` 且选了多个值时：

- SQL 里，`host = '$host'` 变成 `host IN ('web-1', 'web-2')`，`!=` 变成 `NOT IN`；
- PromQL 里，`host="$host"` 变成 `host=~"(web-1|web-2)"`，每个值都会按正则转义。

想自己控制格式，在冒号后面写格式名：`${host:csv}`。

| 格式 | `web-1` 和 `web-2` 变成 |
| --- | --- |
| `csv` | `web-1,web-2` |
| `pipe` | `web-1\|web-2` |
| `regex` | `(web-1\|web-2)`，值已转义 |
| `sqlstring`、`singlequote` | `'web-1','web-2'` |
| `doublequote` | `"web-1","web-2"` |
| `json` | `["web-1","web-2"]` |
| `text` | `web-1 + web-2` |
| `raw` | `web-1,web-2` |

## 宏 {#macros}

宏把看板的时间范围和步长代入查询。步长等于时间范围分成约 240 个点，最少 1 秒。

### SQL {#sql-macros}

| 宏 | 展开为 |
| --- | --- |
| `$__timeFilter(col)` | `col >= <起点> AND col <= <终点>` |
| `$__timeFrom()`、`$__timeTo()` | 起点和终点，写作 `to_timestamp_millis(…)` |
| `$__timeGroup(col, $__interval)` | `date_bin('<步长> seconds'::INTERVAL, col)` |
| `$__interval` | 步长，写作 `<n> seconds` |
| `$__interval_ms` | 步长的毫秒数 |
| `$__unixEpochFrom()`、`$__unixEpochTo()` | 起点和终点的 Unix 秒数 |

GrepDash 也认识 [GreptimeDB Grafana 数据源](https://github.com/GreptimeTeam/greptimedb-grafana-datasource)的宏，所以那边的查询拿过来不用改：

| 宏 | 展开为 |
| --- | --- |
| `$__timeFilter_ms(col)` | 同 `$__timeFilter(col)` |
| `$__dateFilter(col)` | `col` 介于起止日期（UTC）之间 |
| `$__dateTimeFilter(date, time)`，或 `$__dt(date, time)` | 对 `date` 加日期过滤，对 `time` 加时间过滤 |
| `$__fromTime`、`$__toTime` | 起点和终点，写作 `to_timestamp_millis(…)` |
| `$__timeInterval(col)` | `date_bin('<步长> seconds'::INTERVAL, col)` |
| `$__interval_s` | 步长的秒数 |
| `$__conditionalAll(condition, $var)` | 变量为 **All** 或没有值时展开为 `1=1`，否则为该条件 |

### PromQL {#promql-macros}

| 宏 | 展开为 |
| --- | --- |
| `$__interval` | 步长，例如 `15s` 或 `1m` |
| `$__interval_ms` | 步长的毫秒数 |
| `$__rate_interval` | 四倍步长，最少 `1m` |
| `$__range` | 整个时间范围，例如 `1h` |
| `$__range_s` | 时间范围的秒数 |

## 使用看板 {#working}

### 列表与文件夹 {#folders}

**Dashboards** 页列出所有看板，显示描述、面板数、标签和最后修改时间。第一次打开 GrepDash 时，列表里有一个示例 **Service overview**。

- **New**：打开编辑器，预置一个最小看板示例。
- **Import Grafana**：将 Grafana 看板 JSON 转为 HCL，见[从 Grafana 导入](/zh/grafana-import)。
- **New folder**：在当前文件夹内新建子文件夹，支持多层嵌套。新建和导入的看板保存在当前所在文件夹。
- 点击看板行尾的文件夹按钮可将其移动到其他文件夹。

看板保存在本机，不会写入 GreptimeDB。每个看板查询顶栏中当前选中的连接和数据库。

### 查看 {#viewing}

面板上方依次是变量菜单、时间范围、自动刷新（**Auto refresh off**，或每 5s、10s、30s、1m 刷新一次）和 **Refresh now**。时间范围和刷新间隔的初始值来自看板的 `time_range` 和 `refresh`。

**Edit** 打开编辑器。**⋯** 菜单里有 **Copy HCL**、**Duplicate** 和 **Delete…**。删除会把看板从本机移除，想留着的话先复制 HCL。

### 编辑 {#editing}

编辑器一次显示一个视图，用工具栏里的 **Graph** 和 **Code** 切换：

- **Graph**（编辑器打开时的视图）用实时数据画出看板，你可以用鼠标摆放面板。
- **Code** 显示 HCL。

两个视图对应同一份看板：在任一视图中所做的改动，切换后都会立即同步。

#### 在 Graph 视图中摆放面板 {#graph-view}

- **移动**：按住面板标题栏拖动。拖到另一面板的左半部分时放在其前面，拖到右半部分时放在其后面；拖到某行标题上则追加到该行末尾。使用键盘时，聚焦标题栏并按 `Alt+←` 或 `Alt+→` 向前或向后移动一格，可跨行。
- **调整大小**：拖动面板右下角。宽度按 24 列对齐，高度按 30 点一行对齐，范围同 [`width` 和 `height`](#panels)。窄窗口下不显示该把手。
- **删除**：点击面板标题栏中的 **×**。
- **撤销**：**Undo** 逐步撤回上述布局改动。

每次改动都会立即以最小范围的文本编辑写回 HCL：移动会搬动该面板块（连同其上方紧邻的注释），调整大小会更新 `width` 和 `height`，删除会移除该块。文件其余部分保持原样，注释不会丢失。每次改动均有提示，例如 **Moved p99 latency** 或 **cpu: 12 of 24 columns wide, 8 high**。

HCL 有错误时，Graph 视图显示 **The dashboard shows once its HCL reads**，给出第一个错误，并提供 **Show the code**，在出错的行打开 Code 视图。

#### 问题与保存 {#problems}

两个视图下方都会按行列出问题：错误，比如缺少查询或数值越界；警告，比如未知属性。点一个问题，会打开 Code 视图并把光标放到对应行。没有问题时显示 **No problems**。

有错误时 **Save** 不会保存，并提示第一个错误。警告不影响保存。

#### 工具栏 {#toolbar}

- **Add panel**：在看板末尾追加一个模板面板，按类型命名（`timeseries_1`、`stat_1` 等）。模板有 **Timeseries panel**、**Stat panel**、**Table panel**、**Logs panel**、**Bar panel**、**Text panel** 和 **Builder panel (no SQL)**。
- **Graph** 和 **Code**。
- **Undo**，在 Graph 视图里。
- **Format**，在 Code 视图里：把 HCL 重新排成标准格式，注释会被删掉。
- **Copy HCL**。
- **Cancel** 和 **Save**。

Graph 和 Code 视图需要 GrepDash 0.2.0 或更新版本。
