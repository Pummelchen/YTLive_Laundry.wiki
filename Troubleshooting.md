# Troubleshooting

Start here, always:

```bash
bin/status.sh
```

It reports both jobs, the frame counter, the watchdog heartbeat, the OAuth probe, YouTube's own
view, the camera, free disk, rotations and the recording tally — and every line is `OK`, `WARN` or
`FAIL`. Most of the entries below are just "read the section that says WARN or FAIL".

One rule that explains a lot of the design: **a failed lookup is never treated as a fault.** The
watchdog distinguishes "YouTube says the channel is dark" from "I could not find out", and it never
acts on the second. A `yt-dlp` rate limit must not become a rotation that takes a healthy channel
off air.

---

## The channel is dark and the streamer itself is unreachable

`bin/status.sh` cannot reach the streamer at all, or you are reading this because the
[external watchdog](External-Watchdog) emailed you. Either way the problem is the **host**, not the
stream, and every retry in this project runs on that host — so none of them can help. A Mac that is
off or asleep cannot re-run anything.

**What the 2026-09-18 outage actually was.** The shop stayed open with power and wifi up throughout,
and the Mac's lid is always shut — it had streamed that way for days. `caffeinate -s` prevents
system sleep **on AC power only**, and lid-close sleep is a separate assertion that none of those
flags touch. So losing mains for even an instant sleeps a closed-lid Mac, and nothing wakes it short
of a human opening the lid. That is why this class needs `disablesleep`, not just `autorestart`.

Work in this order when you reach the machine:

1. **Look before you touch.** Screen off and it wakes on a keypress or on opening the lid → it was
   **asleep**: open the lid and it recovers by itself, because `KeepAlive` restarts the stream. Open
   but clearly hung → hold the power button ~10 s. Nothing at all → press power.
2. **If it responds at all, collect the evidence BEFORE rebooting** — a reboot destroys the
   in-memory half:

   ```bash
   cd ~/Downloads/YTLive && git pull
   bin/forensics.sh --save      # read-only: sleep log, swap, panics, shutdown cause
   ```

   Watch for a battery/AC transition plus a `Sleep` at the outage minute in `pmset -g log`.
3. **Then close the class permanently:**

   ```bash
   sudo bin/harden-host.sh --go   # applies, then verifies
   bin/harden-host.sh --check     # must PASS
   ```
4. **Is the router up?** The router and the ISP are separate failure points. The shop's public IP
   answering ICMP proves only that the uplink is up — not that the Mac, or the router behind it, is.
5. **Is it on the tailnet?** From another machine, `tailscale status` should list `ternak-macbook`.
   Absent means the host is gone (power or network); present while the channel is dark points at the
   publisher, the token or the camera instead — follow the section below.

The external watchdog runs **off** the streamer and should already have emailed you: a dark alert
after 15 minutes, or a host-unreachable alert when the channel is unreadable too. If it did not, fix
the alert path before anything else — a silent watchdog is worse than none. Recovery still needs
physical access; a UPS on the Mac **and** the router is the only thing that survives a long power
cut (T-30).

---

## The channel is dark but the streamer is running

`bin/status.sh` shows `publisher: pushing to YouTube` but `YouTube says: OFFLINE`.

That means the radio link is fine and YouTube has no live broadcast for you. Nothing automatic can
fix this except the YouTube Data API, because creating a broadcast is the one thing only the API can
do.

```bash
bin/yt_api.py token        # can we still talk to YouTube?  look for "probe": "LIVE"
bin/yt_api.py status       # what YouTube thinks is live
bin/yt_api.py ensure-live  # create + bind + go live, if nothing is
```

If `probe` says `DEAD`, nothing can create a broadcast until you re-authorise:

```bash
bin/yt_api.py auth
```

and read the answer under [Getting started → About the 7-day token](Getting-Started). Publishing
the OAuth consent screen removes the 7-day expiry permanently, and **does not require Google
verification**.

The watchdog already tries this by itself every `OFFLINE_SECONDS` (5 min), with a 15-minute backoff
between attempts. If it has been dark for longer than that, the API is the problem, not the timing.

---

## The picture is frozen on the last frame

The two-process design means a camera dropout **never** tears down the YouTube session: the reader
dies and restarts freely, and the publisher keeps sending a genuine 30 fps stream with the last good
frame held over the top. So a frozen picture is a camera problem, not a YouTube one.

```bash
ip=$(bin/cam_ip.py); nc -z -G 3 "$ip" 554 && echo "camera is up" || echo "camera is NOT answering"
tail -20 log/reader.log
grep -i 'READER\|CAM-WATCH' log/stream.log | tail -10
```

- **Camera not answering** → power, cable, or a DHCP move. The watcher re-discovers it via ONVIF and
  rewrites `log/cam_ip` and `CAM_URL`; force it with `bin/cam_ip.py --onvif`.
- **Camera answering but the reader is looping** → stop the reader and probe the camera directly
  (it holds the only RTSP session and this camera is unreliable with two):
  ```bash
  pkill -f 'ffmpeg.*rtsp://'          # reader_loop reconnects on its own in ~2s
  ffprobe -rtsp_transport tcp -i "rtsp://$(bin/cam_ip.py)/live/ch00_0"
  ```

The watchdog treats a long freeze as a bad picture and restarts the publisher every `FAIL_SECONDS`.
That is a restart of the *publisher*, which cannot fix a camera — so if you know the camera is the
problem, expect those restarts in the log and ignore them.

---

