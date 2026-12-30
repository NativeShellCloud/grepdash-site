# GrepDash

> GrepDash 是一款非官方的 GreptimeDB 桌面客户端：用 HCL 编写看板，查看指标、日志与链路，修改数据前先预览。支持 Windows、macOS 和 Linux。社区项目，与 Greptime 无任何关联。

Source: https://nativeshellcloud.github.io/grepdash-site/zh/

下载 {{VERSION}} 版：https://github.com/NativeShellCloud/GrepDash/releases/latest
（Windows x86-64 ZIP、Apple 芯片 macOS ZIP、Linux x86-64 压缩包，以及 `SHA256SUMS`。）

文档：https://nativeshellcloud.github.io/grepdash-site/docs/zh/

## 三类信号，一处查看

GreptimeDB 将指标、日志和链路存在同一个数据库里。GrepDash 在同一个窗口中读取它们，并支持跨信号跳转。

- **指标**：按时间范围运行 PromQL。指标浏览器会列出 metric engine 中的指标名以及所有包含数值字段的表，点击标签浏览器即可添加匹配条件。每条序列均显示最新值、最小值、最大值和平均值。
- **日志**：任意数据表都可以按日志查看，时间、级别、消息和 trace 列按列名自动识别。支持搜索消息、添加 SQL `WHERE` 条件、实时追踪（Live tail），并可从单行日志直接跳到对应链路。
- **链路**：在 `opentelemetry_traces` 中按服务、操作、耗时、状态和属性检索链路。查看带关键路径的瀑布图与服务拓扑，并直接打开该链路关联的日志。

## 可进代码评审的 HCL 看板

GrepDash 看板就是一个简短的 HCL 文件。拖动面板调整布局时 HCL 会同步更新，也可以直接编辑 HCL。保存前按行列出所有问题。

- 面板查询支持 PromQL 和 SQL；也可以编写 `builder` 块，由 GrepDash 自动生成包含时间过滤的 SQL。
- 变量可来自固定值、数据库、表、列或某一列的去重值，支持多选与 All。SQL 支持 Grafana 风格宏，同时兼容 GreptimeDB Grafana 数据源的宏。
- 粘贴 Grafana 看板的 JSON 模型，GrepDash 会生成对应的 HCL，并列出未能迁移的部分。
- 可视化拖拽，或直接写代码：在 Graph 视图中拖动面板即可移动位置、拖动右下角调整大小或删除面板；每次改动都以最小范围编辑写回 HCL，保留原有注释，Undo 可逐步撤销。Code 视图直接编辑 HCL。
- 支持用多层文件夹整理看板。

参考文档：https://nativeshellcloud.github.io/grepdash-site/docs/zh/dashboards

## 修改数据前，先预览

1. 选择任务：选定模板，任务步骤会排成一条连贯的流程。
2. 编辑步骤：每个步骤展示自身配置以及示例输入和输出。若移动会破坏后续步骤的字段依赖，系统会拒绝并指明缺失字段。
3. 预览结果：导入任务调用 GreptimeDB 的 pipeline dry run，其余任务执行带行数上限的查询。预览不会写入任何数据。
4. 确认写入：**Write these records**、**Create continuous aggregation**，或在确认删除范围后执行 **Apply retention**。

模板：Import JSON logs、Aggregate over time、Browse a table、Find anomalies、Search logs、Set data retention。

## 让 AI Agent 看到同样的视图

通过 GrepDash 的 MCP 服务，Claude Code、Claude Desktop 和各类编辑器可以查询 GreptimeDB、校验看板、起草任务。在 Settings → AI assistants (MCP) 中安装，卡片会针对当前连接生成配置；每个发布版也附带可执行文件，也可以用 Bun 从源码运行。默认只读，自动对敏感列脱敏，限制结果大小，并记录每次工具调用。

```sh
# Settings → AI assistants (MCP) → Install MCP server，然后：
claude mcp add grepdash -- /path/to/grepdash-mcp --url http://localhost:4000 --database public
```

配置说明：https://nativeshellcloud.github.io/grepdash-site/docs/zh/mcp

## 还没有 GreptimeDB？

若 `localhost` 上没有服务响应，GrepDash 会下载适配当前系统的最新官方版本，校验 SHA-256，解压至应用数据目录并以 standalone 模式启动。若 `PATH` 中已有 `greptime`，或 4000 端口上已在运行 GreptimeDB，则会直接复用。

## 常见问题

**GrepDash 是 Greptime 官方做的吗？** 不是。GrepDash 是社区项目，并非 Greptime 出品，也未获其认可或授权。它和官方 dashboard 一样，通过 HTTP API 访问 GreptimeDB。

**需要付费吗？** 不需要。桌面端安装包和源代码均发布在 GitHub 上，可直接下载使用。

**支持哪些系统？** 支持 Windows（x86-64）、Apple 芯片的 macOS 和 Linux（x86-64）。从源码构建也可以在浏览器中运行，但公开发布的仅有桌面安装包。

**它会把我的数据发到别处吗？** GrepDash 只连接你填写的 GreptimeDB 地址。当你让它安装 GreptimeDB 时，它会从 GitHub 下载官方安装包。应用没有账号体系，也没有遥测和统计分析。

**macOS 提示无法打开应用，怎么办？** macOS 版仅做 ad hoc 签名，未经 Apple 公证。按住 Control 点击应用并选择“打开”，或前往“系统设置 → 隐私与安全性”点击“仍要打开”。只需操作一次。

**能替代官方的 GreptimeDB dashboard 吗？** 它覆盖了日常使用所需的核心功能：SQL 和 PromQL 查询、日志、链路、数据写入、pipeline 和 flow，并额外提供代码化看板、任务模板和 MCP 服务。
