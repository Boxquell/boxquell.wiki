<p align="center">
  <img src="images/logo.png" width="140" alt="Boxquell logo: a drop rising out of an open box">
</p>

<h1 align="center">Boxquell</h1>

<p align="center"><b>Run coding agents in microVMs where every network connection has to be allowed, and every attempt is logged.</b></p>

Boxquell gives each coding agent (Claude Code, Codex, opencode, pi and more) its own small virtual machine. The sandbox has a real VM boundary, a network that is closed until you open it, and a log of every connection attempt. Your API keys stay on your computer: the sandbox sees a placeholder, and the real key is added to the request on its way out. There is no account and no cloud service. You manage sandboxes with a CLI, a desktop app or a browser UI.

> [!NOTE]
> Boxquell is in early development. It is built and tested on **Linux** (x86_64, KVM). The code is written for macOS and Windows too, and CI builds it there, but nobody has run a sandbox on those systems yet. Expect rough edges and breaking changes.

![Overview: the load of all sandboxes](images/overview.png)

## How it works

```mermaid
flowchart LR
  agent["Agent<br>in a microVM"] -->|"the only route out"| gw
  subgraph gw["Gateway (on your computer)"]
    rules["Rules<br>allow / deny"]
    log[("Connection log")]
    inject["Secret injection"]
  end
  rules --> log
  inject -.-> rules
  gw -->|"allowed connections"| net(("Internet"))
```

The sandbox has one network device. Its other end is a network stack inside the Boxquell daemon, so there is no way around the rules. See [[Security Model]].

## Features

| | Feature | What it means |
|---|---|---|
| 🧱 | **Real VM boundary** | Each sandbox is a microVM (libkrun or QEMU) with its own kernel. See [[Sandboxes]]. |
| 🚪 | **Network closed by default** | Allow names, wildcards, addresses or networks. Or switch to a blacklist. See [[Network]]. |
| 📜 | **Connection log** | Every DNS lookup and connection attempt with destination, verdict, rule, bytes and duration. |
| 🔑 | **Keys stay on the host** | Placeholders inside, real keys only towards the hosts they belong to. See [[Secrets]]. |
| 🔐 | **SSH keys for git** | A sandbox can sign with your keys without ever holding them. See [[SSH Keys for Git]]. |
| 🧩 | **Recipes** | Agents, languages, tools and IDEs from git repositories. See [[Software]]. |
| 🖥️ | **Operating systems** | Debian, Ubuntu, Alpine, Arch and AlmaLinux definitions. See [[Operating Systems]]. |
| 🖱️ | **CLI, desktop app, web UI** | One place for any number of sandboxes. See [[Desktop App and Web UI]]. |
| 🤝 | **MCP server** | An assistant on your computer can create sandboxes, run commands in them and read the network log. See [[MCP Server]]. |
| 🔍 | **Review mode** | The sandbox works on a copy of the project; you take over its changes after a look. See [[Review Mode]]. |
| 🕐 | **Tasks** | Give an agent a task to work through in the background. See [[Tasks]]. |
| 📸 | **Snapshots and templates** | Go back to an earlier disk, or start new sandboxes from a saved one. See [[Snapshots and Templates]]. |
| 📊 | **Usage and costs** | Tokens per key, sandbox and model, an estimated cost and limits per day. See [[Usage and Costs]]. |
| 📄 | **Project file** | A `boxquell.toml` describes a project's sandbox. See [[Project File]]. |
| ⚙️ | **Config tab** | Settings and keys of installed software. See [[Config Tab and Credentials]]. |
| ⏱️ | **Finer network rules** | Rules that end by themselves, read-only rules, data and speed limits, traffic statistics. See [[Network]]. |
| 🛑 | **Emergency stop** | One switch cuts every sandbox off at once. |

## Quick links

| I want to... | Go to |
|---|---|
| Install Boxquell | [[Installation]] |
| Run my first agent | [[Quick Start]] |
| Open or close the network | [[Network]] |
| Use my API keys safely | [[Secrets]] |
| Look up a command | [[Command Reference]] |
| Understand what is protected | [[Security Model]] |
| Fix a problem | [[Troubleshooting and FAQ]] |
| Add my own software or system | [[Writing Recipes]], [[Writing OS Definitions]] |

Source code: [Boxquell/boxquell](https://github.com/Boxquell/boxquell). Licence: MIT or Apache-2.0.

Next: [[Installation]] | [[Quick Start]]
