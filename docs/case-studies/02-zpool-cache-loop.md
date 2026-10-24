# The ZFS import fallback that became the only import path

July 2026.

## Symptom

After a reboot on July 19, the backup pool (`pbs-backup`) didn't import. The
Proxmox Backup Server datastore lives on it, so three nights of off-site
backups failed. The two data pools happened to have been imported by hand
earlier, which hid the problem.

## Cause, part one

`/etc/zfs/zpool.cache` had been truncated to 0 bytes.
`zfs-import-cache.service` has `ConditionFileNotEmpty` on that file, so it
skipped, and nothing imported the pool.

First fix: set `cachefile=/etc/zfs/zpool.cache` on all three pools, and enable
`zfs-import-scan.service` as a fallback. Its condition is the opposite one
(`ConditionFileNotEmpty=!`), so the two units can never both run.

## Cause, part two

It came back on the next reboot, July 28, and this time everything still
imported, so nothing looked wrong from outside. The only clue was that
`zfs-import-cache` said skipped and `zfs-import-scan` said active.

It turned out to be a loop:

1. `zfs-import-scan` imports with `-o cachefile=none`.
2. So the cache file stays empty.
3. So `zfs-import-cache` skips again next boot.
4. So scan does the import again, and back to step 1.

The fallback had quietly become the only import path, and nobody knew it was
carrying the load.

## Fix

A small oneshot, `zpool-cache-refresh.service`, ordered
`After=zfs-import.target`. It re-runs `zpool set cachefile=` on every imported
pool after each boot. It's idempotent and logs what it did.

The capacity check also fails now if fewer than three pools are imported, so a
missing pool pages instead of looking like "no pool is full".

## Takeaway

A fallback that works is easy to never think about again. I now check which
path actually ran, not just whether the end state looks right.
