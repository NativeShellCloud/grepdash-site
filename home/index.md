# GrepDash

> An unofficial desktop app for GreptimeDB: HCL dashboards, metrics, logs, traces, and data tasks that preview before writing. For Windows, macOS, and Linux. Not made by or affiliated with Greptime.

Source: https://nativeshellcloud.github.io/grepdash-site/

Download version {{VERSION}}: https://github.com/NativeShellCloud/GrepDash/releases/latest
(Windows x86-64 ZIP, macOS Apple silicon ZIP, Linux x86-64 tarball, and `SHA256SUMS`.)

Documentation: https://nativeshellcloud.github.io/grepdash-site/docs/

## Three signals in one place

GreptimeDB stores metrics, logs, and traces in one database. GrepDash reads them in one app and links across them.

- **Metrics**: Run PromQL over any time range. The explorer lists metric-engine names and tables with numeric fields, and the label browser inserts matchers. Each series reports last, min, max, and mean.
- **Logs**: Read any table as logs; time, level, message, and trace columns are detected by name. Search messages, filter with SQL `WHERE`, follow live, and jump from a log line to its trace.
- **Traces**: Search `opentelemetry_traces` by service, operation, duration, status, and attributes. Inspect the waterfall with its critical path, view the service map, and open the trace's logs.

## Dashboards you can read in a review

A GrepDash dashboard is a plain HCL file. Drag panels into place and the HCL updates, or edit the HCL directly; errors are reported by line before you save.

- Panel queries in PromQL, SQL, or a `builder` block that generates the SQL, time filter included.
- Variables list static values, databases, tables, columns, or distinct column values, with multi-select and All. SQL supports Grafana-style macros, including GreptimeDB Grafana datasource macros.
- Import a Grafana dashboard's JSON model; GrepDash generates the HCL and lists anything it could not convert.
- Drag, or type: in Graph view, drag a panel to move it, drag its bottom-right corner to resize it, or remove it; each change updates the HCL as a targeted edit that preserves your comments, and Undo steps back through changes. Code view shows the HCL.
- Organize dashboards in nested folders.

Reference: https://nativeshellcloud.github.io/grepdash-site/docs/dashboards

## Preview before changing data

1. Pick a task template. Its steps appear as a connected sequence.
2. Edit the steps: each shows its settings alongside sample input and output. Any move that would break a downstream step is refused, naming the missing field.
3. Preview: imports use GreptimeDB's pipeline dry run; other tasks run a bounded query. Previewing writes nothing.
4. Write, once: **Write these records**, **Create continuous aggregation**, or **Apply retention** after a confirmation listing what will be deleted.

Templates: Import JSON logs, Aggregate over time, Browse a table, Find anomalies, Search logs, Set data retention.

## Give your agent the same view

GrepDash's MCP server lets Claude Code, Claude Desktop, and editors query GreptimeDB, validate dashboards, and draft tasks. Install it from Settings → AI assistants (MCP), which writes the configuration for your active connection; each release also includes the binary, and it runs from source with Bun. It is read-only by default, masks sensitive-looking columns, bounds results, and logs each tool call.

```sh
# Settings → AI assistants (MCP) → Install MCP server, then:
claude mcp add grepdash -- /path/to/grepdash-mcp --url http://localhost:4000 --database public
```

Setup: https://nativeshellcloud.github.io/grepdash-site/docs/mcp

## No GreptimeDB yet?

If nothing answers on `localhost`, GrepDash downloads the latest official GreptimeDB release, verifies its SHA-256, unpacks it into the app's data folder, and starts it standalone. A `greptime` binary on `PATH`, or a server already listening on port 4000, is used instead.

## Questions

**Is GrepDash made by Greptime?** No. GrepDash is a community project—not made by, endorsed by, or affiliated with Greptime. It talks to GreptimeDB over the same HTTP API as the official dashboard.

**What does it cost?** Nothing. Desktop builds and source code are published on GitHub at no cost.

**Which systems does it run on?** Windows (x86-64), macOS (Apple silicon), and Linux (x86-64). The app can also run in a browser when built from source, but only desktop packages are published.

**Does it send my data anywhere?** GrepDash connects only to the GreptimeDB addresses you configure. When you ask it to install GreptimeDB, it downloads the release from GitHub. It has no accounts, no telemetry, and no analytics.

**macOS says the app can't be opened. What do I do?** The macOS build is ad hoc signed and not notarized. Control-click the app and choose Open, or allow it under System Settings, Privacy & Security, Open Anyway. You only need to do this once.

**Does it replace the official GreptimeDB dashboard?** It covers day-to-day work from the official dashboard: SQL and PromQL queries, logs, traces, data writes, pipelines, and flows. It adds dashboards as code, task templates, and an MCP server.
