# A USB disk dropout that suspended both ZFS pools

October 15 to 16, 2026.

## Symptom

I was abroad and an episode wouldn't play, just a spinner. On the host, the
load average was around 31, almost entirely processes stuck in D state,
including two ffmpeg probes that had been hung for 14 hours.

## What happened

The 5 TB USB disk that holds both data pools had dropped off the bus the
evening before and come back under a new device name (`sdd` became `sde`).
Both pools were SUSPENDED.

- `zpool clear immich` worked.
- `zpool clear jellyfin` failed with an I/O error. ZFS couldn't reach the
  device it had open.
- I tried `zpool reopen jellyfin` next, twice. That was the mistake. It went
  into D state holding the pool lock, so every later `zpool` command hung as
  well, and the only way out was a reboot.

The shutdown hung for about 13 minutes on containers using the suspended pool.
After the reboot the disk came back on USB 3, all pools were ONLINE, and the
media pool had no errors.

## What I do now

- If `zpool clear` returns an I/O error, go straight to a reboot. Don't try
  `reopen` on a suspended pool.
- Read pool state without taking the lock: `cat /proc/spl/kstat/zfs/<pool>/state`.
  `zpool status` blocks while a `reopen` is stuck.
- Run `zpool status -x` after any recovery. `zpool clear` works on one pool at
  a time, and in an earlier dropout I fixed one pool and left the other
  suspended.
- Errors in `<metadata>:<0x0>` on both pools at once, with all counters at 0,
  are leftover in-flight writes, not corruption. Two pools don't lose the same
  objects by coincidence. A scrub clears them.
- After a re-plug, check the USB speed in `dmesg`. `high-speed` means USB 2,
  which caps the disk at about 35 MB/s. It has silently landed on a USB 2 port
  before.
- Pools reference the disk by `/dev/disk/by-id/`, so the name change doesn't
  matter to ZFS. Grepping `dmesg` for the old name shows nothing, though, which
  looks like the disk never came back.

## The real fix

The disk is a single point of failure for both pools, and USB bus resets are a
known cause of ZFS suspensions. The plan is an internal SATA drive for the
pools, with the USB disk kept as a backup target. Until then, photos are
covered by the off-site backups and the media library is replaceable.

A side lesson from the same day: I lost about 30 minutes to SSH timeouts that
had nothing to do with the server. A VPN on my laptop had taken the route.
