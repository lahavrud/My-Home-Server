# Host config in git

Every hand-managed file on the Proxmox host (scripts, systemd units, cron,
`/etc/pve` job and container configs, network, sshd drop-ins, smartd/ZED, apt
config) is mirrored into a private git repo at the same path. `host/usr/local/sbin/x.sh`
is `/usr/local/sbin/x.sh`.

## Why

Host scripts used to be deployed by copying a whole file onto the host. Twice
in two days, two sessions working on the host at the same time each deployed
their own stale copy of the same script and reverted the other's change, once
mid-update. Nothing detected it. There was also no history: "what did this
script look like before?" had no answer.

## Workflow

```bash
bin/pull-host                    # refresh the mirror from the live host
git commit -am "chore(host): sync from live"   # if anything drifted
$EDITOR host/usr/local/sbin/foo.sh
bin/push-host host/usr/local/sbin/foo.sh       # guarded deploy
git commit -am "fix(backup): ..."
```

`push-host` refuses if the live file changed since the last pull. A
`MANIFEST` records each file's sha256, mode and owner at pull time, and the
push compares against the live file first. It checks every file before
deploying any, so a refusal deploys nothing. It runs `bash -n` on scripts,
installs with the recorded mode and owner, then re-pulls.

## Two identities, on purpose

- Reads use a dedicated sync account whose key is pinned in
  `authorized_keys` with `restrict,command="sudo -n /usr/local/sbin/homelab-export"`.
  No shell, no pty, no forwarding, and its only sudo right is that one command
  with no arguments. The exporter has an allowlist of paths and never exports
  `*.env`, `/etc/pve/priv`, the tunnel credentials or backup files.
- Writes use my own account with interactive sudo and a
  passphrase-protected key.

So the low-friction path can only read, and anything that changes the host
needs me.

## Guardrails in the repo

- A pre-commit hook blocks secrets: tokens, private keys, env files.
- Pushes to the host are deliberate and per-file, never a sync of the whole tree.
- The repo itself stays private. This public repo is a separate, scrubbed copy.
