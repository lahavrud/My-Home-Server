# Triage agent

An LLM agent (Claude Code, headless) in its own unprivileged container. It
writes one daily digest and investigates failures, using only a fixed menu of
read-only commands on the host.

## Why

Every job used to send its own Telegram message. A healthy night meant a
handful of "OK" messages, so a *missing* one went unnoticed. A failure arrived
as a one-line alert, and diagnosing it from a phone abroad meant SSH and
reading logs on a small screen.

## Design

```text
host jobs ── hl_event ──▶ events.jsonl ──┐
                                         │  read-only, forced command
Uptime Kuma /metrics ────────────────────┼──────────────▶ triage container
                                         │                 (cron, every 10 min)
                 fail/warn ──▶ Telegram  │                       │
                 (direct, never via the agent)                   ▼
                                               07:00 digest + investigations ──▶ Telegram
```

The agent is never on the alert path. Failures and warnings go to Telegram
directly from the job. If the agent dies, I lose the digest and the diagnoses,
never an alert, and a heartbeat monitor pages me if the digest stops.

## Least privilege

- On the host, the agent's key works only from the agent container's IP
  and is forced to a dispatcher script:
  `sudo -n /usr/local/sbin/homelab-triage-cmd "$SSH_ORIGINAL_COMMAND"`. The
  dispatcher is a fixed menu of read-only commands (`events`, `status`,
  `failed`, `zpool`, `smart`, `gpu`, `tasks`, `log`, `journal`, `ct`, ...).
  Arguments are validated and never `eval`'d, and output is capped at 200 KB.
  The only write is `send`, which forwards stdin to Telegram.
- In the container, the agent runs in a no-prompt mode whose only allowed
  tool is that one wrapper (`hl *`) plus reads in its own working directory.
  Its SSH keys and config directories are explicitly denied to it.
- Knowledge: it gets a read-only copy of the ops docs and the host config
  mirror, so its diagnoses use the same runbooks I do. A deploy script
  refreshes that copy.

## Cost and control

- The 10-minute tick is plain bash. It calls the model only when there's a new
  event or the digest is due.
- Investigations are capped at 6 a day; the digest uses a cheaper model.
- Anything that changes state is out of scope. The agent tells me what it
  found, and I decide what to run.

## First result

Its first run found the same cron `PATH` bug in four jobs: root's crontab has
no `PATH`, so `pct` wasn't found. One health monitor had been permanently DOWN
while the service was fine, and the monthly update report hadn't been produced
for three months.
