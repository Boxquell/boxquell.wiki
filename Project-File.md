# Project File

A `boxquell.toml` in a project folder describes its sandbox.

```toml
# boxquell.toml, in the project folder
software = ["claude", "node@24", "git"]
allow = ["registry.npmjs.org", "github.com"]
read = ["docs.example.com"]
ports = ["3000"]

[env]
NODE_ENV = "development"
```

## Use it

```sh
boxquell up            # in the project folder: creates the sandbox from the file (after asking) and starts it
boxquell init          # writes boxquell.toml from the sandbox that has this folder as its project folder
```

| Command | Meaning |
|---|---|
| `boxquell up [NAME]` | Without a name: the sandbox of the project in this folder. It is created when it does not exist. `-y, --yes` skips the question. |
| `boxquell init [NAME]` | Write the file from the sandbox of this folder, or the one named. `--force` replaces a file that is there. |

In the app, choosing a project folder with a `boxquell.toml` offers to use it.

## Keys

The README names these keys. `software`, `allow`, `read`, `ports` and `[env]` are in the example above.

| Key | Meaning |
|---|---|
| `name` | Name of the sandbox |
| `os` | Operating system |
| `cpus`, `memory`, `disk` | Resources |
| `mode` | Network mode, `whitelist` or `blacklist` |
| `software` | Recipes to install, e.g. `node@24` |
| `allow` | Destinations to allow |
| `read` | Destinations to allow for reading only. See [[Network]]. |
| `deny` | Destinations to block |
| `ports` | Port forwards |
| `workdir` | Directory where shells and agents start |
| `autostart` | What starts with the sandbox |
| `secrets` | Names of secrets. Values stay on your computer. |
| `idle_stop` | Minutes without work before the sandbox stops |
| `upload_limit`, `download_limit` | Data limits. See [[Network]]. |
| `[env]` | Environment variables for sessions in the sandbox |

## Safety

> [!WARNING]
> A project may come with a `boxquell.toml` someone else wrote. Before a sandbox is created from a file, `boxquell up` shows what it asks for. Read it.

A sandbox that exists gets what the file names and it lacks. Nothing is taken away.

Next: [[Sandboxes]] | [[Snapshots and Templates]] | [[Network]]
