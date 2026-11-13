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

On **2026-09-18** the streamer `ternak-macbook` lost its network at `10:19:54Z`, 5 h 14 m into an
8 h 10 m segment. The publisher's own watchdog, the monitor, `stream.sh`'s retry loops and launchd's
`KeepAlive` all behaved correctly — and all were useless. The host was **awake and logging** the whole
time (no reboot, no sleep, no battery transition) but had lost **DNS and its own LAN**, so nothing on
it could reach anything. Every retry in the project retried the application layer and none of them
touched the interface.

The channel stayed dark for **~19 h 26 m** and nothing said anything, because the design rule was
**"no notifications — every failure path retries"**. The rule is right for the failures the streamer
can retry; it is helpless for the one class it cannot reach: **the transport and the host**. The
off-host watchdog closes exactly that hole, which is why it is the deliberate, documented exception to
the no-notifications rule.

The facts its thresholds were set against:

| Signal | Value |
|---|---|
| Last broadcast | `3Cnxr6fTrWk`, ingest stopped `2026-09-18T10:19:54Z` |
| Tailscale last contact with the streamer | `2026-09-18T10:20:00Z` — six seconds after ingest stopped |
| Segments before it | four consecutive 8.05 h segments, gaps 4.5–5.2 min |
| Shop uplink during the outage | **up** — its public egress IP answered ICMP 10/10 at ~5 ms, so this was not an ISP outage and not the uplink |
| Host during the outage | **awake and logging** — `kern.boottime` unchanged, zero Sleep/Wake and zero AC/battery lines in `pmset -g log`, but no DNS and no LAN |
| Time dark before anyone acted | ~19 h 26 m |

The healthy numbers matter as much as the failure: a rig in perfect order is dark for about five
minutes every eight hours while the broadcast is cut and the successor is bound, so every alert
threshold sits well above that.

---

## What it watches

1. **The channel, through two independent readers.** The primary is `yt-dlp`, using the same
   `OFFLINE_SIGNS` logic as the streamer's own `bin/yt_check.py`. The second fetches the channel's
   `/live` page over plain HTTPS (`urllib` — no yt-dlp, no cookie session, no API key) and decides
   from the page's SHAPE. They are combined: either reader saying `live` is live, both saying
   `offline` is offline, anything else is `unknown`. The second reader exists because one can be
   blinded: on 2026-09-18 a `yt-dlp` rate limit left the watchdog blind, its recovery mail arrived
   **5 h 21 m after** the channel had actually recovered, and its `DARK for 11 h 05 m` reminder went
   out 57 seconds *before* the recovery.

   **The shapes, measured 2026-09-20:** a live channel is served a *video page*
   (`"isLive":true` inside `videoViewCountRenderer`, `liveIndicatorText`, `videoDetails`,
   `playabilityStatus`); a channel that is not broadcasting is served its *channel page* for `/live`
   (`channelMetadataRenderer`, canonical `/channel/UC…`, none of the video keys). The reader accepts
   the old `isLiveNow` markers too, sends a consent cookie (`SOCS=CAI`) and a pinned
   `Accept-Language`, and requires the **channel-page shape** for `offline` — not merely the absence
   of a live marker. Anything fitting neither shape (a consent wall, a bot check, a further markup
   change, an error) is `unknown`, never `offline`, because a false offline would page for a healthy
   stream. `WATCH_HTTP=0` falls back to the `yt-dlp` reader alone.

   **Why this was rewritten on 2026-09-20:** the single `isLiveNow` marker stopped being served, so
   both readers were blind at once and the watchdog emailed "the watchdog is blind" for hours — a
   true alarm, since while it lasts nothing watches the channel.
2. **The streamer host**, via `tailscale status --json`. This is what turns "dark" into a
   diagnosis — host gone means power or network; host up means publisher, token or camera — and it
   cannot be blinded by a YouTube change the way the channel readers can.
3. **A dead-man heartbeat** (`WATCH_HEARTBEAT`, `WATCH_HEARTBEAT_MAX` 900 s). The watchdog checks a
   heartbeat file; if it goes stale the **application** has gone silent even while the channel read
   is `unknown`. A stale heartbeat is positive evidence; a fresh one adds nothing; an **absent** file
   is an unconfigured deployment and never pages. **The delivery path exists now, and it is a push**
   (T-34): `yt_heartbeat.py serve` runs on this host as `ytlive-heartbeat.service`, bound to the
   tailnet address and taking one authenticated `POST /heartbeat`; the streamer runs
   `yt_heartbeat.py push` every `HEARTBEAT_INTERVAL` (300 s) with `HEARTBEAT_URL` set. The payload is
   a real status, not just a timestamp — host, uptime, free disk MB, publisher liveness, the recorded
   network state and the current broadcast id — so the state file answers "was the streamer's
   *application* alive" with detail. The shared secret lives in a 600 file on each host and travels to
   the pusher as a **file path, never on a command line**. Push rather than pull on purpose: the
   streamer may post a status, but it must never be able to reach into the host that holds the mail
   password.

