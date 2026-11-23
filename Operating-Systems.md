# Operating Systems

A sandbox runs Debian by default. Ubuntu, Alpine, Arch Linux and AlmaLinux are on offer too.

![The new sandbox wizard with operating system tiles](images/new-sandbox.png)

```sh
boxquell os ls                 # what there is, and whether its image is built
boxquell new mybox --os ubuntu # downloads the system on first use
```

## Systems

| Id | System | Group | Version | What it is |
|---|---|---|---|---|
| `debian` | Debian 13 | debian | 13 | Debian stable. The default; every official recipe is written for it. |
| `debian-12` | Debian 12 | debian | 12 | Debian oldstable (bookworm). Brings its own kernel, so it also runs on the qemu backend. |
| `alma-10` | AlmaLinux 10 | alma | 10 | Free rebuild of Red Hat Enterprise Linux (RPM, dnf). libkrun backend only. |
| `alma` | AlmaLinux 9 | alma | 9 | Free rebuild of Red Hat Enterprise Linux (RPM, dnf). libkrun backend only. |
| `alma-8` | AlmaLinux 8 | alma | 8 | Free rebuild of Red Hat Enterprise Linux (RPM, dnf). libkrun backend only. |
| `alpine` | Alpine 3 | alpine | 3 | Small and quick to build. No official recipes yet; libkrun backend only. |
| `arch` | Arch Linux | arch | rolling | Rolling release, always the newest packages. x86_64 only (Arch has no official ARM64 image); libkrun backend only. |
| `ubuntu-26-04` | Ubuntu 26.04 LTS | ubuntu | 26.04 | Ubuntu 26.04 LTS. Agents, Node.js, Python, Go, Rust and most tools work; libkrun backend only. |
| `ubuntu` | Ubuntu 24.04 | ubuntu | 24.04 | Ubuntu LTS. Agents, Node.js, Python, Go, Rust and most tools work; libkrun backend only. |
| `ubuntu-22-04` | Ubuntu 22.04 | ubuntu | 22.04 | Ubuntu 22.04 LTS. Agents, Node.js, Python, Go, Rust and most tools work; libkrun backend only. |

Every version of a system is its own definition with its own id. Definitions that share a `group` appear as one system with a version chooser in the wizard.

The official definitions live in [boxquell-os](https://github.com/Boxquell/boxquell-os), which also publishes ready-made disk images for x86_64 and ARM64 (Arch has no official ARM64 image). Boxquell downloads them and checks them against their checksums, so Docker is not needed.

## Backends

Only systems that bring their own kernel (Debian) run on the `qemu` backend. The others use the kernel libkrun brings. The `qemu` backend does not share folders yet.

## Getting an image

```sh
boxquell os install ubuntu     # download the ready-made image, or build it here if there is none
boxquell os pull ubuntu        # download the ready-made image of an official system
boxquell os build ubuntu       # build it on this computer; needs Docker, takes a few minutes
boxquell os build ubuntu --size 4   # image size in GiB (default 4)
```

A sandbox grows its copy to its own disk size.

> [!NOTE]
> Recipes say which systems they support. Most target Debian. Ubuntu runs those marked for it; Alpine, Arch and AlmaLinux have none yet. Which of those you can run on macOS or Windows is untested, as sandboxes have not been run there.

Next: [[Writing OS Definitions]] | [[Software]] | [[Sandboxes]]
