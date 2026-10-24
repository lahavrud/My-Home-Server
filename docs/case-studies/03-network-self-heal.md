# Making the lab survive a move to a network nobody had seen

Built in July 2026, used in September 2026.

## The problem

The lab was moving from an apartment to a house. I'd be abroad, the ISP router
at the new place couldn't be configured, and the person plugging things in
wasn't technical. If the server came up and couldn't reach the internet, both
of my ways in (Tailscale and the Cloudflare tunnel) would be gone, with no way
to fix it remotely.

The old router was hardcoded in five separate places: the bridge's static IP
and gateway, the host's `resolv.conf`, every container's `resolv.conf`, the
default routes of the two dual-homed containers, and Pi-hole's upstream list.
On a different router, all five break at once.

## What I built

First I removed the router from everything that didn't need it. DNS points at
public resolvers on the host and at Pi-hole for the containers. The dual-homed
containers route through the host. A dhclient hook stops DHCP from rewriting
`resolv.conf`.

Then `lan-autoconfig.sh`, run by a systemd timer 90 seconds after boot and every
5 minutes after that:

- If the internet is reachable, it exits. On the original network the static
  config keeps winning.
- If there's no carrier, it's a cable or port problem. It alerts and stops,
  because no software can fix that.
- If the static gateway answers but there's no internet, the router's WAN is
  down. It alerts and deliberately changes nothing.
- If the static gateway is gone, it assumes a new network and falls back to
  DHCP. Then it fixes the default route, re-applies NAT, checks the internet
  again and sends me the new address.

It only changes runtime state and never edits `/etc/network/interfaces`. It
works things out again on every boot. Saving a guess about a network nobody has
seen is how you end up permanently wrong instead of wrong for five minutes.

## The interesting edge case

A lot of consumer ISP routers hand out
10.0.0.0/24, the same range as my internal bridge. Two identical connected /24s
on two bridges means traffic goes wherever the kernel decides.

The fix is to give the uplink a /32 address plus a /32 host route to the
gateway. Longest-prefix match sends only gateway traffic out the uplink, and
every other 10.0.0.x still goes to the containers. The cost is that the host
can't reach other devices on the house LAN. That's fine, since it only needs the
internet.

The one case it can't fix, a router that is itself at 10.0.0.1, is detected,
and the alert includes the actual fix (change the router's LAN subnet). Handling
it automatically would mean renumbering every container.

## Testing it for real

The script has `--dry-run` and `--simulate-fail` modes. Neither found the bug
that mattered. A real failover test (delete the default route, point the script
at a gateway that doesn't exist, with a rollback timer scheduled first, run
detached because the SSH session dies) showed that `dhclient -timeout 25` is
rejected by this host's dhclient build. It exited 1 immediately, which in the
logs looked exactly like "this network has no DHCP server". On move day the
whole recovery path would have silently done nothing.

After switching to `timeout 30 dhclient -1`, the real test recovered in
7 seconds.

## Move day

The lab went offline when someone at the house unplugged its ethernet cable to
use it for a WiFi repeater. Getting it back took four hours, mostly because of
problems unrelated to the network design. Two lessons from that day:

- A known-good cable only proves the segment you tested. The repeater "worked
  on the same cable" but had only ever tested the short cable on the router
  side.
- An unplugged cable and a power cut look the same from outside. Both
  Tailscale nodes dropping within 3 seconds doesn't mean the power went out.
