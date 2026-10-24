# Updates

Three layers: daily security patches, a weekly staged full-upgrade that rolls
back on failure, and app updates that only notify.

## 1. Daily security patches

`unattended-upgrades` in every container, restricted to the Debian-Security
origin only. Debian's stock config also pulls normal stable updates, so each
container has a drop-in that uses `#clear` to replace the origin list. No
automatic reboots. The host is not on unattended upgrades: kernel and PVE
upgrades are manual, because of the out-of-tree NVIDIA module.

## 2. Weekly rolling update with rollback

`rolling-update.sh` runs Tuesday mornings, after the backup chain and when
nobody is streaming. For each container:

```text
restore point → apt-get full-upgrade → pct reboot → health check
                                                      │
                                     healthy ─────────┴───────── unhealthy
                                        │                           │
                                     next CT              rollback + alert
```

Waves. Low-risk services first, then everything not listed (new
containers land here automatically, because the list comes from `pct list`),
then the critical path last: DNS, then the reverse proxy / standby subnet
router. If anything in an earlier wave failed, the last wave is held back.

Health checks hit each service's real endpoint (`/ping`, `/health`, a DNS
query against Pi-hole, a CUDA-provider import check for Immich). They also
require that no systemd unit newly failed compared with before the
upgrade. Failures that were already there are tolerated.

Two kinds of restore point, because Proxmox refuses `pct snapshot` on a
container with a bind mount:

| Container | Restore point | Rollback | Time |
|---|---|---|---|
| no bind mounts | LVM-thin snapshot | `pct rollback --start` | seconds |
| bind-mounted data (media, photos) | fresh vzdump to PBS | `pct restore --force` | ~2 min |

Bind-mounted data is in neither, by design: rolling back a package upgrade
should never roll back user data.

Guards: waits up to 60 minutes for any backup or verify job to finish;
refuses to snapshot above 85% thin-pool usage; shares a `flock` with the
manual app updater.

Tested for real. `FORCE_FAIL=<id>` upgrades a container and then treats it
as unhealthy. Both rollback paths (PBS restore and snapshot rollback) were
exercised this way before the first scheduled run.

Pinned packages: Jellyfin's packages are held, because media server
upgrades are deliberate. A kernel package pulled into a container is held too:
it's useless in an LXC and would fail every run.

## 3. App updates: notify only

`app-update-check.sh` compares installed and latest versions for each app,
using the right source for each: GitHub tags, the apt candidate of a held
package, or the app's own update API. Results show up in the daily digest.

Applying one is a single command, `app-update.sh <name>`. It takes a restore
point, runs the app's update, runs the health check, and rolls back on failure.
For Immich it also re-applies the CUDA setup and rolls back if a model can't
load on the GPU (see [case study 4](case-studies/04-immich-ml-cuda.md)),
because every Immich update rebuilds its Python environment without CUDA.

## Lesson: never hardcode the container list

The original update and report scripts each carried a hardcoded list of 12
containers. One added later was never put in either list, so it was never
patched for its entire existence. Its absence from the monthly report looked
like nothing, not like an error. The first run after switching to `pct list`
found it at 74 upgradable packages, 17 of them security, about three times any
other container. Scripts now also report a stopped container as `SKIPPED`
rather than "0 upgradable", which reads as healthy.
