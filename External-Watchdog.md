# External watchdog

Every other program in this project runs **on** the streamer and assumes the streamer is alive.
`bin/yt_watchdog.py` is the one exception: it runs on a separate, always-on host, watches the
channel from outside, and **emails a human when the channel goes dark**. It is the only component
in the project allowed to notify anyone.

The design detail lives beside the code in the repository:
[`docs/watchdog.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/watchdog.md).
This page is the operator's view of it.

---

## Why it exists

On **2026-09-18** the streamer `ternak-macbook` dropped off the network at `10:19:54Z`, 5 h 14 m
into an 8 h 03 m segment. The publisher's own watchdog, the monitor, `stream.sh`'s retry loops and
launchd's `KeepAlive` all behaved correctly — and all were useless, because the machine itself was
gone. A process that is not running cannot retry, and launchd cannot revive a Mac that is asleep or
powered off.

The channel stayed dark for **10 h 23 m** and nothing said anything, because the design rule was
**"no notifications — every failure path retries"**. That rule is right for the failures the
streamer can retry; it is helpless for the one class it cannot reach: **the host**. The watchdog
closes exactly that hole, which is why it is the deliberate, documented exception to the
no-notifications rule (see the [Project tracker](Project-Tracker)).

The facts its thresholds were set against:

| Signal | Value |
|---|---|
| Last broadcast | `3Cnxr6fTrWk`, ingest stopped `2026-09-18T10:19:54Z` |
| Tailscale last contact with the streamer | `2026-09-18T10:20:00Z` — six seconds after ingest stopped |
| Segments before it | four consecutive 8.05 h segments, gaps 4.5–5.2 min |
| Shop uplink during the outage | **up** — its public egress IP answered ICMP 10/10 at ~5 ms, so this was host loss, not an ISP outage |
| Time dark before anyone acted | 10 h 23 m |

The healthy numbers matter as much as the failure: a rig in perfect order is dark for about five
minutes every eight hours while the broadcast is cut and the successor is bound, so every alert
threshold sits well above that.

---

## What it watches — two independent signals

1. **The channel**, via `yt-dlp`. This is the ground truth for "is the stream up". It reports
   `live`, `offline` or `unknown` using the same `OFFLINE_SIGNS` logic as the streamer's own
   `bin/yt_check.py`.
2. **The streamer host**, via `tailscale status --json`. This is what turns "dark" into a
   diagnosis — host gone means power or network; host up means publisher, token or camera — and it
   cannot be blinded by a YouTube change the way `yt-dlp` can.

**`UNKNOWN` never alerts.** `UNKNOWN` means *the lookup failed*, never *the channel is dark*. A
`yt-dlp` rate limit, a stale `yt-dlp`, or the watchdog's own network dropping must not send anyone
an alarm or take a healthy channel off air — the same principle that stops a failed lookup from
becoming a rotation on the streamer. Neither signal is trusted alone: the channel decides *whether*
to alert, and the host decides *how to describe it*. If the host is gone **and** the channel is
unreadable at the same time, that is treated as an outage and attributed to the host.

---

## Alert thresholds and behaviour

Defaults; every threshold is a setting in `conf/watchdog.env`.

| Situation | Behaviour |
|---|---|
| Channel live | silence; every episode cleared |
| Dark < 15 min (`WATCH_DARK_GRACE`) | silence — this is a normal rotation gap |
| Dark ≥ 15 min | one email, then a reminder every 6 h (`WATCH_REMIND`) while it lasts |
| Live again after an alerted outage | one "LIVE again" email |
| Short dark blip that never alerted | silence, and no recovery mail either |
| Channel `UNKNOWN` | **never** a dark alert |
| `UNKNOWN` ≥ 45 min (`WATCH_BLIND_GRACE`) | one "the watchdog is blind" email |
| Host gone **and** channel unreadable ≥ 15 min | treated as an outage, attributed to the host |
| Host absent from the tailnet but channel verified live | silence — the stream is fine |

It is one alert per episode and then a reminder, never a stream of messages. If the mail path
itself fails, the alert is **spooled to disk and retried** on the next cycle; it is never dropped,
because losing the message would hide the very thing being watched.

---

## Operating it

It is deployed on the Intel VPS (Tailscale name `vpn-germany`), run by systemd as the
`ytlive-watchdog` service.

```bash
/var/ytlive-watchdog/bin/yt_watchdog.py status       # one page: both signals, thresholds, last alert
/var/ytlive-watchdog/bin/yt_watchdog.py once         # one check as JSON; exit 0 live / 1 dark / 2 unknown
/var/ytlive-watchdog/bin/yt_watchdog.py test-alert   # send a test message through the real transport
journalctl -u ytlive-watchdog -f                     # the loop's own log
systemctl status ytlive-watchdog
```

`once` and `run` share their state, so running `once` by hand does not reset an active outage.

Everything it writes lives under `WATCH_STATE_DIR` — `/var/ytlive-watchdog` in the current
deployment — and **never** in the repository:

| Path | What it is |
|---|---|
| `state.json` | its memory of the current episode (dark since, unknown since, last alert). Written atomically, so a killed watchdog cannot corrupt it |
| `watchdog.log` | its own log (also on stdout and in the journal) |
| `spool.jsonl` | alerts that could not be delivered, retried on a later cycle |
| `alerts/` | the output of `WATCH_ALERT_MODE="file"`, used to test without sending mail |

Keeping that state outside the repository means a `git checkout`, a rollback or an update cannot
erase the memory of an ongoing outage.

`bin/watchdog-install.sh` (run from the repository checkout with `sudo`) lays down the program,
seeds the config from the tracked example and installs the systemd unit — or a launchd agent on
macOS. It does **not** start the service until you ask it to, and the service must not be started
before `test-alert` succeeds: a running watchdog whose alerts silently fail is worse than no
watchdog.

---

### What the installer checks before it writes anything

`watchdog-install.sh` is POSIX `sh`, deliberately — the watchdog host is usually Linux and Debian
ships no zsh. It has been run against the real host, and each of these is a bug it had first
(2026-09-19):

- **It never picks the macOS system python.** `/usr/bin/python3` is the Xcode Command Line Tools
  build (3.9.6, against 3.14.7 in `/opt/homebrew/bin`), and choosing by PATH order is what broke
  the 2026-09-17 deploy. The newest interpreter wins.
- **It sets a `PATH` for the service.** A launchd job gets `/usr/bin:/bin:/usr/sbin:/sbin` and
  `yt-dlp` lives in `~/.local/bin`, so without this the watchdog would start and report `UNKNOWN`
  forever — a blind watchdog that looks exactly like a dark channel.
- **It refuses `--start` while `yt-dlp` is invisible to the job**, for the same reason.
- **`--dry-run`** reports the interpreter, the job `PATH` and both tools, and writes nothing. Use
  it before reinstalling anything on a live host.
- **A failed run cannot damage the installed unit.** It renders to a temp file, refuses an empty
  result, and only then moves it into place; the template is resolved before anything is written.
- **Re-running it is safe**, including from the installed copy; an existing `conf/watchdog.env`
  (which holds the mail secret) is never overwritten.

## Configuring the email path

Delivery is **Gmail SMTP submission** — `smtp.gmail.com` on port `587` with STARTTLS — using a
Google **app password**. Gmail enforces SPF or DKIM on every sender and rejects unauthenticated
direct-to-MX from a VPS (`550 5.7.26`, verified here on 2026-09-18), so submission is the
supported path.

The live config is `conf/watchdog.env` on the watchdog host: `chmod 600`, gitignored, and it holds
the app password, so it is **never committed**. The tracked template is
[`conf/watchdog.env.example`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/conf/watchdog.env.example);
`watchdog-install.sh` seeds the live file from it and tells you to edit it. For a test that sends
nothing, set `WATCH_ALERT_MODE="file"` or `"stdout"`.

---

## Its limits

- **It reports; it cannot fix.** Recovery still needs the streamer.
- **It watches that the stream is up, not that the picture is any good.** The golden-reference
  picture check is the streamer's `bin/yt_check.py`.
- **Do not co-locate it on the streamer.** A watchdog that dies with the thing it watches is not a
  watchdog; hosted on `ternak-macbook` it would have been silent through the whole 2026-09-18
  outage.
- **One watchdog is itself a single point of failure.** A second host, or a dead-man check on the
  watchdog, is open work in the [Project tracker](Project-Tracker).
- A watch host that loses its own network reports `UNKNOWN` and, after `WATCH_BLIND_GRACE`, says so
  rather than inventing an outage.

---

Next: **[Troubleshooting](Troubleshooting)** for what to do when an alert arrives, and the
[Project tracker](Project-Tracker) for what still needs a human.
