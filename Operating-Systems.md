# Operating Systems

A sandbox runs Debian by default. Ubuntu, Alpine, Arch Linux and AlmaLinux are on offer too.

![The new sandbox wizard with operating system tiles](images/new-sandbox.png)

```sh
boxquell os ls                 # what there is, and whether its image is built
boxquell new mybox --os ubuntu # downloads the system on first use
```

## Systems

| Id | System | Recipes that fit | Backends |
|---|---|---|---|
| `debian` | Debian 13 (default) | all official recipes | krun, qemu |
| `debian-12` | Debian 12 | all official recipes | krun, qemu |
| `ubuntu` | Ubuntu 24.04 | agents, Node.js, Python, Go, Rust and most tools | krun |
| `ubuntu-22-04` | Ubuntu 22.04 | agents, Node.js, Python, Go, Rust and most tools | krun |
| `ubuntu-26-04` | Ubuntu 26.04 LTS | agents, Node.js, Python, Go, Rust and most tools | krun |
| `alpine` | Alpine 3 | none yet | krun |
| `arch` | Arch Linux (x86_64 only) | none yet | krun |
| `alma` | AlmaLinux 9 | none yet | krun |
| `alma-10` | AlmaLinux 10 | none yet | krun |
| `alma-8` | AlmaLinux 8 | none yet | krun |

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
