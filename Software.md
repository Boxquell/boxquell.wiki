# Software

Agents, languages, tools and IDEs are installed into a sandbox as recipes. This page lists the official ones.

![The software catalogue with icons and a search field](images/software.png)

> [!NOTE]
> The tables below come from the recipe repositories as they are today. Run `boxquell recipes` for the list your installation sees, and `boxquell repo update` to fetch newer recipes. The desktop app and web UI fetch repositories once a day (Settings, General).

## How to install

```sh
boxquell recipes                                  # everything that can be installed
boxquell add mybox claude node@22 ripgrep         # into an existing sandbox
boxquell new mybox --workspace . --with claude,python@3.13   # at creation
```

A recipe is named `<repository>:<id>`, for example `languages:node`. The short name works when it is unambiguous. The official repositories win over others. Choose a version with `<recipe>@<version>`. Software that is already installed is greyed out in the catalogue.

Each recipe lists the network destinations it needs. See [[Network]] for how they are opened, and [[Writing Recipes]] for the format.

## Agents

Repository: [boxquell-agents](https://github.com/Boxquell/boxquell-agents).

| Name | Id | What it is | Versions (default first) | Systems |
|---|---|---|---|---|
| Aider | `aider` | AI pair programming in the terminal (`aider`) | - | debian, ubuntu |
| Amp | `amp` | Sourcegraph's coding agent (`amp`) | - | debian, ubuntu |
| Claude Code | `claude` | Anthropic's coding agent (`claude`) | - | debian, ubuntu |
| Codex | `codex` | OpenAI's coding agent (`codex`) | - | debian, ubuntu |
| Cursor CLI | `cursor` | Cursor's coding agent (`cursor-agent`) | - | debian, ubuntu |
| Gemini CLI | `gemini` | Google's coding agent (`gemini`) | - | debian, ubuntu |
| GitHub Copilot CLI | `copilot` | GitHub's coding agent (`copilot`) | - | debian, ubuntu |
| goose | `goose` | Block's open-source coding agent for many providers (`goose`) | - | debian, ubuntu |
| herdr | `herdr` | Terminal workspace that supervises coding agents (`herdr`); from your computer, attach with `herdr --remote boxquell-<name>` | - | debian, ubuntu |
| opencode | `opencode` | Open-source coding agent for many providers (`opencode`) | - | debian, ubuntu |
| Orca server | `orca` | Headless Orca runtime (`orca serve`) for the Orca desktop app to connect to | - | debian, ubuntu |
| pi | `pi` | Minimal terminal coding agent (`pi`) | - | debian, ubuntu |
| Qwen Code | `qwen` | Alibaba's coding agent for Qwen models (`qwen`) | - | debian, ubuntu |

The Orca server listens on port 7777 in the sandbox. Installing the recipe forwards that port from `127.0.0.1:7777` on your computer. herdr has no port of its own: run `boxquell ssh-config --install` once and attach with `herdr --remote boxquell-<name>`. See the [repository README](https://github.com/Boxquell/boxquell-agents) for pairing from another device.

## Languages

Repository: [boxquell-languages](https://github.com/Boxquell/boxquell-languages). Rust, Ruby and Lua need the C build tools from the tools repository (`build-essential`); the recipes list it under `requires`.

| Name | Id | What it is | Versions (default first) | Systems |
|---|---|---|---|---|
| C | `c` | gcc and clang with make, the gdb debugger and valgrind | - | debian, ubuntu |
| C++ | `cpp` | g++ and clang++ with CMake, Ninja, gdb, clang-format and clang-tidy | - | debian, ubuntu |
| Dart | `dart` | Dart SDK with the pub package manager | - | debian, ubuntu |
| Elixir | `elixir` | Elixir with Erlang/OTP 28 and Mix, from the precompiled builds of builds.hex.pm | 1.20, 1.19, 1.18 | debian, ubuntu |
| Free Pascal | `pascal` | Free Pascal compiler (`fpc`) with its units, from Debian | - | debian, ubuntu |
| Go | `go` | Go toolchain in /usr/local/go | 1.27, 1.26, 1.25 | debian, ubuntu |
| Java | `java` | Eclipse Temurin JDK with Maven and Gradle | 25, 21, 17 | debian, ubuntu |
| Kotlin | `kotlin` | Kotlin compiler (`kotlinc`) in /usr/local/kotlin; installs the JDK from this repository | 2.4, 2.3, 2.2 | debian, ubuntu |
| Lua | `lua` | Lua interpreter and compiler, built from source into /usr/local | 5.5, 5.4 | debian, ubuntu |
| .NET | `dotnet` | .NET SDK with the `dotnet` command, in /usr/local/dotnet | 10.0, 11.0 | debian, ubuntu |
| Node.js | `node` | Node.js with npm, installed to /usr/local | 24, 26, 22, 20 | debian, ubuntu |
| Perl | `perl` | Perl from Debian with cpanminus for modules from CPAN | - | debian, ubuntu |
| PHP | `php` | PHP command line with common extensions, from packages.sury.org | 8.5, 8.4, 8.3, 8.2 | debian |
| Python | `python` | Python 3 managed by uv (`python3`, `uv`, `uvx`) | 3.15, 3.14, 3.13, 3.12 | debian, ubuntu |
| Ruby | `ruby` | Ruby with gem and bundler, built from source into /usr/local | 4.0, 3.4, 3.3 | debian, ubuntu |
| Rust | `rust` | Stable Rust via rustup (`cargo`, `rustc`) | - | debian, ubuntu |
| Zig | `zig` | Zig compiler and build system in /usr/local/zig | 0.17, 0.16, 0.15 | debian, ubuntu |

## Tools

Repository: [boxquell-tools](https://github.com/Boxquell/boxquell-tools).

| Name | Id | What it is | Versions (default first) | Systems |
|---|---|---|---|---|
| Adminer | `adminer` | Adminer, a database manager in a single PHP file for MariaDB and PostgreSQL, served with PHP's built-in web server on port 8082 and started at every boot (needs `php`; the servers come from the `mariadb` and `postgres` recipes) | - | debian, ubuntu |
| Android SDK | `android-sdk` | Android command-line tools, platform tools, a platform and build tools, for building apps with Gradle or Flutter; installing it accepts Google's SDK licences. No emulator. | 36, 35, 34 | debian, ubuntu |
| AWS CLI | `aws-cli` | AWS CLI v2 (`aws`), installed system-wide with AWS's own installer | - | debian, ubuntu |
| Azure CLI | `azure-cli` | Azure CLI (`az`) from Microsoft's apt repository | - | debian, ubuntu |
| bat | `bat` | A cat clone with syntax highlighting (`bat`) | - | debian, ubuntu |
| Bitbucket CLI | `bitbucket-cli` | `bkt` (avivsinai/bitbucket-cli) for Bitbucket Cloud; allow your workspace with a `bitbucket` secret that sets BKT_TOKEN | - | debian, ubuntu |
| Bun | `bun` | Bun runtime, package manager and bundler for JavaScript and TypeScript | - | debian, ubuntu |
| C/C++ build tools | `build-essential` | gcc, g++, make and pkg-config from Debian | - | debian, ubuntu |
| Caddy | `caddy` | Caddy (`caddy`), a web server with automatic HTTPS, from the official Debian repository; not started by itself, for example `caddy file-server --listen :2015` (port 2015 is forwarded) | - | debian, ubuntu |
| cargo-binstall | `cargo-binstall` | cargo-binstall (`cargo binstall`), installs Rust tools as prebuilt binaries instead of compiling them (needs `rust`) | - | debian, ubuntu |
| cargo-nextest | `cargo-nextest` | cargo-nextest (`cargo nextest`), a faster test runner for Rust (needs `rust`) | - | debian, ubuntu |
| CMake | `cmake` | CMake from the Kitware release installer, installed to /usr/local (needs a C/C++ compiler, for example `build-essential`) | - | debian, ubuntu |
| Composer | `composer` | Dependency manager for PHP (`composer`) | - | debian |
| Confluence CLI | `confluence-cli` | `confluence` (pchuri/confluence-cli) for Confluence Cloud; allow your site with a `confluence` secret that sets CONFLUENCE_API_TOKEN | - | debian, ubuntu |
| Delve | `delve` | Delve (`dlv`), the Go debugger (needs `go`) | - | debian, ubuntu |
| Deno | `deno` | Deno runtime for TypeScript and JavaScript | - | debian, ubuntu |
| Docker | `docker` | Docker Engine with Buildx and Compose; containers use the sandbox's network (`--network host`) | - | debian |
| ESLint | `eslint` | ESLint (`eslint`) as a global npm package (needs `node`) | - | debian, ubuntu |
| fd | `fd` | Fast, friendly alternative to find (`fd`) | - | debian, ubuntu |
| FFmpeg | `ffmpeg` | FFmpeg and ffprobe for converting audio and video | - | debian, ubuntu |
| Flutter | `flutter` | Flutter SDK with its own Dart, for web apps and, with the Android SDK, Android apps | - | debian, ubuntu |
| fzf | `fzf` | Command-line fuzzy finder (`fzf`) | - | debian, ubuntu |
| Git | `git` | git with Git LFS from Debian | - | debian, ubuntu |
| GitHub CLI | `gh` | `gh`, with github.com allowed for git and the API | - | debian, ubuntu |
| GitLab CLI | `glab` | `glab`, with gitlab.com allowed for git and the API (set GITLAB_TOKEN with a `gitlab` secret) | - | debian, ubuntu |
| golangci-lint | `golangci-lint` | golangci-lint, the Go linters runner (needs `go`) | - | debian, ubuntu |
| Google Cloud CLI | `gcloud` | Google Cloud CLI (`gcloud`, `gsutil`, `bq`) from Google's apt repository | - | debian, ubuntu |
| Helm | `helm` | Helm, the Kubernetes package manager, from the Helm project's apt repository | - | debian, ubuntu |
| Homebrew | `homebrew` | Homebrew, the package manager (`brew`), in /home/linuxbrew/.linuxbrew | - | debian |
| ImageMagick | `imagemagick` | ImageMagick command-line tools (`convert`, `identify`, `mogrify`) for editing images | - | debian, ubuntu |
| Jira CLI | `jira-cli` | `jira` (ankitpokhrel/jira-cli) for Jira Cloud; allow your site with a `jira` secret that sets JIRA_API_TOKEN | - | debian, ubuntu |
| jq | `jq` | Command-line JSON processor | - | debian, ubuntu |
| JupyterLab | `jupyter` | JupyterLab on port 8888, started at every boot and reachable from the host without a token (needs `python`) | - | debian, ubuntu |
| just | `just` | `just`, a command runner for project recipes (justfile) | - | debian, ubuntu |
| kubectl | `kubectl` | kubectl, the Kubernetes command-line client (latest stable release, checksum verified) | - | debian, ubuntu |
| Laravel installer | `laravel` | The Laravel installer (`laravel new`), installed with Composer (needs `composer`) | - | debian, ubuntu |
| Lazarus | `lazarus` | Lazarus build tools for Free Pascal projects: `lazbuild` and the component library, to build Lazarus projects without the IDE window | - | debian, ubuntu |
| Mailpit | `mailpit` | Mailpit, which catches outgoing mail: SMTP on 127.0.0.1:1025, web UI on port 8025; started at every boot | - | debian, ubuntu |
| MariaDB | `mariadb` | MariaDB server and the `mariadb`/`mysql` clients (Debian ships MariaDB, not MySQL), started at every boot and listening on localhost only; the user and database `dev` exist, without a password (local socket) | - | debian, ubuntu |
| Netlify CLI | `netlify` | `netlify` for deploying to Netlify (installs Node.js); set a `netlify` secret on NETLIFY_AUTH_TOKEN to log in | - | debian, ubuntu |
| OpenTofu | `opentofu` | OpenTofu (`tofu`) from the OpenTofu project's apt repository | - | debian, ubuntu |
| phpMyAdmin | `phpmyadmin` | phpMyAdmin for the local MariaDB, served with PHP's built-in web server on port 8081 and started at every boot; signed in as the MariaDB user `dev` without a password (needs `php` and `mariadb`) | - | debian, ubuntu |
| Playwright | `playwright` | Playwright (`playwright`) with headless Chromium and its system libraries, for browser tests | - | debian, ubuntu |
| pnpm | `pnpm` | pnpm, the fast disk-efficient package manager for Node.js | - | debian, ubuntu |
| Poetry | `poetry` | Poetry (`poetry`), dependency management and packaging for Python (needs `python`) | - | debian, ubuntu |
| PostgreSQL | `postgres` | PostgreSQL server and `psql`, started at every boot and listening on localhost only; the role and database `dev` exist, without a password (local socket and 127.0.0.1) | - | debian, ubuntu |
| Prettier | `prettier` | Prettier (`prettier`), the code formatter, as a global npm package (needs `node`) | - | debian, ubuntu |
| Redis | `redis` | Redis server and `redis-cli`, started at every boot and listening on localhost only (127.0.0.1:6379, no password) | - | debian, ubuntu |
| ripgrep | `ripgrep` | Fast recursive search (`rg`) | - | debian, ubuntu |
| Ruby on Rails | `rails` | Ruby on Rails (`rails`), installed as a gem (needs `ruby`) | - | debian, ubuntu |
| Ruff | `ruff` | Ruff (`ruff`), a fast Python linter and formatter | - | debian, ubuntu |
| Sentry CLI | `sentry-cli` | `sentry-cli` for releases and source maps; set a `sentry` secret on SENTRY_AUTH_TOKEN to log in | - | debian, ubuntu |
| ShellCheck | `shellcheck` | Static analysis for shell scripts (`shellcheck`) | - | debian, ubuntu |
| SQLite | `sqlite` | The `sqlite3` command-line shell from Debian | - | debian, ubuntu |
| Stripe CLI | `stripe` | `stripe` for working with the Stripe API and webhooks; log in with `stripe login` or pass `--api-key` | - | debian, ubuntu |
| Symfony CLI | `symfony-cli` | The Symfony CLI (`symfony`) for creating and serving Symfony projects (needs `php`) | - | debian, ubuntu |
| Terraform | `terraform` | Terraform from HashiCorp's apt repository | - | debian, ubuntu |
| tmux | `tmux` | Terminal multiplexer (`tmux`) | - | debian, ubuntu |
| TypeScript | `typescript` | The TypeScript compiler (`tsc`, `tsserver`) as a global npm package (needs `node`) | - | debian, ubuntu |
| Vercel CLI | `vercel` | `vercel` for deploying to Vercel (installs Node.js); set a `vercel` secret on VERCEL_TOKEN to log in | - | debian, ubuntu |
| Wrangler | `wrangler` | `wrangler`, the Cloudflare Workers CLI (installs Node.js); set a `cloudflare` secret on CLOUDFLARE_API_TOKEN to log in | - | debian, ubuntu |
| Yarn | `yarn` | Yarn (modern, through Corepack) for Node.js | - | debian, ubuntu |

Docker in a sandbox runs without its own network bridge. Give containers the sandbox's network:

```sh
docker run --rm --network host alpine wget -qO- https://example.com
docker build --network host -t app .
```

In Compose files use `network_mode: host`. Containers are held to the sandbox's network rules, and their connections show up in the network log. Without `--network host` a container has no network.

## IDEs

Also from boxquell-tools.

| Name | Id | What it is | Versions (default first) | Systems |
|---|---|---|---|---|
| code-server | `code-server` | VS Code in the browser, served from the sandbox on port 8080 | - | debian, ubuntu |
| JetBrains Remote | `jetbrains-remote` | Opens the network for JetBrains Gateway to install its IDE backend and plugins | - | debian, ubuntu |
| VS Code Remote | `vscode-remote` | Opens the network for VS Code's Remote-SSH server and its extensions | - | debian, ubuntu |

`code-server` is started with `boxquell run mybox code-server`; open http://127.0.0.1:8080 (forwarded on install). For `vscode-remote` and `jetbrains-remote`, run `boxquell ssh-config --install` once and connect the IDE to the ssh host `boxquell-<name>`. See [[Sandboxes]].

> [!NOTE]
> The "Systems" column is the `os` list of the recipe. A recipe without one is written for Debian. See [[Operating Systems]].

Next: [[Operating Systems]] | [[Agent Configuration]] | [[Writing Recipes]]
