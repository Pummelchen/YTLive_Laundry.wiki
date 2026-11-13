# How it works

Enough of the design to operate it confidently. This is not a development history — it is what you
need to know to predict what the system will do and to read its logs.

---

## Two processes, on purpose

    camera ──RTSP──▶ [reader] ──UDP 127.0.0.1:5000──▶ [publisher] ──RTMP──▶ YouTube
                       │                                  ▲
                  restarts freely                    MP3 playlist

The **reader** pulls the camera's RTSP stream and re-emits it to a local UDP port. It is allowed to
die and restart as often as it likes. The **publisher** reads that UDP port, overlays it on a
base layer, adds the music and pushes one continuous RTMP session to YouTube.

Why the split: UDP never signals "end of stream". If the camera dies, the reader exits and restarts,
and the publisher simply stops receiving packets — it keeps the last good frame on screen and keeps
the RTMP session alive. A camera dropout therefore never costs you the YouTube connection, which is
what used to produce ~18 seconds of black on every blip.

Three consequences worth remembering:

- A **frozen picture is a camera problem**, not a YouTube one. See [Troubleshooting](Troubleshooting).
- The publisher is the process that matters for the channel. Restarting it *does* drop the RTMP
  session briefly.
- The 16:9 output is a constant 20 fps regardless of the camera's ~14 fps, by duplicating frames.
  (30 fps was the old target; on this 2015 i5 it could not be sustained with the denoise, and the
  publisher's media clock slipped behind wall time. 20 fps holds 1x and ~7 Mbps.) Motion judder is
  unchanged; the stream is genuinely constant-frame-rate, which is what YouTube wants.

The camera's own audio is never streamed — the reader discards it with `-an` and the publisher maps
only the music track. That is a privacy decision, not a limitation.

### When the camera is gone: a still, and no words

Both feeds keep the broadcast up when the camera disappears: the reader feeds a still of the last
good frame into the same UDP port, so the RTMP session is never torn down and the channel stays
live. **The card carries no text** — no "back in a few hours", no clock, no caption. Nothing on
either feed is allowed to speak for the shop without the operator's explicit instruction; that rule
and the incident behind it are in [Risks and notes](Risks-and-Notes). The feed returns to the
camera by itself on the next probe that answers.

---

## The 9:16 Shorts feed

> **Switched off since 2026-11-13, "until further notice"**: `conf/vertical.env` says
> `VERT_ENABLED="no"` and `com.user.cctv-vertical` is unloaded. Everything below is the feed as
> built — the code and its tests are still there, and Day-to-day has the two steps that bring it
> back. A missing Shorts agent is not a fault; do not "repair" it without reading the config.

The channel runs a second, independent broadcast for the Shorts feed: its own liveStream and
stream key (`conf/vertical.env`), its own supervisor (`com.user.cctv-vertical`), its own slate.
It reads the same single camera session through the reader's second UDP port — the camera is
never opened twice.

The canvas is 720x1280: two thirds of a 9:16 frame is black letterbox, so 1080x1920 cost 2.25x
the pixels for the same visible picture. The template's `VERT_SIZE` drives both the encoder and
the offline card.

Rotation is a switch. `VERT_ROTATE=yes` (the default) makes it follow the 16:9 clock
(`log/broadcast_started`) so both feeds cut together. This box runs `VERT_ROTATE=no`: the
Shorts keeps ONE broadcast for as long as it runs, which is what "never stops" needs. YouTube
stops archiving a broadcast at 12 h, so that recording is lost past the limit while the stream
continues — the deliberate trade.

The settings (title aside) are inherited from the 16:9 reference through
`conf/vertical_template.json` + `_inherit`, resolved at load time, so a tag or description
change on the main feed reaches the Shorts without copying anything.

---

## The 8h10m rotation

YouTube only archives a live stream of **less than 12 hours**; past that, the recording may not be
captured at all. So every `ROTATE_HOURS` + `ROTATE_MINUTES` (8 h 10 m) the publisher is stopped, the
broadcast closes and is saved as a recording, and a new broadcast is started under a new URL.

**Why 8h10m and not 8h.** Cutting at exactly 8 h produced recordings *just under* 8 hours, because
YouTube loses time turning a live stream into a video (measured over five broadcasts: 0.6 to 2.3
minutes). The ten-minute margin puts the saved recording clearly over 8 h instead of a little under,
and still leaves nearly four hours inside the 12 h limit.

The rotation clock follows the **broadcast**, not the process. Restarting the streamer does not
hand the running broadcast another eight hours — which it used to, producing a 12 h 08 m broadcast
that YouTube refused to archive.

### The order that makes it work

    kill ingest  →  YouTube closes and saves the recording  →  wait ~3 min
                 →  CREATE AND BIND the next broadcast  →  start ingest  →  YouTube goes live

The broadcast must exist and be **bound before ingest starts**. YouTube's auto-start fires when
ingest *arrives* at the stream the broadcast is bound to; bind afterwards and that moment has
passed, so the broadcast sits in `ready` forever and manual transitions are refused precisely
because it is set to auto-start. Getting this backwards cost 19 minutes of dark air once.

In the log, this is `PREPARE:` appearing **before** `publisher up`.

Expect about five minutes of downtime per rotation: ~3 minutes of deliberate silence plus YouTube's
bring-up. The last 25 recordings measured 8h01m–8h10m each, with a start-to-start cycle of about
8 h 08 m.

---

## What YouTube does, and what needs the API

This is the single most misunderstood part of the project, including by its own documentation until
September 2026.

| Step | Who does it | Needs the API? |
|---|---|---|
| Stop the broadcast at the cut | YouTube (`enableAutoStop`) | **no** |
| Save and archive the recording | YouTube | **no** |
| Start the broadcast when ingest arrives | YouTube (`enableAutoStart`) — **but only if one is already bound** | — |
| **Create and bind the next broadcast** | `bin/yt_api.py` (`liveBroadcasts.insert` + `bind`) | **YES** |

YouTube **retired automatic broadcast creation in 2020**, and it was proven here on 2026-09-05: six
minutes of clean ingest against a dark channel produced nothing. So the Data API is **load-bearing
on every single cut**, and a dead OAuth credential means the channel goes dark at the next rotation.

`mode=native` in `log/rotation_history.log` therefore means only "YouTube's auto-start took the
broadcast we had already created live, without needing the `ensure-live` fallback". It never means
the API was optional.

Because of that, `stream.sh` now **refuses to cut** when the API cannot create a successor and stays
live instead — see [Troubleshooting → A rotation was refused](Troubleshooting).

---

## What watches what

Two launchd jobs, and **both are required**:

| Job | What it does |
|---|---|
| `com.user.cctv-stream` | the streamer: reader, publisher, rotation clock, log housekeeping |
| `com.user.cctv-monitor` | the watchdog: pulls a frame from the public stream every `CHECK_INTERVAL` |

The watchdog's decision table:

| What it sees | What it does |
|---|---|
| `OK` | nothing |
| `BLACK` / `FROZEN` / `MISMATCH` for `FAIL_SECONDS` (90 s) | restarts the publisher |
| `OFFLINE` for `OFFLINE_SECONDS` (5 min) | asks the API to bring the channel back (`ensure-live`) |
| `UNKNOWN`, `FETCHFAIL`, `NOGOLDEN`, `NOCONFIG`, `ERROR` | **nothing.** A failed lookup is not a fault. After `BLIND_SECONDS` it checks with the API instead of yt-dlp |

Both directions are covered: the streamer watches the watchdog's heartbeat and restarts it if it
goes stale (launchd revives a job that *exits*, not one that *hangs*), and the watchdog brings the
channel back if the streamer cannot.

There is also a **camera watcher**: every 30 seconds it probes port 554, and if the camera has moved
it re-discovers it via ONVIF and rewrites `log/cam_ip` and `CAM_URL`. The reader follows on its next
reconnect.

There are deliberately **no notifications**. This Mac is unattended, so nothing may depend on a
human noticing anything: every failure path retries, and `bin/status.sh` is the one surface a human
reads.

---

## The transport layer

Every retry above retries the **application**: ffmpeg, ONVIF discovery, the OAuth probe. Not one of
them ever touched the network interface, which is why the 2026-09-18 outage — DNS and the local link
lost while the host stayed awake — was outside the reach of all of them. `stream.sh` now starts
`bin/net_watch.sh` alongside the reader, and it is the missing bottom of the rule "every failure path
retries".

It probes once every `NET_CHECK_EVERY` (30 s) and classifies the transport as exactly one of
`OK / NOLINK / NOGW / NOWAN / NODNS`, then — only after `NET_FAIL_SAMPLES` (3) consecutive failures
and inside a rate limit (`NET_MIN_ACTION_INTERVAL`, `NET_MAX_ACTIONS_PER_HOUR`) — climbs a ladder:
re-assert DNS → re-assert DHCP → power-cycle the wireless radio. The decision is a pure function of
the state, the failure count and the rate-limit counters, so the whole escalation policy is tested in
microseconds without touching a network. It never notifies (that is the
[external watchdog](External-Watchdog)'s job), never power-cycles a network service, and never
reorders the service list. Transitions and actions go to `log/net_events.log`, which records
transitions rather than every probe, so it survives an outage that `stream.log`'s in-place trim would
erase.

The intent is **LAN primary, Wi-Fi backup**: wired is first in the service order, so it becomes the
primary path by itself the moment it holds a real lease. `bin/status.sh` prints which interface is
actually carrying the traffic and warns when that is not the intended primary — right now it does,
because the wired adapter has no carrier and the traffic is on Wi-Fi.

---

## Where settings come from

1. **`conf/stream.env`** — every tunable, and the stream key. It is *sourced* by the scripts, not
   exported, so any value a subprocess needs is passed explicitly (that is what `bin/lib.sh` is for).
2. **`conf/broadcast_template.json`** — the broadcast's own configuration (title, description, tags,
   category, language, privacy, latency). It is **enforced** onto every new broadcast and re-checked
   every 30 minutes, because a new broadcast inherits almost nothing and tags in particular do not
   carry over.
3. **`conf/playlist.txt`** — the shuffled music order, regenerated by `bin/shuffle_playlist.sh`.

When a `docs/*.md` page and `conf/stream.env.example` disagree, **the config wins**. The docs were
reconciled to the config on 2026-09-16.

---

## What is deliberately not automated

- **The OAuth token, while the app is in "Testing".** Google expires it after 7 days and the renewal
  needs a human at a terminal. Publishing the consent screen to "In production" removes this
  entirely and needs no Google verification — see [Getting started](Getting-Started).
- **The camera's bitrate.** The firmware accepts encoder writes and ignores them; the delivered
  stream is fixed at roughly 2.3 Mbit/s and 14 fps whatever it is told. The denoise and sharpen
  filters exist to compensate for that starved source.
- **Dual stream.** No field for it exists in the YouTube API, so it can be neither read nor set. It
  is recorded as a soft, manual item and reported as one quiet line by `bin/status.sh`.
