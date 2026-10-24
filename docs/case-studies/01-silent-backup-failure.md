# 31 days of backups that never ran, and no alert

June 22 to July 22, 2026.

## What happened

The nightly container backup job had a hook script configured as a Proxmox
storage volume ID (`local:snippets/pbs-backup-notify.sh`). The hook was what
sent the Telegram message at the end of the job.

Proxmox's `run_hook_script` does a plain `-f $script` test on that string. It
never resolves volume IDs, so the test failed and the job aborted at
`job-init`, before touching a single container. It did that every night for a
month.

Because the broken piece was the notifier itself, nothing was ever sent. A
quiet night looked exactly like a healthy one.

I found it by accident: `pvesm list homelab-pbs` showed every container with
exactly one backup, all from June 21.

`pvesm path local:snippets/...` resolved fine, which made the config look
correct. vzdump just never calls it.

## The second one, found the same day

The photo backup kept working, but its prune had been failing for the same 31
days. A stale restic lock from a process on a host that had since rebooted
twice made `restic forget --prune` fail. The prune ran inside the success
branch of a `set -e` script, so the script died before it sent "backup OK".

So the nightly OK messages just stopped. Again, no message looked the same as
everything being fine. Retention was never applied: there were 32 snapshots
where the policy allows 18.

## Fixes

- Hook path changed to an absolute path.
- `restic unlock`, and the script rewritten without `set -e`. Every step now
  has its own `|| fail "reason"`, and a prune failure is reported separately
  from the backup result.
- An Uptime Kuma push monitor on each job. If no heartbeat arrives within
  26 hours, Kuma alerts, whatever state the job itself is in.

## What changed afterwards

This became the template for every scheduled job on the host: no `set -e`,
`flock`, explicit `PATH`, and both a message and a heartbeat on every exit
path. It also started an audit for other alerts that weren't connected to
anything. That's how I found that smartd and ZED had been mailing root, which
nobody reads (see [monitoring](../monitoring.md)).

The lesson I keep coming back to: a notifier that lives inside the job can't
tell you the job didn't run.
