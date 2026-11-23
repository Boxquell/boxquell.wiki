# Command Reference

Every top-level `boxquell` command, one line each. Run `boxquell <command> --help` for options.

## Sandboxes

| Command | What it does |
|---|---|
| `new` | Create a sandbox (a form if you leave out the name). `--review`, `--template` |
| `up` | Start a sandbox. Without a name: the sandbox of the project in this folder, from its `boxquell.toml` ([[Project File]]) |
| `init` | Write a `boxquell.toml` for the project in this folder ([[Project File]]) |
| `down` | Stop a sandbox |
| `pause` | Freeze a running sandbox: it keeps its memory and programs but uses no CPU |
| `resume` | Continue a paused sandbox |
| `rm` | Delete a sandbox and its disk |
| `ls` | List sandboxes |
| `set` | Change CPUs, memory, disk size, working directory, idle stop, speed and data limits, autostart or environment; used from the next start |
| `snapshot` | Save the state of a sandbox's disk and come back to it (`take`, `ls`, `restore`, `rm`). See [[Snapshots and Templates]] |
| `template` | Sandboxes saved as a starting point for new ones (`save`, `ls`, `rm`). See [[Snapshots and Templates]] |
| `shell` | Open a shell in a sandbox, starting it if needed |
| `run` | Run a command (for example an agent) in a sandbox's `/workspace` |
| `task` | Give an installed agent a task to work through in the background (`--agent`, `--snapshot`, `--log`, `--stop`, `--wait`). See [[Tasks]] |
| `review` | Review mode: look at what the sandbox changed in its copy of the project and take it over or discard it. See [[Review Mode]] |

## Network

| Command | What it does |
|---|---|
| `allow` | Allow a destination (`--for <time>` ends the rule by itself) |
| `read` | Allow reading from a destination only: requests that fetch go through, those that send or change something do not |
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
| `add` | Install recipes into a sandbox, e.g. `boxquell add box claude python@3.13` (`--again` runs the install again, e.g. to update) |
| `remove` | Remove installed software from a sandbox, e.g. `boxquell remove box python` |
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
| `config` | Preferences: `notify-blocked`, `toast-blocked`, `browser-ui`, `listen`, `listen-port`, `update-repos`, `check-updates`, `idle-stop-minutes` |
| `daemon` | Run or stop the background daemon (`--stop` also stops all sandboxes) |
| `completions` | Print a completion script: bash, elvish, fish, powershell, zsh |

Global flags: `-h, --help` and `-V, --version`.

Next: [[Quick Start]] | [[Troubleshooting and FAQ]]
