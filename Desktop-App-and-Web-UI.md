# Desktop App and Web UI

The desktop app and the browser UI show the same interface.

![Overview: load of all sandboxes](images/overview.png)

## Open it

```sh
boxquell ui              # opens the app
boxquell ui --no-open    # only print the address
```

The desktop app is a window of its own. It finds the running daemon or starts one. Closing the window leaves Boxquell in the system tray, with a menu to open it again, use the emergency stop, or quit. The installers put it into the application menu (see [[Installation]]).

To use a web browser instead, switch that on:

```sh
boxquell config browser-ui on
```

## Layout

The sidebar has Overview, Terminals, Notifications and Settings, and lists your sandboxes with a power button each. The overview shows CPU, memory, disk, network throughput and the number of allowed and blocked connections for all sandboxes. Each sandbox shows the same for itself, names its system, and has tabs: Terminal, Software, Network, Secrets, Agent and Settings. The emergency stop switch is in the sidebar.

| Page | What it does |
|---|---|
| Overview | Load and network of all sandboxes |
| Terminals | Shells in your sandboxes, in the window |
| Notifications | Blocked connections: allow, ignore or dismiss ([[Network]]) |
| Software | Catalogue with icons and search ([[Software]]) |
| Network | Rules, port forwards and the log ([[Network]]) |
| Secrets | Secrets and SSH keys ([[Secrets]], [[SSH Keys for Git]]) |

## Settings

![General settings](images/settings.png)

Settings has the tabs General, Agents, Plugins, Secrets, Network, Logs and About. Logs, version, update check, changelog and third-party notices are inside the interface.

Under General:

| Setting | Meaning |
|---|---|
| Keep repositories up to date | Fetches new and changed agents, languages, tools and systems once a day. Installed software stays as it is. |
| Look for new versions of Boxquell | Asks GitHub once a day for the latest release and tells you with a notification and in the sidebar. Nothing is installed by itself. |
| Notification on this computer | Desktop notification when a connection is blocked |
| Message on this page | A message with a button to allow the destination |
| Allow opening this interface in a web browser | Off: only the app shows the interface. On: `boxquell ui` opens it in your browser. |
| Where the browser interface can be opened | This computer only (`127.0.0.1`) is always on; other addresses can be added. |

The matching commands:

```sh
boxquell config notify-blocked off
boxquell config toast-blocked off
boxquell config browser-ui on
boxquell config listen 192.168.1.20      # addresses separated by commas, or off
boxquell config listen-port <port>
```

> [!WARNING]
> The web UI can be opened on other network addresses, but that connection is not encrypted. Use it only in networks you trust. The daemon itself listens on `127.0.0.1` and every API request needs a token stored in a file readable by you alone.

Next: [[Agent Configuration]] | [[Network]] | [[Command Reference]]
