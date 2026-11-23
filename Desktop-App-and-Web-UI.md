# Desktop App and Web UI

The desktop app and the browser UI show the same interface.

![Overview: load of all sandboxes](images/overview.png)

## Open it

```sh
boxquell ui              # opens the app
boxquell ui --no-open    # only print the address
```

The desktop app is a window of its own. It finds the running daemon or starts one. Closing the window leaves Boxquell in the system tray, with a menu to open it again, use the emergency stop, or quit. The installers set it up with an entry in the application menu (Linux), Applications (macOS) or the Start menu (Windows); see [[Installation]]. The app finds the `boxquell` command where the installers and Homebrew put it, also when started from the menu.

To use a web browser instead, switch that on:

```sh
boxquell config browser-ui on
```

## Layout

The sidebar has Overview, Terminals, Notifications, Usage and Settings, and lists your sandboxes with a power button each. The emergency stop switch is in the sidebar too. When a newer release exists, the sidebar says so.

The overview shows CPU, memory, disk, network throughput and the number of allowed and blocked connections for all sandboxes. It also shows the load of this computer itself: CPU, memory and the disk that holds the sandboxes.

Each sandbox shows the same for itself, names its system, and has these tabs:

| Tab | What it does |
|---|---|
| Overview | Load, system and addresses of the sandbox |
| Terminal | A shell in the sandbox, in the window |
| Tasks | Tasks given to an agent, with the log of each ([[Tasks]]) |
| Review | What the sandbox changed in its copy of the project, to take over or discard ([[Review Mode]]) |
| Software | Catalogue with icons and search; Remove and Update on installed software ([[Software]]) |
| Config | Settings and keys of installed software, and variables ([[Config Tab and Credentials]]) |
| Agent | Instructions, skills, MCP servers and the model of each agent ([[Agent Configuration]]) |
| Network | Rules, port forwards, limits, traffic and the log ([[Network]]) |
| Log | The sandbox's log |
| Secrets | Secrets and SSH keys ([[Secrets]], [[SSH Keys for Git]]) |
| Settings | Settings of the sandbox, such as idle stop, and its snapshots ([[Sandboxes]], [[Snapshots and Templates]]) |

| Page | What it does |
|---|---|
| Overview | Load and network of all sandboxes, and of this computer |
| Terminals | Shells in your sandboxes, in the window |
| Notifications | Blocked connections: allow, ignore or dismiss ([[Network]]) |
| Usage | Tokens, estimated cost and limits per key ([[Usage and Costs]]) |

The software catalogue follows changes to the repositories without a reload. Software that is installed already is greyed out.

## Settings

![General settings](images/settings.png)

Settings has the tabs General, Agents, Plugins, Secrets, Network, Logs and About. Logs, version, update check, changelog and third-party notices are inside the interface.

Under General:

| Setting | Meaning |
|---|---|
| Keep repositories up to date | Fetches new and changed agents, languages, tools and systems once a day. Installed software stays as it is. |
| Look for new versions of Boxquell | Asks GitHub once a day for the latest release and tells you with a notification and in the sidebar. Nothing is installed by itself. |
| Stop sandboxes when idle | Stops a sandbox with no terminal open, hardly any CPU use and no data to or from outside after the time you set (`boxquell config idle-stop-minutes 30`). A sandbox can have its own value. |
| Notification on this computer | Desktop notification when a connection is blocked |
| Message on this page | A message with a button to allow the destination |
| Allow opening this interface in a web browser | Off: only the app shows the interface. On: `boxquell ui` opens it in your browser. |
| Where the browser interface can be opened | This computer only (`127.0.0.1`) is always on; other addresses can be added. |

The matching commands:

```sh
boxquell config notify-blocked off
boxquell config toast-blocked off
boxquell config browser-ui on
boxquell config update-repos off         # daily repository updates
boxquell config check-updates off        # daily look for a new release
boxquell config idle-stop-minutes 30
boxquell config listen 192.168.1.20      # addresses separated by commas, or off
boxquell config listen-port <port>
```

> [!WARNING]
> The web UI can be opened on other network addresses, but that connection is not encrypted. Use it only in networks you trust. The daemon itself listens on `127.0.0.1` and every API request needs a token stored in a file readable by you alone.

Next: [[Agent Configuration]] | [[Network]] | [[Command Reference]]
