---
title: "Run GreptimeDB on this computer from GrepDash"
description: "Install, verify, start, and stop the official GreptimeDB release from GrepDash Settings, reuse a greptime binary on PATH, and auto-start it with GrepDash."
---

# GreptimeDB on this computer

If you don't have GreptimeDB running yet, the desktop app can run one for you. It downloads the official release, verifies its checksum, stores it in GrepDash's data folder, and starts it in standalone mode on `localhost:4000`. Nothing is installed system-wide.

Open **Settings**. The first card is **GreptimeDB on this computer**. The badge at the top right shows its state: **Not installed**, **Installed · v…**, **Installing**, **Starting**, **Running**, **Running (started elsewhere)**, or **Problem**.

The banner that appears when nothing answers at `localhost` leads here too: click **Set up GreptimeDB**.

## Install the latest release {#install}

When the card opens, GrepDash asks GitHub for the latest GreptimeDB release and picks the archive for your OS and CPU. The card then says which version and build it found, how large the download is, and where it will keep it.

Click **Install GreptimeDB v…**. GrepDash:

1. downloads the archive from GitHub with the system's `curl` (the card shows **Downloading … MB of … MB**),
2. verifies it against the published SHA-256 checksum (**Checking the download's SHA-256…**), using `certutil` on Windows, `shasum` on macOS, and `sha256sum` on Linux,
3. unpacks it with `tar` into `greptimedb/<version>` in GrepDash's data folder (**Unpacking…**) and deletes the archive,
4. starts it, as described below.

If the download does not match its checksum, GrepDash deletes it and stops with an error. See [Troubleshooting](/troubleshooting#local-greptimedb).

A fresh install has **Start when GrepDash opens** turned on.

## Start and stop {#start}

Once GreptimeDB is installed, the card shows **Start GreptimeDB** and the **Start when GrepDash opens** switch.

**Start GreptimeDB** runs:

```sh
greptime standalone start --data-home <GrepDash data folder>/greptimedb/data
```

GrepDash then waits up to 60 seconds for `http://localhost:4000/health` to answer (**Starting GreptimeDB and waiting for it to answer at localhost:4000…**). The last lines GreptimeDB writes show under the message.

When it answers, the card reads **Running** and says where the data is. GrepDash also makes a connection to `localhost:4000` the active one: it uses an existing connection with a `localhost` address, or adds one named **This computer**. If you switch to another connection later, **Connect GrepDash to it** switches back.

**Stop** ends the GreptimeDB process that GrepDash started.

If GreptimeDB exits on its own with an error, the badge turns to **Problem** and the card shows the exit code and its last lines.

## Start with GrepDash {#autostart}

With **Start when GrepDash opens** on, GrepDash starts its GreptimeDB at launch, before it checks the connection. It does this only when the active connection points at `localhost`.

## GreptimeDB that is already here {#existing}

GrepDash looks for what you already have before it offers a download:

- **A `greptime` binary on PATH.** The card says **GreptimeDB v… is already installed on this computer (greptime on PATH)** and offers **Start it**. GrepDash runs that `greptime` and stores its data in GrepDash's data folder. **Start when GrepDash opens** stays off until you enable it.
- **A GreptimeDB already listening on port 4000.** Before starting, GrepDash checks whether something already answers at `localhost:4000`. If it does, GrepDash uses it as is: the badge reads **Running (started elsewhere)** and there is no **Stop** button, because GrepDash did not start it.

## Other ways to run GreptimeDB {#other-ways}

Expand **Other ways to run GreptimeDB** at the bottom of the card for commands you can copy:

**With Docker**

```sh
docker run -p 127.0.0.1:4000-4003:4000-4003 -v greptimedb_data:/greptimedb_data --name greptime --rm greptime/greptimedb:latest standalone start --http-addr 0.0.0.0:4000 --rpc-bind-addr 0.0.0.0:4001 --mysql-addr 0.0.0.0:4002 --postgres-addr 0.0.0.0:4003
```

**With GreptimeDB's install script** (macOS and Linux)

```sh
curl -fsSL https://raw.githubusercontent.com/greptimeteam/greptimedb/main/scripts/install.sh | sh
./greptime standalone start
```

**Download page** opens GreptimeDB's latest release on GitHub, and **Installation guide** opens GreptimeDB's documentation.

## In the browser {#web}

A build that can't run programs, such as the browser version (`nsh run . --target web`), can't install GreptimeDB. Its card says so and shows the commands above, with the **Download page** and **Installation guide** links. Start GreptimeDB one of those ways, then connect to it under **Connections**.

## What GrepDash needs from your system {#requirements}

The install uses tools that come with the system:

| System | Download | Checksum | Unpack | Start |
| --- | --- | --- | --- | --- |
| Windows | `C:\Windows\System32\curl.exe` | `C:\Windows\System32\certutil.exe` | `C:\Windows\System32\tar.exe` | `cmd.exe` |
| macOS | `/usr/bin/curl` | `/usr/bin/shasum` | `/usr/bin/tar` | `/bin/sh` |
| Linux | `curl` on PATH | `sha256sum` on PATH | `tar` on PATH | `/bin/sh` |

GrepDash invokes the Windows and macOS tools by their full path so a different `tar` or `curl` earlier on PATH is never used instead. The installed copy starts through the system shell from GrepDash's `greptimedb` folder using relative paths.
