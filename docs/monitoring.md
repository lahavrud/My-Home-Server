# Monitoring and alerting

The rule: a notifier that lives inside the job it reports on cannot report
its own absence. So alerting has two halves: the job says what happened, and
something outside the job notices when it says nothing.

## Uptime Kuma

- HTTP/JSON monitors for every service with an endpoint. Monitors check
  real health endpoints (`/ping`, `/health`, a JSON field), not just "port
  open".
- Push (heartbeat) monitors for every scheduled job. The job pushes `up` or
  `down` on every exit path; if no push arrives within the interval, Kuma
  alerts. A daily job gets a 26 h window, a weekly one 8 days.

| Monitor | Pushed by | Interval |
|---|---|---|
| Container backup (daily) | vzdump `job-end` hook | 26 h |
| Photo backup (daily) | `immich-backup.sh` | 26 h |
| PBS off-site backup (daily) | `pbs-config-backup.sh` | 26 h |
| Host config backup (daily) | `host-config-backup.sh` | 26 h |
| PBS verify (weekly) | `pbs-verify.sh` | 8 d |
| Restic check (weekly) | `restic-check.sh` | 8 d |
| Rolling update (weekly) | `rolling-update.sh` | 8 d |
| App update check (weekly) | `app-update-check.sh` | 8 d |
| Immich ML on GPU | `immich-gpu-check.sh` (twice daily) | 26 h |
| Storage capacity | `capacity-check.sh` (hourly) | 3 h |
| Headless worker health | Docker healthcheck relay (every 15 min) | 45 min |
| Triage digest (daily) | the triage agent | 26 h |

Details that matter:

- The GPU check runs a real inference, not `nvidia-smi`. A silent CPU
  fallback (driver mismatch, missing device nodes) leaves every HTTP endpoint
  green.
- The capacity check also fails if fewer than 3 pools are imported. "No
  pool is full" and "a pool is missing" otherwise look the same.
- The capacity threshold is 90%, on purpose. ZFS slows down past ~80%, but
  the media pool sat at 81 to 83%; an 80% threshold would be permanently red and
  train me to ignore it.
- The worker check reads the container's Docker healthcheck. A TCP check on
  `:22` would stay green with the actual process dead.
- Kuma alerts on state *transitions*, so a persistent problem pages once
  instead of every run.

Kuma was configured through the unofficial `uptime-kuma-api` library, whose
schema lagged the server. Creating push monitors needed three workarounds:
send `conditions: []` (a NOT NULL column the library never sends), pass
`notificationIDList` in dict form (the server iterates array *indexes* as IDs),
and generate the push token myself (the library sends `None`, and the server
stores a monitor with no usable URL and no error).

## Disk and pool alerts

In July 2026 I found that smartd and ZED had been mailing root, and nothing
reads root's mail. Every SMART warning and every pool state change the host
had ever raised went nowhere.

- One relay script, `homelab-telegram.sh`, serves both daemons: the body on
  stdin, the subject from `-s` (ZED) or `$SMARTD_SUBJECT` (smartd), truncated
  under Telegram's 4096-character limit. Every send, and every *dropped* send,
  is also logged to a local file and syslog.
- ZED: wired through `ZED_EMAIL_PROG`, reusing the stock notify scripts.
  `ZED_EMAIL_OPTS` must be `"-s '@SUBJECT@'"` with the inner quotes, because
  ZED `eval`s it; without them the subject arrives word-split.
- smartd: one explicit line per disk, by `/dev/disk/by-id/` path, rather
  than `DEVICESCAN`. This is the only way to exclude the known-failing,
  out-of-service disk, whose daily alerts were drowning the channel. Thresholds
  are info at 55 °C and critical at 65 °C, plus a daily short self-test at
  06:00. No long self-tests on the USB disk, which holds live data.
- Tested end to end with `-M test`, which fires one alert per disk at
  startup.

## Routing

Since October 2026, scripts don't call Telegram directly. They call
`hl_event <level> "msg"`, which appends to a JSONL event log:

| Level | Goes to |
|---|---|
| `fail`, `warn` | Telegram immediately, plus the event log |
| `ok`, `info` | the event log only; summarised in the 07:00 digest |

Success messages used to arrive one per job every night, and a missing one was
easy to overlook. Now the digest lists which expected jobs *didn't* report.
See [triage-agent.md](triage-agent.md).
