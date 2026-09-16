# Project tracker

Open work only. **Closed items are deleted from this page, not archived here** — the record lives
in the git history (`git log`), in [`CHANGELOG.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/CHANGELOG.md),
and in the [archived 2026-09-16 audit](https://github.com/Pummelchen/YTLive_Laundry/blob/d603fdcf92dff17bfb7aa770562b04b84e37e71d/AUDIT/2026-09-16-full-audit.md).
If a task is on this page, it is not done.

| | |
|---|---|
| **Repository** | <https://github.com/Pummelchen/YTLive_Laundry> |
| **Operator's guide** | [Home](Home) |
| **Latest release** | [2.0](https://github.com/Pummelchen/YTLive_Laundry/releases/tag/v2.0) — see [Updating and rollback](Updating-and-Rollback) |
| **Running in production** | **1.0** on `ternak-macbook`, until **T-22** is done |
| **Last updated** | 2026-09-17 |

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

---

## Needs the owner

| ID | Pri | Task | Why it matters | Status |
|---|---|---|---|---|
| T-22 | **P0** | **Deploy 2.0 to `ternak-macbook` — ATTEMPTED 2026-09-17, rolled back. Blocked on T-27.** The armed switch fired correctly at the 03:30:41 rotation and ran the whole sequence: backup (681 MB, 2 s), preserved `conf/broadcast_template.json`, stopped both agents, `git checkout v2.0` (`3ae8157`), then `./install.sh` **failed** and it rolled back in 23 s. The streamer is healthy on 1.0 (`f650f72`) and the channel is live on `swvTSq2I-To`. | Rollback verified independently at 03:39: `JOBS=2`, `RTMP=1`, `RTSP=1`, `TEMPLATE_CHECK=preserved`, public channel live. **But the attempt caused a regression that had to be repaired:** `install.sh` re-ran `pip install yt-dlp` against the wrong Python and repointed `~/.local/bin/yt-dlp` at a stale 2025.10.14 build, so the monitor went blind (`UNKNOWN ... yt-dlp failed`) and the rotation clock stopped persisting. Restored by relinking to `~/Library/Python/3.14/bin/yt-dlp` (2026.08.19); monitor recovered and the clock re-established (`rotating at Thu 11:37:54`). **Nothing may be redeployed until T-27 is fixed and the fix is verified on the machine.** Retry in a maintenance window, not on a live broadcast. | OPEN |
| T-27 | **P0** | **`install.sh` cannot complete, and it picks the wrong Python — so the deploy path has never actually been exercised.** Two defects, both found on 2026-09-17 when the armed switch ran for real (T-22). **(a)** `write_plist()` does `local label="$1" script="$2" ptype="$3" throttle="$4" out="$LA/$label.plist"` — a shell expands *all* of a command's arguments before `local` runs, so `$label` is read while still unset; under the `set -u` at line 29 the shell **exits**: `write_plist:1: label: parameter not set`. Reproduced in isolation under both zsh and bash. **(b)** `PY=$(command -v python3)` trusts PATH order and picked the Xcode CLT **Python 3.9.6** instead of the newer python.org **3.14** on the machine; pip therefore resolved to the last 3.9-compatible yt-dlp (**2025.10.14**, which can no longer parse YouTube's live page) and then `ln -sf` **overwrote a working `~/.local/bin/yt-dlp`** (2026.08.19 via Python 3.14), blinding the monitor. | Fix both, and add a gate that runs `install.sh` so this class of bug cannot ship again — the 84-check suite only *syntax-checks* it (`tests/t01_syntax.sh`), which is why a fatal runtime bug passed the release gate. For (a): split the declaration into separate `local` statements (verified fix). For (b): choose the newest available `python3` rather than the first on PATH, and **never clobber a `$BIN/yt-dlp` that already works** — verify the new one resolves before replacing it. | OPEN |
| T-01 | **P0** | Publish the OAuth consent screen to **"In production"** (unverified). Console → APIs & Services → OAuth consent screen → Audience → Publishing status → *Publish app*. Do **not** submit for verification. Then re-run `bin/yt_api.py auth`. | The only real fix for the 7-day refresh-token expiry. Google verification is **not** required: an unverified published app works for its own account behind one click-past warning. Without it a human must re-authorise every 7 days or the channel goes dark at the next rotation. | BLOCKED |
| T-02 | P1 | Consider rotating the YouTube stream key. | Precautionary. The key itself was **never** committed, so this is not remedial — it only matters if the accepted exposure in the note at the bottom of this page is judged material. | BLOCKED |
| T-09 | P1 | Camera/ONVIF is unauthenticated on the LAN (`:8899`, no auth), and WS-Discovery trusts any responder. | A host on the LAN can reboot or reconfigure the camera, watch the stream directly, or substitute its own video into the public broadcast. Needs a VLAN or camera credentials — network policy, not code. | BLOCKED |
| T-10 | P2 | Full Disk Access is granted to `/bin/zsh`. | TCC keys on the binary, so every script and every `pip`/`npm` postinstall run from zsh inherits full-disk access for the whole account, and it outlives this project. A signed wrapper would be narrower. | BLOCKED |
| T-23 | P2 | The streamer accepts **password authentication**, and as of 2026-09-16 five machines hold unrestricted keys to it (`node1`–`node4`, `macbook-ab`). Decide: disable `PasswordAuthentication`, rotate the streamer's password, and/or narrow which nodes keep access. | A shell on any one of those five machines is full control of the channel — the stream key is visible in `ps` and the OAuth refresh token is in `conf/yt_oauth.json`. The two pre-existing keys were left in place. Setup is in `docs/machines.md`. | BLOCKED |
| T-24 | P2 | **Lens distortion is fixable and we are not fixing it yet.** The camera's cheap wide-angle lens bows straight lines outward at the left/right borders. The fix (`lenscorrection=cx=0.5:cy=0.5:k1=-0.06:k2=0`, no crop needed) is verified, and the recipe, strength table and measurements are in [Lens correction](Lens-Correction). | **Deferred for CPU, not for knowledge.** The filter is single-threaded and costs ~3.15 ms/frame at 1080p30; scaled to the streamer's 2015 dual-core i5-5250U that is an estimated **27–39% of one core**, against ~34% idle and a load average near 5 on 4 threads, and it is a serial step in the live chain. Reopen when the laundry CCTV Mac is replaced — softening `hqdn3d`, which costs ~3× more, would pay for it outright. | DELAYED |
| T-25 | P2 | **The camera's on-screen clock is exactly one hour fast — its timezone is UTC+8 (the Chinese factory default), not UTC+7 (WIB).** Diagnosed 2026-09-17: ONVIF `GetSystemDateAndTime` reports `UTCDateTime 2026-09-16 17:03:03` with `DateTimeType=NTP`, and actual UTC at that moment was 17:03 — **so the clock itself is correct and NTP-synced.** The frame's burned-in time read `00:57:46` when UTC was `16:58:21`, i.e. exactly +8h. **The fix is to set the camera's timezone, not its clock.** **Sequenced after T-22** — try it only once the switch is done and verified, then re-check the OSD. | **Route — the only one.** The camera answers on 554 (RTSP) and 8899 (ONVIF) only: port 80 is closed, so there is no web UI, and 34567/37777 are closed, so there is no XM/Dahua CGI. So the single option is ONVIF `SetSystemDateAndTime` with `TimeZone/tt:TZ=WIB-7` (POSIX inverts the sign, so UTC+7 is `WIB-7`), `DateTimeType=NTP`, `DaylightSavings=false` — **keep NTP**, because `Manual` would let the clock drift. **Then verify by capturing a frame and reading the OSD.** A success response proves nothing here: this firmware is documented in the audit as accepting ONVIF writes, reporting them back correctly and then ignoring them, and `GetCapabilities` advertises only `SystemBackup`/`SystemLogging`. If the OSD does not move, stop and record it as not fixable on this firmware. | OPEN |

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

---

## Note — accepted risk

On 2026-09-16 the owner **accepted**, rather than rewrote, the fact that shop CCTV footage (a 20 s
clip *with audio*, `log/combined.flv`) and camera stills are in this repository's **public** git
history, along with the shop's LAN and egress IPs. A history rewrite is the only removal and it is
irreversible. It is not a task; it is recorded so the decision stays deliberate. Background: §3 of the
[archived 2026-09-16 audit](https://github.com/Pummelchen/YTLive_Laundry/blob/d603fdcf92dff17bfb7aa770562b04b84e37e71d/AUDIT/2026-09-16-full-audit.md).
