# Command Reference

Every top-level `boxquell` command, one line each. Run `boxquell <command> --help` for options.

## Sandboxes

| Command | What it does |
|---|---|
| `new` | Create a sandbox (a form if you leave out the name) |
| `up` | Start a sandbox |
| `down` | Stop a sandbox |
| `pause` | Freeze a running sandbox: it keeps its memory and programs but uses no CPU |
| `resume` | Continue a paused sandbox |
| `rm` | Delete a sandbox and its disk |
| `ls` | List sandboxes |
| `set` | Change CPUs, memory, disk size, working directory, autostart or environment; used from the next start |
| `shell` | Open a shell in a sandbox, starting it if needed |
| `run` | Run a command (for example an agent) in a sandbox's `/workspace` |

## Network

| Command | What it does |
|---|---|
| `allow` | Allow a destination |
| `deny` | Block a destination explicitly |
| `unrule` | Remove a rule, e.g. `boxquell unrule box "allow example.com"` |
| `mode` | Switch a sandbox between whitelist and blacklist |
| `policy` | Show a sandbox's network rules |
| `global` | Rules for every sandbox (`allow`, `deny`, `unrule`, `ls`) |
| `lockdown` | Emergency stop for every sandbox (`on`, `off`, or nothing to show) |
| `logs` | Show the network log (`-f`, `-b`, `-n <lines>`) |
| `port` | Forward ports of this computer into a sandbox (`add`, `rm`, `ls`) |

## Secrets and keys

| Command | What it does |
|---|---|
| `secret` | Manage credentials that stay on the host (`set`, `ls`, `rm`, `attach`) |
| `ssh-keys` | SSH keys of this computer a sandbox may use |
| `mcp` | Serve the Model Context Protocol on standard input and output, for assistants on this computer. See [[MCP Server]] |
| `claude-settings` | Give a sandbox Claude Code settings, e.g. for a LiteLLM gateway |

## Software and systems

| Command | What it does |
|---|---|
| `recipes` | List what can be installed |
| `add` | Install recipes into a sandbox, e.g. `boxquell add box claude python@3.13` |
| `repo` | Manage recipe repositories (`add`, `ls`, `update`, `rm`) |
| `os` | List systems or get their images (`ls`, `install`, `pull`, `build`) |
| `agent` | Instructions, skills and MCP servers (`show`, `set`, `skill-add`, `skill-rm`) |

## Access and sharing

| Command | What it does |
|---|---|
| `ssh-config` | Let `ssh`, VS Code and JetBrains reach sandboxes as `ssh boxquell-<name>` (`--install`) |
| `share` | Share more directories with a sandbox, libkrun backend (`add`, `rm`, `ls`) |
| `ui` | Open the web UI (`--no-open` only prints the address) |

## Host and setup

| Command | What it does |
|---|---|
| `doctor` | Check that this host can run sandboxes |
| `config` | Preferences: `notify-blocked`, `toast-blocked`, `browser-ui`, `listen`, `listen-port` |
| `daemon` | Run or stop the background daemon (`--stop` also stops all sandboxes) |
| `completions` | Print a completion script: bash, elvish, fish, powershell, zsh |

Global flags: `-h, --help` and `-V, --version`.

Next: [[Quick Start]] | [[Troubleshooting and FAQ]]
