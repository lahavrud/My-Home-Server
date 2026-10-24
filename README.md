# Homelab

A single-host Proxmox VE homelab that serves photos and media to my family, runs
unattended while I'm abroad, and is built around one idea: things here fail
quietly, so every safety mechanism has to prove it works.

It started in January 2026 as Docker Compose on a 2 GB laptop
([v1 write-up](docs/v1-familycloud.md)) and is now 14 unprivileged LXC
containers on ZFS, with GPU-accelerated transcoding and ML, off-site encrypted
backups that are verified weekly, staged OS updates with automatic rollback, and
an alerting path that detects jobs that *didn't run*, not just jobs that failed.

## At a glance

| | |
|---|---|
| Hypervisor | Proxmox VE 9 (kernel 7.0), 14 unprivileged LXC containers, all Debian |
| Hardware | Intel i7-8700, NVIDIA GTX 1050 Ti (shared by two containers), 4 disks |
| Storage | LVM-thin on SSD for container disks; ZFS pools for photos, media and backups |
| Access | Cloudflare Tunnel for public apps (no open ports); Tailscale with a primary and standby subnet router for admin |
| Backups | Proxmox Backup Server nightly → restic → S3-compatible object storage, verified weekly |
| Monitoring | Uptime Kuma (HTTP + 12 push/heartbeat monitors), smartd and ZED wired to Telegram |
| Updates | Daily security patches; weekly staged full-upgrade in waves with health checks and rollback |
| Ops | Host config mirrored into git with drift-guarded deploys; an LLM triage agent with read-only access writes a daily digest |

## Architecture

```mermaid
graph TD
    subgraph Internet
        U[Family devices / TV apps]
        CF[Cloudflare edge]
        TS[Tailscale tailnet]
        S3[(Object storage<br/>restic repos)]
    end

    subgraph Host [Proxmox host]
        CFD[cloudflared]
        TSD[tailscaled<br/>primary subnet router]
        NAT[NAT + lan-autoconfig]
        PBS[Proxmox Backup Server]
        JOBS[cron jobs:<br/>backup, verify, update, health]

        subgraph vmbr1 [Internal bridge 10.0.0.0/24]
            JF[Jellyfin<br/>NVENC]
            IM[Immich<br/>CUDA ML]
            RP[Reverse proxy<br/>standby subnet router]
            DNS[Pi-hole DNS]
            KUMA[Uptime Kuma]
            AG[Triage agent]
            OTHER[media management CTs]
        end
    end

    subgraph Disks
        SSD[SSD: LVM-thin<br/>container disks]
        HDD[HDD: ZFS pbs-backup]
        USB[USB 5 TB: ZFS immich + jellyfin]
    end

    U --> CF --> CFD --> JF & IM
    TS --> TSD --> vmbr1
    TS -.failover.-> RP
    vmbr1 --> NAT --> Internet
    JF & IM --- USB
    PBS --- HDD
    PBS -- nightly --> S3
    IM -- restic nightly --> S3
    JOBS -- heartbeats --> KUMA
    AG -- read-only menu --> JOBS
```

Details: [docs/architecture.md](docs/architecture.md).

## What's interesting here

- [Backups that are actually verified](docs/backups.md). Four layers, each
  with a heartbeat monitor, plus weekly verification that re-hashes 10% of the
  off-site repos so the whole set is re-read about every 10 weeks.
- [Alerting that notices silence](docs/monitoring.md). Every scheduled job
  pushes a heartbeat on every exit path, so a job that never ran pages me the
  same way a failed one does.
- [Rolling updates with rollback](docs/updates.md). Containers upgrade in
  waves with a restore point and real health checks per service. Both rollback
  paths have been tested for real.
- [Host config in git](docs/host-mirror.md). Host scripts are pulled into a
  repo and deployed with a guard that refuses if the live file changed since the
  last pull.
- [A read-only triage agent](docs/triage-agent.md). It turns a stream of
  "OK" messages into one daily digest and investigates failures. It can only run
  a fixed, validated menu of read-only commands.
- [Security hardening](docs/security.md) after a full audit: key-only SSH,
  TFA, a default-deny tailnet policy with tests.

## Case studies

Most of these were found because a "working" safety mechanism turned out to be
silently broken. Each write-up covers the symptom, root cause, fix, and what
changed afterwards.

1. [31 days of backups that never ran, and no alert](docs/case-studies/01-silent-backup-failure.md)
2. [The ZFS import fallback that became the only import path](docs/case-studies/02-zpool-cache-loop.md)
3. [Making the lab survive a move to a network nobody had seen](docs/case-studies/03-network-self-heal.md)
4. [Five months of Immich ML on the wrong execution provider](docs/case-studies/04-immich-ml-cuda.md)
5. [A USB disk dropout that suspended both ZFS pools](docs/case-studies/05-usb-disk-dropout.md)

## Timeline

| When | Milestone |
|---|---|
| Jan 2026 | v1: Immich + Plex in Docker Compose on a 2 GB laptop |
| Spring 2026 | Rebuilt on Proxmox VE: LXC per service, ZFS, NVIDIA GPU shared by Jellyfin and Immich |
| Jun 2026 | Off-site restic backups for photos; Proxmox Backup Server for containers; NAT persisted after a reboot wiped it |
| Jul 2026 | Audit of silent failures: backup verification, smartd/ZED alerting, heartbeat monitors, capacity checks |
| Jul 2026 | Network self-heal and boot ordering built ahead of a move |
| Sep 2026 | Moved the lab to a new house remotely, with a non-technical helper on site; NVIDIA driver rebuilt for kernel 7.0; Immich ML moved to CUDA |
| Oct 2026 | Security audit and hardening; rolling updates with rollback; host config backup and restore test; host config mirrored into git; triage agent and daily digest |

## Repository layout

```text
README.md                 this file
docs/architecture.md      network, storage, GPU
docs/backups.md           backup layers and verification
docs/monitoring.md        heartbeats, disk/pool alerts, capacity
docs/updates.md           unattended patches and rolling updates
docs/host-mirror.md       host config in git, guarded deploys
docs/triage-agent.md      daily digest and failure investigation
docs/security.md          audit findings and hardening
docs/case-studies/        incident write-ups
docs/v1-familycloud.md    the original laptop setup
```

This is a public, cleaned-up version of my private operations repo. Hostnames,
addresses, domains and credentials are left out on purpose.
