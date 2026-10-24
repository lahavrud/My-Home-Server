# Architecture

## Host

| Component | Detail |
|---|---|
| CPU | Intel i7-8700 (6C/12T) |
| GPU | NVIDIA GTX 1050 Ti (Pascal, 4 GB), shared by two containers |
| Hypervisor | Proxmox VE 9, kernel 7.0, legacy BIOS |
| Guests | 14 unprivileged LXC containers, all Debian |

One container per service: reverse proxy, DNS (Pi-hole), Uptime Kuma, Jellyfin,
Immich, a media request frontend, several media-management services, and a
container for the triage agent. The Proxmox host runs only infrastructure:
cloudflared, tailscaled, Proxmox Backup Server, NAT, and the scheduled jobs.

## Network

Two bridges:

| Bridge | Subnet | Purpose |
|---|---|---|
| `vmbr0` | home LAN (DHCP-managed router) | uplink |
| `vmbr1` | 10.0.0.0/24 | internal services; the host is the NAT gateway |

Almost every container lives only on `vmbr1`. Two are dual-homed (DNS and the
reverse proxy) so the home LAN can reach them, but both still default-route
through the host. Earlier they routed straight out through the home router,
which tied the remote-access path to one specific router IP.

Public access goes through a Cloudflare Tunnel running on the host.
There are no inbound ports on the home router; an external scan of 21 common
ports found nothing open. Ingress rules live in Cloudflare Zero Trust, and the
tunnel token is in a root-only env file rather than the systemd unit.

Admin access goes through Tailscale. The host is the primary subnet
router for 10.0.0.0/24 and the reverse-proxy container is the HA standby, so
losing either one doesn't lock me out. Both run with `--accept-dns=false`,
because MagicDNS taking over `resolv.conf` would make certificate renewals
depend on tailscaled, the thing you'd be trying to fix.

NAT is a single MASQUERADE rule for 10.0.0.0/24, persisted by a systemd
oneshot. It used to exist only in memory, and a reboot once silently removed
internet access for every container.

DNS never references the router. The host uses public resolvers (it must
not depend on a container being up), containers use Pi-hole on the internal
bridge with a public fallback, and a dhclient hook stops a DHCP fallback from
quietly reintroducing the router's DNS.

Boot ordering is explicit: reverse proxy (access path) → DNS → everything
else in VMID order.

Self-healing uplink: see
[case study 3](case-studies/03-network-self-heal.md). A timer probes the
internet every 5 minutes and, if the static gateway is gone, falls back to DHCP
without persisting anything.

## Storage

| Disk | Bus | Holds |
|---|---|---|
| 224 GB SSD | SATA | LVM-thin: host root and all container root disks |
| 1 TB HDD | SATA | ZFS `pbs-backup` → Proxmox Backup Server datastore |
| 500 GB HDD | SATA | out of service (failing SMART, excluded from monitoring) |
| 5 TB HDD | USB | ZFS `immich` (photos) + ZFS `jellyfin` (media library) |

Design notes and known trade-offs:

- The USB disk is the main accepted risk. It carries both data pools with
  no redundancy, and USB bus resets are the classic cause of ZFS suspension (it
  has happened; see [case study 5](case-studies/05-usb-disk-dropout.md)).
  Photos are covered by off-site backups; the media library is replaceable and
  deliberately not backed up.
- Pools reference disks by `/dev/disk/by-id/`. The kernel name changes after
  a re-plug (`sdd` → `sde`), so nothing depends on it.
- Both pools share one spindle, so a scrub on one pool while the other is
  busy collapses throughput to ~3 MB/s. Scrubs are monthly and scheduled for
  quiet hours.
- Capacity: the original partitioning gave the photo pool 3 TiB (under 1%
  used) and the media pool 1.5 TiB. A reclaim plan (`zfs send` the photo pool
  aside, shrink its partition, add the freed space as a second vdev on the
  media pool) is written up but on hold, because it rewrites the partition
  table of the disk holding live data.
- `zpool.cache` is refreshed after every boot. See
  [case study 2](case-studies/02-zpool-cache-loop.md).

## GPU

One GTX 1050 Ti is passed through to two unprivileged containers:

- Jellyfin: NVENC encode plus NVDEC decode (H.264, HEVC incl. 10-bit, VP9,
  VC-1). Every transcode runs `-hwaccel cuda` end to end.
- Immich: face detection, CLIP smart search on CUDA (~24 ms per detection).

What it took on a 2016-era card and a 2026 kernel:

- The driver comes from NVIDIA's `.run` installer, built with DKMS. No
  Debian package builds against kernel 7.0, and the R580 branch is the last
  that supports Pascal. `proxmox-default-headers` makes a new kernel pull its
  headers so DKMS builds the module automatically, and I check `dkms status`
  before every reboot after a kernel update.
- The container userspace matches the host module exactly, installed from
  the same `.run` with `--no-kernel-module`.
- Device nodes are created before guests start. `/dev/nvidia*` don't
  exist until something touches the GPU, and a container with `devN` entries
  then refuses to start. A oneshot ordered `Before=pve-guests.service` creates
  them.
- The CUDA stack is pinned to the last Pascal-capable versions: cuDNN
  9.10.2 (9.11 dropped pre-Turing), CUDA 12 wheels (CUDA 13 dropped Pascal).
  See [case study 4](case-studies/04-immich-ml-cuda.md).
- Hard ceiling: NVIDIA's R580 Pascal security updates end in October 2028.
