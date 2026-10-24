# Backups and verification

Four backup layers, two verification jobs, and a heartbeat monitor on every one.

## Nightly schedule

| Time | Job | What | Where |
|---|---|---|---|
| 01:30 | `host-config-backup.sh` | host `/etc`, `/etc/pve`, `/usr/local`, crontabs, plus a metadata archive | PBS group `host/` |
| 02:00 | vzdump job | all 14 containers, snapshot mode, zstd | Proxmox Backup Server |
| 02:30 | `immich-backup.sh` | photo library (ZFS snapshot → restic) | object storage, bucket 1 |
| 03:30 | `pbs-config-backup.sh` | the whole PBS datastore (ZFS snapshot → restic) | object storage, bucket 2 |
| Sat 04:00 | `pbs-verify.sh` | re-reads PBS snapshots older than 30 days | |
| Sat 06:00 | `restic-check.sh` | `restic check --read-data-subset=10%` on both repos | |
| Sun 05:00 | PBS garbage collection | actually frees pruned chunks | |

The order matters: the host config goes into PBS before the container backup,
and the off-site job runs after both, so one nightly upload carries everything.

## Design decisions

- ZFS snapshot → stable bind mount → restic. restic reads a frozen,
  consistent view, and the mount path is always the same, so restic's
  change detection stays incremental.
- Separate repos, keys and passwords for photos and for the PBS datastore.
  One leaked credential doesn't expose both. The restic passwords also live in
  a password manager off the host, since they're the only way to decrypt.
- Object storage choice: S3-compatible with no minimum storage duration,
  because restic's prune deletes and rewrites pack files and a 90-day minimum
  would bill for every rewrite.
- Retention: containers 7 daily / 4 weekly / 6 monthly; photos 14 / 8 / 12.
- Prune and GC are both required. PBS's `prune-backups` only deletes
  snapshot indexes and frees zero bytes. Garbage collection frees the chunks,
  and there was no GC schedule at all until I noticed. First GC: 39 GiB
  logical → 11.8 GiB on disk (dedup factor 3.3).
- The host config backup uses a scoped PBS API token
  (`DatastorePowerUser` on one datastore). It can prune only the groups it
  owns; I checked that pruning a container group with it fails. Its metadata
  archive captures state that isn't a file: package selections and holds, DKMS
  status, enabled units, `zpool`/`zfs` properties, routes, `iptables-save`, an
  SQLite `.backup` of the PVE cluster DB, and `sgdisk --backup` of every disk's
  partition table.

## The house script shape

Every backup, verify and update job follows the same structure, because each
rule below comes from a real failure. A simplified skeleton:

```bash
#!/bin/bash
# no set -e: every failure must reach the notify step
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
exec 9>/run/immich-backup.lock
flock -n 9 || { hl_event warn "already running"; exit 1; }

fail() { hl_event fail "immich backup: $1"; kuma_push down "$1"; exit 1; }

zfs snapshot "$DS@$SNAP"          || fail "zfs snapshot"
mount --bind "$SNAPDIR" "$SRC"    || fail "bind mount"
restic backup "$SRC"              || fail "restic backup"
kuma_push up "backup ok"
restic forget --prune ...         || hl_event warn "prune failed: retention not applied"
hl_event ok "immich backup ok"
```

- No `set -e`. Under `set -e`, a failure kills the script before the
  notify line, which turns an error into silence
  ([case study 1](case-studies/01-silent-backup-failure.md)).
- Explicit `PATH`. Root's crontab has none, so `pct`, `pvesh` and `vzdump`
  aren't found under cron even though every test through `sudo` passes. Jobs are
  tested with `env -i PATH=/usr/bin:/bin`, not through sudo.
- A failed prune is reported separately and never suppresses the success
  heartbeat. The data is safe; only retention wasn't applied.
- Guard the known failure mode up front. `zfs list pbs-backup/datastore ||
  fail "is the pbs-backup pool imported?"` is far more actionable than a raw
  `zfs` error.

## Verification

Until July 2026 nothing had ever read a backup back. PBS had no verify job, and
`restic check` had never run on either repo.

- `pbs-verify.sh` runs `verify --ignore-verified true --outdated-after 30`,
  so each snapshot is re-read about once a month. It doesn't trust the exit
  code: a verify task can exit 0 after marking individual snapshots corrupt,
  so the output is also grepped for `TASK ERROR|verify failed|corrupt|bad chunk`.
- `restic-check.sh` uses `--read-data-subset=10%`. A plain `restic check`
  only checks structure and never downloads data, so it can't detect bit rot
  at the provider. 10% a week covers the whole repo about every 10 weeks for
  ~3.6 GiB of egress, within the provider's free allowance. Each repo is
  checked in its own subshell, so credentials can't leak between them and one
  bad repo can't hide the other.
- Both are cron wrappers rather than native PBS jobs, so their reports go
  through the same alerting path as everything else. A native PBS verify job
  notifies through local mail, which nothing reads.

## Restore testing

- Photos: spot-check restore with checksum comparison against the live
  source after the first backup.
- Host config: all 8 archives restored to a temp directory and diffed
  against live. The only differences were runtime files. Modes and owners were
  preserved, and the restored cluster DB opened with every container config.
- Containers: restored for real by the rolling update's rollback path
  (`pct restore --force` from PBS, about 2 minutes for a small container).
- A full bare-metal recovery runbook exists but hasn't been rehearsed end to
  end yet.
