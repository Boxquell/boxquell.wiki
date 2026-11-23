# Troubleshooting and FAQ

Start with `boxquell doctor`. It checks that this host can run sandboxes: KVM, libkrun, QEMU and ssh.

## Troubleshooting

| Problem | What to do |
|---|---|
| `doctor` reports no KVM | Linux: check that `/dev/kvm` exists and that you can read and write it. Join the `kvm` group, then log out and in. If `/dev/kvm` is missing, enable virtualization in the firmware (BIOS/UEFI). |
| libkrun or QEMU missing | Install libkrun and libkrunfw, or `qemu-system-x86_64`. The installer shows the commands (see [[Installation]]); `--deps` runs them. |
| No ssh client | Install an OpenSSH client. |
| The agent cannot reach its API or a download fails | The network is closed by default. Run `boxquell logs mybox -f --blocked`, then `boxquell allow mybox <host>`. See [[Network]]. |
| `git push` over SSH is refused | Allow the port: `boxquell allow mybox github.com:22`, and share a key ([[SSH Keys for Git]]). |
| A recipe install fails | A host it contacts is blocked. Check `boxquell logs <sandbox> --blocked`. |
| Agent says it has no credential | Boxquell warns about this. Set one with `boxquell secret set` ([[Secrets]]). |
| A container in the sandbox has no network | Use `--network host` (`network_mode: host` in Compose). |
| A QUIC or UDP client fails | UDP other than DNS is refused; clients fall back to TCP. |
| A recipe is not in the list | `boxquell repo update`, and check the recipe supports the sandbox's system ([[Operating Systems]]). |
| Changes to CPUs or memory have no effect | They apply from the next start. |

## FAQ

**Which platforms work?** Linux (x86_64, KVM) is built and tested. macOS and Windows are built by CI, but nobody has run a sandbox there yet.

**Do I need an account?** No. There is no cloud service.

**Do my API keys enter the sandbox?** No. The sandbox holds a placeholder. See [[Secrets]].

**Can an agent read my other files?** Only folders you share. See [[Sandboxes]].

**Can an agent reach my LAN?** Not without a rule naming the address. See [[Network]].

**Do I need Docker?** Not to get started: ready-made system images are downloaded. Docker is needed to build an image yourself and to build from source.

**How do I stop everything?** `boxquell lockdown on` cuts the network of every sandbox. `boxquell daemon --stop` stops the daemon and all sandboxes.

**Where do I report a security problem?** See [[Security Model]].

**Where do I report a bug?** In the [issue tracker](https://github.com/Boxquell/boxquell/issues).

Next: [[Security Model]] | [[Command Reference]]
