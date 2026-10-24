# Security

In October 2026 I did a read-only audit of the host, all 14 containers and the
public endpoints, then worked through the findings. I found no sign of
compromise. The home IP answered on none of 21 common ports tested from
outside, and every login on record came from my own devices.

## What was wrong and what changed

| Finding | Fix |
|---|---|
| One shared password was root on the host and most containers, plus two app logins. Host SSH allowed root and passwords. No TFA. | TFA on the Proxmox UI. Host SSH is key-only through a drop-in in `sshd_config.d/`. Root is locked in every container. Every service got its own password. |
| Proxmox Backup Server has its own TFA store, separate from PVE's, so its web shell bypassed the new TFA. | TOTP and recovery keys added there too. |
| No host firewall. The PVE and PBS UIs listened on every interface, including the home WiFi. | PVE firewall on with input policy DROP. A management ipset (lab subnet + tailnet) is the only source allowed to reach SSH and the UIs. |
| The tailnet had the default allow-all policy and an extra machine that was a full member. | Machine removed. The policy is now a single grant from my devices to the tagged lab nodes and the lab subnet, and it includes tests, so a policy change that breaks access won't save. |
| The tunnel token was in a world-readable systemd unit. | Moved to a root-only `EnvironmentFile`. |
| Pi-hole admin had no password, on a host reachable from the house WiFi. | Password set. |
| The host had pending security updates and no unattended upgrades. `apt update` was failing on enterprise repos. | Repos fixed, Debian-Security unattended upgrades enabled. Kernel and PVE stay manual. |
| `rpcbind` listening with no NFS in use. | Stopped and masked. |
| Several apps a few versions behind, one with a relevant CVE. | Updated through the guarded updater. The weekly version check keeps them current. |

## Decisions I made on purpose

- I left Cloudflare Access off the public apps. The native TV and mobile apps
  can't get through it. The apps sit behind their own login and stay current.
- No fail2ban. The firewall only lets SSH in from the management ipset, which
  is exactly what fail2ban would have to whitelist, so it could never ban
  anything. sshd's `PerSourcePenalties` already throttles failed attempts.
- Every container is unprivileged.

## Habits that came out of it

- Before any firewall change, schedule the rollback first:
  `systemd-run --on-active=5min pvesh set /cluster/firewall/options --enable 0`,
  then cancel the timer once access is confirmed.
- sshd settings go in `/etc/ssh/sshd_config.d/`, never `ssh_config`. That's
  the client file, and I edited it by mistake once.
- Secrets live in root-only env files on the host and are never mirrored into
  git. A pre-commit hook enforces this.
- Root on the host is never shared with automation. When a long task needs it,
  I open a short passwordless sudo window with a revoke timer.
