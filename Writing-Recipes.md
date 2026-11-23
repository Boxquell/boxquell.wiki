# Writing Recipes

A recipe is a small TOML file with an install script and the network destinations the software needs.

Boxquell ships no recipes itself. On first use it adds the official repositories (agents, languages, tools and operating systems). You can add any number of others.

```sh
boxquell repo ls
boxquell repo add https://example.com/someone/boxquell-extras
boxquell repo add <git URL or local path> --name extras
boxquell repo update            # all, or name one
boxquell repo rm extras
boxquell add mybox extras:some-tool
```

A recipe is named `<repository>:<id>`. The short form works when it is unambiguous. The official repositories win, so a third-party repository cannot take over a name like `claude`.

> [!WARNING]
> Recipes run their own scripts inside the sandbox and open the destinations they list. Add only repositories you trust.

## Make a repository

A recipe repository is any git repository with `*.toml` files in a `recipes` directory (or at its top level). The file name is the recipe's id.

```toml
name = "Node.js"                       # shown in lists
category = "language"                  # agent, language, tool or ide
description = "Node.js with npm"
icon = "nodedotjs.svg"                 # optional; a file in the repository's icons/ directory
icon_color = "#5FA04E"                 # optional; the brand's colour behind the icon

versions = ["24", "22"]                # optional; first is the default, chosen as node@22
os = ["debian", "ubuntu"]              # optional; systems the script works on, debian when left out
requires = ["build-essential"]         # optional; installed first
install_allow = ["nodejs.org", "@packages"]   # open only while the install script runs
allow = ["registry.npmjs.org"]         # destinations the software needs afterwards
secrets = ["anthropic"]                # optional; host secrets this software can use
command = "node"                       # agents only: the command that starts it
ports = [3000]                         # optional; forwarded from the same port on 127.0.0.1

install = '''
# Runs in the sandbox as user `dev` with passwordless sudo, under `set -euo pipefail`.
# $BOXQUELL_VERSION holds the chosen version when the recipe has versions.
curl -fsSL "https://nodejs.org/dist/latest-v$BOXQUELL_VERSION.x/..." | ...
'''

[env]                                  # optional; variables for sessions in the sandbox
EXAMPLE = "1"
```

| Key | Meaning |
|---|---|
| `name`, `category`, `description` | Shown in lists. Category is `agent`, `language`, `tool` or `ide`. |
| `icon`, `icon_color` | Optional icon and its brand colour |
| `versions` | First is the default; choose with `node@22` |
| `os` | Systems the script works on; Debian when left out |
| `requires` | Recipes installed first (same repository first, then the others) |
| `install_allow` | Opened only while the install script runs. `@packages` means the system's package hosts. |
| `allow` | Destinations the software needs afterwards |
| `secrets` | Host secrets this software can use |
| `command` | Agents only: the command that starts it |
| `ports` | Forwarded from the same port on `127.0.0.1` of the host |
| `[env]` | Variables for sessions in the sandbox |

## Rules of thumb

- List every host the install script contacts in `install_allow`. Anything else is blocked, and `boxquell logs <sandbox> --blocked` shows what was refused.
- Keep `allow` as small as possible: these destinations stay open for the sandbox.
- The guest is Debian. Install to system paths (`/usr/local`) so every session finds the software.
- An icon is a small single-colour SVG (under 64 KB, no scripts or links); the UI paints it in the text colour.
- Never put credentials into a recipe. Name a secret instead; its value stays on the host.

Full reference: [docs/recipes.md](https://github.com/Boxquell/boxquell/blob/main/docs/recipes.md). Repositories also check their recipes in CI. Systems are defined the same way: see [[Writing OS Definitions]].

Next: [[Writing OS Definitions]] | [[Software]] | [[Contributing]]