## The picture is black or wrong

```bash
bin/status.sh                 # the camera and publisher sections
tail -20 log/monitor.log      # what the watchdog pulled and what it decided
```

The watchdog compares each pulled frame against `conf/golden.jpg` and reports `BLACK`, `FROZEN` or
`MISMATCH`. If the frame it is comparing against is stale — the shop changed a lot, or the reference
was taken at night — you can refresh it by restarting the publisher, which re-grabs the reference
frame:

```bash
touch log/rotate_now          # or restart the streamer
```

`CORR_MIN` (default `0.15`) is the threshold. Black scores ~0.01 and garbage ~-0.2, while a healthy
stream drifts between roughly 0.32 and 0.98 as people move things around, so the gap is wide. Do not
raise it back toward 0.35: that caused a restart of a perfectly healthy stream.

---

## It keeps restarting the publisher

Look for `WATCHDOG: publisher output frozen` in `log/stream.log`.

```bash
tail -20 log/publisher.log                       # ffmpeg's own last words
grep -a '^frame=' log/progress.txt | tail -3     # is the counter moving at all?
```

The counter is what the watchdog watches. If it is stuck, either the camera is dead (previous
section) or `log/` is unwritable — check free disk with `bin/status.sh`.

---

## A rotation was refused

```bash
grep REFUSED log/stream.log | tail -5
bin/yt_api.py token
```

`REFUSED - the API cannot create the next broadcast`. This is **intended behaviour**: with no usable
credential, cutting would close the current broadcast, save its recording, and leave nothing able to
create the next one — a dark channel until a human intervenes. Staying live is better, because the
stream keeps running and recovers by itself the moment credentials return.

- Fix the credential (`bin/yt_api.py auth`) and the next scheduled rotation proceeds normally.
- The cost: that one segment runs past 12 h and will **not** be archived. A lost recording beats a
  dark channel.
- If you would rather cut and go dark, set `ROTATE_WITHOUT_API="yes"`.

A refusal is backed off for `ROTATE_API_RETRY` (900 s), so you will not see it every 5 seconds.

---

## A recording is missing from the channel

```bash
grep MISSING log/vod_status | tail -5
```

`MISSING` means the broadcast ran past YouTube's 12-hour archive limit and was never saved. This is
the failure the whole rotation exists to prevent, so if it is happening:

- Check that rotations are actually happening: `tail -10 log/rotation_history.log`.
- Check the rotation clock has not been reset: `cat log/broadcast_started`. It holds `<id> <epoch>`
  and follows the **broadcast**, not the process. A broadcast that went live and then had its clock
  reset by a restart can silently exceed 12 h.
- Make sure nothing is stopping the streamer for hours at a time and then starting it again.

An `MISSING` is retried at every later rotation in case YouTube was still processing, and an `ok`
is final.

---

## No sound, or the music stopped

```bash
grep -c '^file ' conf/playlist.txt ; grep WARNING log/stream.log | tail -5
```

Music comes from `MP3/`, in the order in `conf/playlist.txt`, looping forever. If the playlist is
missing or empty the streamer warns and falls back to **silent** audio. Rebuild it:

```bash
bin/shuffle_playlist.sh
```

The CCTV microphone is deliberately **never** streamed: the reader discards the camera's audio with
`-an`, and the publisher maps only the MP3 track. There is no setting to turn it back on, by design.

---

## It will not start, or it dies immediately

```bash
launchctl list | grep cctv
tail -20 ~/Library/Logs/YTLive/stream.err.log
```

| Exit / symptom | Cause | Fix |
|---|---|---|
| `EX_CONFIG (78)` or "Operation not permitted" | launchd cannot read `~/Downloads` without **Full Disk Access** | System Settings → Privacy & Security → Full Disk Access → add `/bin/zsh` |
| crash loop every 10 s | `conf/stream.env` missing or unreadable — the scripts source it | `cp conf/stream.env.example conf/stream.env` |
| `FATAL: YT_KEY empty` in `log/stream.log` | the stream key is not set | paste it into `YT_KEY` |
| job "loaded but not running" | it exited; launchd will retry | read the error log above |

Confirm the tree is not the problem before blaming the host:

```bash
tests/run.sh          # 168 checks, no credentials needed
bin/smoke_test.sh     # needs conf/yt_oauth.json; exit 0 means safe to restart
```

---

## Two machines are fighting over the channel

Only **one** machine may push to a given YouTube stream key at a time. Two will take turns tearing
each other's session down and the channel will flap. Check before starting a second copy:

```bash
bin/yt_api.py status
pgrep -fl 'ffmpeg.*rtmp'
```

---

## The disk is filling up

`bin/status.sh` reports free space, and the streamer logs a warning below 200 MB free. Logs are
capped and trimmed in place; the big fixed consumers are the `MP3/` library (328 MB) and `.git`
(353 MB, most of it the same music). If `log/progress.txt` is unexpectedly huge, the publisher has
not been restarted in a long time — it is truncated at every publisher start.

---

## Where to look next

- `docs/known-issues.md` and the [Project Tracker](Project-Tracker) for known, unfixed problems.
- `log/rotation_history.log` for what the last ten rotations actually did.
- the [2026-09-16 audit](https://github.com/Pummelchen/YTLive_Laundry/blob/d603fdcf92dff17bfb7aa770562b04b84e37e71d/AUDIT/2026-09-16-full-audit.md) for the full list of defects found and fixed,
  with evidence — useful when deciding whether a behaviour is a bug or a design choice.
