# Quick Start

Create a sandbox for a project, add an agent and run it in a few commands.

## 1. Check your computer

```sh
boxquell doctor
```

It checks KVM, libkrun, QEMU and ssh. See [[Troubleshooting and FAQ]] if something is missing.

## 2. Store your API key on the host

```sh
boxquell secret set anthropic     # asked for interactively
```

The key never enters a sandbox. See [[Secrets]].

## 3. Create a sandbox

```sh
boxquell new mybox --workspace . --with claude,python@3.13
```

The current folder appears in the sandbox at `/workspace`. The Debian system is downloaded on first use. Leave out the name (`boxquell new`) to pick everything in a form.

![The new sandbox wizard with operating system tiles](images/new-sandbox.png)

## 4. Run the agent

```sh
boxquell run mybox claude
```

Or open a shell:

```sh
boxquell shell mybox
```

## 5. Open what the agent needs

The network is closed. Watch what gets refused and allow it:

```sh
boxquell logs mybox -f --blocked
boxquell allow mybox example.com
```

In the app you get a notification with a button to allow the destination. See [[Network]].

## 6. Stop it

```sh
boxquell down mybox
```

## Other ways in

| You want | Do |
|---|---|
| The desktop app or web UI | `boxquell ui` (see [[Desktop App and Web UI]]) |
| ssh, VS Code or JetBrains | `boxquell ssh-config --install`, then `ssh boxquell-mybox` (see [[Sandboxes]]) |
| Delete the sandbox and its disk | `boxquell rm mybox` |

Next: [[Sandboxes]] | [[Network]] | [[Software]]