**`UNKNOWN` never alerts.** `UNKNOWN` means *the lookup failed*, never *the channel is dark*. A rate
limit, a stale tool, a changed page or the watchdog's own network dropping must not send anyone an
alarm or take a healthy channel off air — the same principle that stops a failed lookup from becoming
a rotation on the streamer. No signal is trusted alone: the channel decides *whether* to alert,
and the host decides *how to describe it*. If the host is gone **and** the channel is unreadable at
the same time, that is treated as an outage and attributed to the host.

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
| Heartbeat stale ≥ `WATCH_HEARTBEAT_MAX` (15 min) | a dead-man page even while the channel read is `unknown` — armed, and the streamer pushes every 5 min, so a stale file means the application really did stop |
| Free disk below `WATCH_DISK_MIN_MB` (2 GB) | one "streamer disk low" email, **even while the stream is perfectly live**, then a reminder every 6 h — the figure rides in the same 5-minute push, and the floor sits above the streamer's own `DISK_LOW_MB` (1 GB) so its housekeeping trims first |
| Disk back above the floor | one "disk is back above the floor" email |
| A published recording came out short or is gone | one "recording problem" email, reported **while the channel is live** — the streamer detects it (it is the only side that can read the recording), and the problem travels in the 5-minute push, so no credential is needed here |
| The next published recording is whole again | one "recording problem cleared" email |
| Disk figure missing or the push stale | silence — an old number would page about a disk that may be fine now |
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

**The first line of `status` says which build the host is running** (`watchdog : version 2.9`),
stamped by `bin/watchdog-install.sh` from the tree it installed; an install made before 2.7 or by
hand reports `unknown`. The host line beside it reads `live  online now` when the streamer is up —
Tailscale reports Go's zero time for an online peer, so a date there would be a lie (`2.8` fixed a
page that printed `last seen 1-01-01` for a perfectly healthy streamer). Check it after every release: the watchdog and the streamer are **separate
installs** (`bin/watchdog-install.sh --start` here, `bin/deploy-release.sh --tag <tag>` there - a tag you create deliberately; none are published), and on
2026-09-19 this host was found running a **pre-2.4** watchdog with no heartbeat code at all while
the streamer's deploy said `DEPLOY COMPLETE`. The same applies to the listener:
`systemctl restart ytlive-heartbeat` after replacing `bin/yt_heartbeat.py`.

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

> **On the live host, email is switched OFF by operator decision.** `conf/watchdog.env` there says
> `WATCH_ALERT_MODE="file"`: every signal is still evaluated on every pass and the message it *would*
> send is written to `/var/ytlive-watchdog/alerts/*.eml`, but nothing leaves the host. The tracked
> template ships `smtp`, because that is what a fresh install should do — the live difference is
> deliberate, not a forgotten test setting (2026-11-13: a session "restored" it and the operator asked
> for it off within the minute). The operator's consequence, stated plainly: **silence from this host
> is not evidence that the channel is fine.** Read `yt_watchdog.py status` instead.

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
  watchdog; hosted on `ternak-macbook` it could not have sent anything during the whole 2026-09-18
  outage.
- **YouTube bot-checks `yt-dlp` from this host's address.** Measured 2026-09-20: on `deltasona`
  the primary reader is answered with *"Sign in to confirm you're not a bot"*, while the identical
  command on the streamer resolves the channel (`Fo0bJ7V28zU|True`). The block is the VPS address,
  not the channel, and it means the channel signal currently rests on the HTTP reader alone — which
  is why that reader now demands positive evidence in both directions. **The alternative was
  considered and declined (2026-09-20):** giving this host a read-only YouTube API credential
  would restore the primary reader and the video id, but it also widens what the VPS does with
  the channel, and the operator's decision is that no VPS is used as a streaming helper — the
  same decision that closed the v3.0 plan. So this remains a stated limit: the channel signal
  rides on one reader, the `video id` is absent from alert bodies, and a further YouTube markup
  change would blind it again (the 45-minute "blind" email is the alarm for exactly that).
- **The second channel reader is a second opinion, not ground truth.** It decides from the page's
  shape, so a consent wall, a bot check or a further markup change is `unknown` — it degrades
  instead of guessing, and `UNKNOWN` still never pages (though it does email "blind" after
  `WATCH_BLIND_GRACE`, which is how the 2026-09-20 blindness surfaced at all).
- **The heartbeat's limits.** The streamer has to be able to reach this host, so a network partition
  looks like a dead application until the pushes resume (that is intended: an unreachable streamer is
  not a healthy one). Arming is ordered — the watchdog must only point `WATCH_HEARTBEAT` at the state
  file **after** the pushes arrive, because an armed watchdog in front of a streamer that never pushed
  is a real page for a healthy stream. The tracked `conf/watchdog.env.example` therefore ships it
  empty, while a wired install sets it in the live `watchdog.env`.
- **One watchdog is itself a single point of failure.** A second host, or a dead-man check on the
  watchdog, is discussed in [Risks and notes](Risks-and-Notes).
- A watch host that loses its own network reports `UNKNOWN` and, after `WATCH_BLIND_GRACE`, says so
  rather than inventing an outage.

---

Next: **[Troubleshooting](Troubleshooting)** for what to do when an alert arrives, and the
[Risks and notes](Risks-and-Notes) for what still needs a human.
