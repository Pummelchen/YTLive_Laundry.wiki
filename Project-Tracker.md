# Project tracker

Open work only. **Closed items are deleted from this page, not archived here** — the record lives
in the git history (`git log`), in [`CHANGELOG.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/CHANGELOG.md),
and in the [archived 2026-09-16 audit](https://github.com/Pummelchen/YTLive_Laundry/blob/d603fdcf92dff17bfb7aa770562b04b84e37e71d/AUDIT/2026-09-16-full-audit.md).
If a task is on this page, it is not done.

| | |
|---|---|
| **Repository** | <https://github.com/Pummelchen/YTLive_Laundry> |
| **Operator's guide** | [Home](Home) |
| **Latest release** | [2.3](https://github.com/Pummelchen/YTLive_Laundry/releases/tag/v2.3) — see [Updating and rollback](Updating-and-Rollback) |
| **Streamer** | `ternak-macbook` — **OFFLINE since 2026-09-18T10:19:54Z; needs physical access.** Last known running version **2.1**, deployed 2026-09-17 04:00 WIB and verified. |
| **External watchdog** | **live on `vpn-germany`** — the Intel VPS, systemd unit `ytlive-watchdog` |
| **Last updated** | 2026-09-19 |

**Legend** — Pri: `P0` live-safety, `P1` correctness, `P2` hardening, `P3` tidy.
Status: `OPEN` (someone could start it) · `BLOCKED` (needs the owner, a console, or hardware) ·
`DELAYED` (the fix is known and verified, but the current machine cannot afford it — reopen when the
hardware is replaced).

A reminder that applies to every task here: the **shipped configuration wins over the docs**. When a
`docs/*.md` page and `conf/stream.env.example` disagree, the config is right and the page needs
editing.

**And one live change at a time.** Where a task says it is *sequenced after* another, it waits until
that one is finished **and verified** — the owner's standing rule. Two live changes at once makes a
failure ambiguous, and the streamer is a single machine.

**And only one thing may notify.** The standing rule is **no notifications — every failure path
retries**, and it still holds for the streamer: nothing on it depends on a human noticing. The sole
exception is the [external watchdog](External-Watchdog), which runs *off* the streamer on an
always-on host and is the only component permitted to email a human, because a host that is off
cannot retry and cannot restart itself. Nothing else in the project may notify.

---

## Recent incidents

| When | What happened | Resolution |
|---|---|---|
| **2026-09-18** | At **10:19:54Z** the streamer `ternak-macbook` dropped off the network, 5 h 14 m into an 8 h 03 m segment (last broadcast `3Cnxr6fTrWk`; Tailscale's last contact `10:20:00Z`). The shop's own uplink stayed up — its public egress IP answered ICMP 10/10 at ~5 ms — so this was **host loss, not an ISP outage**. **Leading cause: a mains interruption while the lid was shut, and nothing else fits as well.** The owner confirmed the shop stayed open with power and wifi up, and that the MacBook's lid is always closed and had streamed that way for days. What kept it awake was `caffeinate -ism` in `stream.sh` - but `caffeinate -s`'s system-sleep assertion is valid **on AC only**, and lid-close sleep is a separate assertion that none of those flags touch. So a *momentary* mains interruption is enough: on battery with the lid shut the Mac sleeps at once, nothing wakes a closed-lid Mac, and it stays dark until a human opens the lid. A hang, or a reboot to a login window where the user LaunchAgents never start, remain possible; `bin/forensics.sh` (read-only, run before rebooting) and the machine's own `pmset -g log` will settle it. The fix is **T-29**, applied with `sudo bin/harden-host.sh --go` and verified with `--check`. The channel stayed dark **10 h 23 m** with nobody notified. | **Streamer still down and needs physical access** (the shop was closed overnight). The fix is open work: **T-29** (`pmset` hardening) and **T-30** (a UPS on the Mac and the router). The notification gap is now covered by the [external watchdog](External-Watchdog); making it redundant is **T-31**. |

This is exactly the failure the standing **"no notifications — every failure path retries"** rule
could not cover: a host that is off cannot retry. The [external watchdog](External-Watchdog) is the
deliberate, documented exception — it runs off the streamer and is the only component permitted to
notify a human.

---

## Needs the owner

| ID | Pri | Task | Why it matters | Status |
|---|---|---|---|---|
| T-01 | P3 | **Confirm the OAuth app is actually published, then silence the advisory.** Console → APIs & Services → OAuth consent screen → Audience → Publishing status. If it reads *In production*, this task is finished. Then set `YT_TOKEN_TTL_DAYS=0` in `conf/stream.env` so `bin/status.sh` stops warning about a countdown that no longer applies to it. | **The token now outlives the 7-day clock, so the original P0 concern looks gone.** Measured 2026-09-17: the refresh token is **11.55 days old** and `bin/yt_api.py token` probes **`LIVE` — "Google accepted the refresh token"**. A *Testing*-status app expires refresh tokens at 7 days, so a working 11.5-day token is strong evidence the app is published. It stays open only because the console state has not been read directly — the status is inferred, not observed. | OPEN |
| T-02 | P1 | Consider rotating the YouTube stream key. | Precautionary. The key itself was **never** committed, so this is not remedial — it only matters if the accepted exposure in the note at the bottom of this page is judged material. | BLOCKED |
| T-09 | P1 | Camera/ONVIF is unauthenticated on the LAN (`:8899`, no auth), and WS-Discovery trusts any responder. | A host on the LAN can reboot or reconfigure the camera, watch the stream directly, or substitute its own video into the public broadcast. Needs a VLAN or camera credentials — network policy, not code. | BLOCKED |
| T-10 | P2 | Full Disk Access is granted to `/bin/zsh`. | TCC keys on the binary, so every script and every `pip`/`npm` postinstall run from zsh inherits full-disk access for the whole account, and it outlives this project. A signed wrapper would be narrower. | BLOCKED |
| T-23 | P2 | The streamer accepts **password authentication**, and as of 2026-09-16 five machines hold unrestricted keys to it (`node1`–`node4`, `macbook-ab`). Decide: disable `PasswordAuthentication`, rotate the streamer's password, and/or narrow which nodes keep access. | A shell on any one of those five machines is full control of the channel — the stream key is visible in `ps` and the OAuth refresh token is in `conf/yt_oauth.json`. The two pre-existing keys were left in place. Setup is in `docs/machines.md`. | BLOCKED |
| T-24 | P2 | **Lens distortion is fixable and we are not fixing it yet.** The camera's cheap wide-angle lens bows straight lines outward at the left/right borders. The fix (`lenscorrection=cx=0.5:cy=0.5:k1=-0.06:k2=0`, no crop needed) is verified, and the recipe, strength table and measurements are in [Lens correction](Lens-Correction). | **Deferred for CPU, not for knowledge.** The filter is single-threaded and costs ~3.15 ms/frame at 1080p30; scaled to the streamer's 2015 dual-core i5-5250U that is an estimated **27–39% of one core**, against ~34% idle and a load average near 5 on 4 threads, and it is a serial step in the live chain. Reopen when the laundry CCTV Mac is replaced — softening `hqdn3d`, which costs ~3× more, would pay for it outright. | DELAYED |
| T-25 | P2 | **The camera's on-screen clock is exactly one hour fast — its timezone is UTC+8 (the Chinese factory default), not UTC+7 (WIB).** Diagnosed 2026-09-17: ONVIF `GetSystemDateAndTime` reports `UTCDateTime 2026-09-16 17:03:03` with `DateTimeType=NTP`, and actual UTC at that moment was 17:03 — **so the clock itself is correct and NTP-synced.** The frame's burned-in time read `00:57:46` when UTC was `16:58:21`, i.e. exactly +8h. **The fix is to set the camera's timezone, not its clock.** **T-22 is done** — 2.1 was deployed and verified on 2026-09-17, so this is now the next change available and waits for nothing else. It touches the camera rather than the streamer, so a camera hiccup cannot take the channel down; the stream is unaffected by it either way. | **Route — the only one.** The camera answers on 554 (RTSP) and 8899 (ONVIF) only: port 80 is closed, so there is no web UI, and 34567/37777 are closed, so there is no XM/Dahua CGI. So the single option is ONVIF `SetSystemDateAndTime` with `TimeZone/tt:TZ=WIB-7` (POSIX inverts the sign, so UTC+7 is `WIB-7`), `DateTimeType=NTP`, `DaylightSavings=false` — **keep NTP**, because `Manual` would let the clock drift. **Then verify by capturing a frame and reading the OSD.** A success response proves nothing here: this firmware is documented in the audit as accepting ONVIF writes, reporting them back correctly and then ignoring them, and `GetCapabilities` advertises only `SystemBackup`/`SystemLogging`. If the OSD does not move, stop and record it as not fixable on this firmware. | OPEN |
| T-29 | P0 | **Apply the documented `pmset` host hardening on the streamer** — `sudo pmset -a autorestart 1` and `sudo pmset -c sleep 0 disablesleep 1` — and verify it with `pmset -g`. | **The fix for the 2026-09-18 host loss, recorded as still-wanted and never applied.** With `autorestart` off and lid-closed sleep enabled, the Mac ran on battery after the shop lost power, slept, and never came back: 10 h 23 m dark. `autorestart 1` makes it power itself back on when power returns, and `disablesleep 1` keeps it running lid-closed on AC. Verification is a `pmset -g` read, not a feeling. It cannot help against a power cut that does not return — that is T-30. **Needs physical access; the streamer has been offline and unreachable since 2026-09-18T10:19:54Z.** | BLOCKED |
| T-30 | P1 | **Put a UPS on the Mac AND on the router at the shop.** | **The only fix that survives a power cut, and the single cheapest reliability win.** On 2026-09-18 the shop's uplink stayed up while the Mac vanished; power loss is the leading explanation, and no software setting (`autorestart`, `disablesleep`) helps a machine with no power. The router needs one as much as the Mac: a Mac that reboots into a dead router is still dark. | BLOCKED |
| T-31 | P2 | **Give the watchdog redundancy — a second watchdog host, or a dead-man check on the watchdog itself.** | **One watchdog is now the single point of failure for the notification path it exists to provide.** If `vpn-germany` dies, loses the tailnet, or its mail path breaks silently, the 2026-09-18 hole is back and nobody is told. A second independent host — or a dead-man check that emails when the watchdog stops checking in — makes "nobody noticed" require two independent failures. | OPEN |
| T-32 | P2 | **v3.0 — move the datacenter side to a Hetzner Singapore VPS and port the streamer to Linux.** The shop would push the camera to the VPS over SRT with `-c copy` (~2.3 Mbit/s outbound instead of the current ~6.8 Mbit/s RTMP push); encode and rotation run on the VPS. The camera is **never** exposed to the internet — no port-forward (T-09 records that it is unauthenticated on the LAN). | **It removes the two things that took the channel down: a laptop-class host in a shop with no power protection, and a fat upstream dependency.** A multi-day breaking change; it needs the `AGENTS.md` macOS-only rule revisited, and it is gated behind 2.2 shipping. Design: [`docs/v3-datacenter-plan.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/v3-datacenter-plan.md) — proposal only, nothing scheduled. | OPEN |

---

## Open — code

| ID | Pri | Task | Evidence | Status |
|---|---|---|---|---|
| T-06 | **P1** | The API quota can exceed 10,000 units/day (worst case **10,290**), driven by `ENFORCE_EVERY=1800` re-enforcing a field that will not persist. A `403 quotaExceeded` does not stop anything and can take the channel dark at a rotation. | quantified in the archived audit, §5 | OPEN |
| T-26 | P3 | **The publisher restarts are mostly historical, with one small residual.** Investigated 2026-09-17 — the "recurrent corrupt feed" premise **was wrong**, and this row is corrected. Breakdown of the 192 `PUBLISHER died` events: **106 rc=137** = SIGKILL from the streamer's *own* watchdog killing a frozen publisher, in a **loop** (232 `WATCHDOG: publisher output frozen` events, concentrated on 2026-08-31) — historical; **54 rc=255** = the **MP3 playlist concat input** failing (`[in#2/concat] -1 (Operation not permitted)`), which stopped dead when `conf/playlist.txt` was rebuilt on **2026-09-07 06:46** and has not recurred since (the playlist today: 125 entries, 0 missing, all 25 MP3s used) — fixed; **8 rc=224** = **RTMP broken pipe** — the only mode still occurring, about one every 2 days. The work left is to make the death **legible**, not to repair it (see evidence). | **The H.264 errors are a red herring.** `no frame!` / `non-existing PPS 0 referenced` are a **startup burst** while the decoder joins the UDP stream mid-GOP — proven because `publisher.log` grew **0 bytes in 60 s** while its tail is full of them, and its mtime equals the publisher restart time. **The residual failure is on the OUTPUT side, not the input:** `[out#0/flv] Task finished with error code: -32 (Broken pipe)`, and −32 is `AVERROR(EPIPE)` — which is exactly why the shell reports `rc=224` (256−32). **No local cause was found:** 0% packet loss, 0 interface errors, no link flap, and nothing in the system log at the death instant, so the ingest connection is dropping upstream. Impact is small: ~5 s out, the broadcast stays live so `prepare` returns `action: none` and the publisher reattaches to the **same** broadcast — no recording lost. **What is worth doing:** `log/stream.log` records only `PUBLISHER died rc=N`, and that opacity is what let a wrong theory sit on this page — log the *cause* (RTMP drop vs feed vs playlist vs deliberate kill) so the next investigation starts from facts. | OPEN |
| T-08 | **P1** | Suspected: a slow publisher restart can trip `enableAutoStop` and fragment the 8 h recording, and `refresh_broadcast_clock` runs only every 300 s, so the rotation loop can hold a stale clock for up to 5 minutes. | `stream.sh` watchdog restart + clock refresh | OPEN |
| T-19 | P2 | `await_broadcast` runs in a backgrounded subshell that snapshots `$PUBPID`; its `kill -9` can hit a stale or recycled pid if the watchdog restarted the publisher meanwhile — or miss the live one, making the ingest bounce a no-op. Suspected race, not observed. | `stream.sh`, `await_broadcast` | OPEN |
| T-20 | P2 | The watchdog writes its heartbeat only *after* a check completes, so a single `yt_check.py` run slower than `MONITOR_STALE` (600 s) lets the streamer kill a healthy watchdog — the reverse of the guard's intent. | `stream.sh` `check_monitor` | OPEN |
| T-12 | P2 | `verify_pending_vods` de-duplicates against `rotation_history.log`, which is trimmed to ~100 lines, so a lost recording can drop out of the retried set. | `stream.sh` | OPEN |
| T-14 | P2 | `bin/preflight.sh` hardcodes `$HOME/Downloads/YTLive` with no `BASE` override, and every other entry point defaults to that path — a checkout in another directory silently inspects the wrong tree. | `bin/preflight.sh` | OPEN |
| T-15 | P2 | `bin/cam_config.py` indexes `sys.argv` with no arity check; `bin/onvif_probe.py` and `bin/cam_reboot.py` accept camera credentials on argv, which `ps` exposes. | `bin/cam_config.py`, `bin/onvif_probe.py`, `bin/cam_reboot.py` | OPEN |
| T-16 | P3 | `pkill -f` patterns (`ffmpeg.*rtmp`, `zsh.*yt_monitor.sh`) can match an unrelated process owned by the same user. | `bin/yt_monitor.sh`, `bin/stream.sh` | OPEN |
| T-17 | P3 | WS-Discovery is implemented twice, in `bin/find_cam.py` and `bin/camscan.py`, though `bin/cam_ip.py` documents a single implementation. | `bin/find_cam.py`, `bin/camscan.py` | OPEN |
| T-18 | P3 | No CI. `.github/` does not exist; only GitHub's dynamic CodeQL (Python) runs. Neither gate is run automatically. | `AGENTS.md` → Gates | OPEN |
| T-13 | P3 | `bin/status.sh` reports disk usage and free space now, but nothing alerts on a slow decline, and the streamer's warning is only in its own log. | `bin/status.sh`, `stream.sh` `housekeep` | OPEN |
| T-28 | P2 | **`bin/deploy-release.sh` is untested — only syntax-checked** by `tests/t01_syntax.sh`. Add a sandbox test for the three things that must not be wrong: the **out-of-tree backup and restore** (`~/.local/bin`, `~/Library/LaunchAgents`), the **tooling verification** that catches a blinded `yt-dlp`, and the **`PARTIAL ROLLBACK`** path. `--wait-for-cut` has never been exercised at all. | **This is the same shape as the defect that shipped in 2.0.** `install.sh` was syntax-checked and nothing else, so a fatal `set -u` abort reached a release and broke a live deploy. The deploy script's rollback is the part that **must not lie**, and it is now the newest and least-exercised code in the repository. It has been run exactly once (`--go`, 2026-09-17) and it worked — that is a data point, not a test. | OPEN |

---

## Note — accepted risk

On 2026-09-16 the owner **accepted**, rather than rewrote, the fact that shop CCTV footage (a 20 s
clip *with audio*, `log/combined.flv`) and camera stills are in this repository's **public** git
history, along with the shop's LAN and egress IPs. A history rewrite is the only removal and it is
irreversible. It is not a task; it is recorded so the decision stays deliberate. Background: §3 of the
[archived 2026-09-16 audit](https://github.com/Pummelchen/YTLive_Laundry/blob/d603fdcf92dff17bfb7aa770562b04b84e37e71d/AUDIT/2026-09-16-full-audit.md).
