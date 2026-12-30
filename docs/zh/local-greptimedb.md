---
title: "在 GrepDash 里运行本机 GreptimeDB"
description: "在 GrepDash 设置中安装、校验、启动和停止官方 GreptimeDB 发布包，复用 PATH 中已有的 greptime，并随 GrepDash 自动启动。"
---

# 在本机运行 GreptimeDB

如果本机还没有 GreptimeDB，桌面版可以直接代管：下载官方发布包、校验 SHA-256、存放在 GrepDash 自己的数据目录中，并以 standalone 模式启动在 `localhost:4000`，不向系统全局安装任何文件。

打开 **Settings**，第一张卡片即 **GreptimeDB on this computer**。右上角状态标签会显示当前状态：**Not installed**（未安装）、**Installed · v…**（已安装）、**Installing**（安装中）、**Starting**（启动中）、**Running**（运行中）、**Running (started elsewhere)**（由外部启动）或 **Problem**（出错）。

`localhost` 无响应时显示的横幅中，点击 **Set up GreptimeDB** 也会跳转到此处。

## 安装最新版本 {#install}

打开卡片后，GrepDash 会向 GitHub 查询最新的 GreptimeDB 发布版本，匹配本机系统与 CPU 架构的压缩包，并显示版本号、下载大小和存放位置。

点击 **Install GreptimeDB v…**，GrepDash 会依次执行：

1. 使用系统自带的 `curl` 从 GitHub 下载压缩包（卡片显示 **Downloading … MB of … MB**）；
2. 用发布页提供的 SHA-256 校验下载文件（**Checking the download's SHA-256…**）：Windows 用 `certutil`，macOS 用 `shasum`，Linux 用 `sha256sum`；
3. 用 `tar` 解压到 GrepDash 数据目录下的 `greptimedb/<version>`（**Unpacking…**）并删除压缩包；
4. 按下文流程启动。

如果文件校验失败，GrepDash 会删除下载的文件并报错，详见[故障排查](/zh/troubleshooting#local-greptimedb)。

全新安装后，**Start when GrepDash opens**（随 GrepDash 启动）默认开启。

## 启动与停止 {#start}

装好之后，卡片上会出现 **Start GreptimeDB** 按钮和 **Start when GrepDash opens** 开关。

**Start GreptimeDB** 执行的是：

```sh
greptime standalone start --data-home <GrepDash 数据目录>/greptimedb/data
```

接着 GrepDash 最多等 60 秒，直到 `http://localhost:4000/health` 有响应（**Starting GreptimeDB and waiting for it to answer at localhost:4000…**）。GreptimeDB 输出的最后几行会显示在提示下面。

有响应后，卡片显示 **Running**，并说明数据存在哪里。同时 GrepDash 会把一个指向 `localhost:4000` 的连接设为当前连接：已有地址是 `localhost` 的连接就用它，没有就新建一个名为 **This computer** 的连接。之后如果你切到了别的连接，点 **Connect GrepDash to it** 可以切回来。

**Stop** 会结束由 GrepDash 启动的那个 GreptimeDB 进程。

如果 GreptimeDB 异常退出，状态标签会变为 **Problem**，卡片会显示退出码和最后几行日志。

## 随 GrepDash 启动 {#autostart}

打开 **Start when GrepDash opens** 后，GrepDash 每次启动时会先启动自己的 GreptimeDB，再检查连接。前提是当前连接指向 `localhost`。

## 本机已有的 GreptimeDB {#existing}

在提供下载之前，GrepDash 会先看看本机已经有什么：

- **PATH 中已有 `greptime`。** 卡片显示 **GreptimeDB v… is already installed on this computer (greptime on PATH)** 并提供 **Start it** 按钮。GrepDash 会运行该 `greptime`，并将数据存放在 GrepDash 数据目录中。此情况下 **Start when GrepDash opens** 默认关闭，需要时可手动开启。
- **4000 端口上已有 GreptimeDB 在运行。** 启动前 GrepDash 会先检查 `localhost:4000` 是否已有响应。若已有响应则直接复用：状态显示 **Running (started elsewhere)**，且不提供 **Stop** 按钮，因为该进程并非由 GrepDash 启动。

## 其他运行方式 {#other-ways}

展开卡片底部的 **Other ways to run GreptimeDB**，可以复制以下命令：

**With Docker**（用 Docker）

```sh
docker run -p 127.0.0.1:4000-4003:4000-4003 -v greptimedb_data:/greptimedb_data --name greptime --rm greptime/greptimedb:latest standalone start --http-addr 0.0.0.0:4000 --rpc-bind-addr 0.0.0.0:4001 --mysql-addr 0.0.0.0:4002 --postgres-addr 0.0.0.0:4003
```

**With GreptimeDB's install script**（用 GreptimeDB 的安装脚本，仅 macOS 和 Linux）

```sh
curl -fsSL https://raw.githubusercontent.com/greptimeteam/greptimedb/main/scripts/install.sh | sh
./greptime standalone start
```

**Download page** 打开 GreptimeDB 在 GitHub 上的最新发布页，**Installation guide** 打开 GreptimeDB 的安装文档。

## 浏览器版 {#web}

无法启动外部程序的构建（例如浏览器版 `nsh run . --target web`）不支持安装 GreptimeDB。卡片会直接说明，并列出上述命令以及 **Download page** 和 **Installation guide** 链接。按其中任一方式启动 GreptimeDB 后，再在 **Connections** 中连接即可。

## 需要的系统工具 {#requirements}

安装过程仅依赖系统自带工具：

| 系统 | 下载 | 校验 | 解压 | 启动 |
| --- | --- | --- | --- | --- |
| Windows | `C:\Windows\System32\curl.exe` | `C:\Windows\System32\certutil.exe` | `C:\Windows\System32\tar.exe` | `cmd.exe` |
| macOS | `/usr/bin/curl` | `/usr/bin/shasum` | `/usr/bin/tar` | `/bin/sh` |
| Linux | PATH 中的 `curl` | PATH 中的 `sha256sum` | PATH 中的 `tar` | `/bin/sh` |

在 Windows 和 macOS 上，GrepDash 按完整路径调用这些工具，避免误用 PATH 中靠前的其他 `tar` 或 `curl`。由 GrepDash 安装的 GreptimeDB 通过系统 shell 启动，工作目录为 GrepDash 的 `greptimedb` 文件夹，并使用相对路径。
