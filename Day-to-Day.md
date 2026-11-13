# Day-to-day

Everything here is run from the project directory, `~/Downloads/YTLive`. Nothing needs `sudo`.

---

## Is it healthy?

```bash
bin/status.sh              # the whole picture, one page; every line is OK / WARN / FAIL
bin/status.sh --no-net     # same, but skips the YouTube API calls
```

`bin/status.sh` is the only place that answers "is it healthy", and it covers everything that can
fail **silently**: both launchd jobs, the moving frame counter, the watchdog's heartbeat age, the
OAuth probe, what YouTube thinks is live, the camera on port 554, free disk, recent rotations,
configuration drift and the recording tally.

What each section means:

| Section | Healthy looks like | If not |
|---|---|---|
| launchd jobs | both `com.user.cctv-stream` and `com.user.cctv-monitor` running | a job that is "loaded but not running" will be restarted by launchd; one that is not loaded needs `launchctl load -w` |
| publisher | `pushing to YouTube (frame 1234 -> 1268)` | a stuck counter means `ffmpeg` is alive but nothing is coming from the camera — see [Troubleshooting](Troubleshooting) |
| watchdog heartbeat | `checked 12s ago, last status: OK` | older than 600 s means the watchdog is hung and the streamer will restart it |
| host hardening | `harden-host.sh --check` prints `PASS SleepDisabled`, `N/A autorestart` and `NOTE`/`PASS` for the sudoers rule | an `N/A` is this hardware's limit (`autorestart` is unsupported), a `FAIL` on the rule means `sudo bin/harden-host.sh --go` has not been run |
| OAuth token | `"probe": "LIVE"` | `DEAD` means no rotation until `bin/yt_api.py auth` |
| YouTube says | `"status": "LIVE"` | `OFFLINE` on a running streamer is the thing the watchdog exists to fix |
| ingest health | `OK  {"status": "GOOD" ...}` — YouTube's own verdict on the ingest | a `WARN` with `ADVISORY` is a note, not a fault: the audio bitrate is deliberately 384 kbps against YouTube's recommended 128 (the page says so). A `FAIL` is YouTube reporting an `error`-severity ingest issue — the reason is quoted verbatim |
| camera | `192.168.1.3:554 reachable` | the stream shows the text-free still card; see the camera section below |
| disk | `12 GB free` | below 200 MB the streamer starts warning too |
| rotation history | `last 10 rotations: all succeeded` | read the last few lines |
| recordings | `N recordings saved and reviewable, none lost` | a `MISSING` means a segment ran past 12 h and YouTube never archived it. From 2.11 a `short` (published under the 8h00m floor) or `gone` (published, then unavailable) recording is a separate `FAIL` with the id and duration — the cut-time verdict is optimistic, YouTube trims the head afterwards, and the second read 24 h later is what catches it |
| network transport | `transport OK`, traffic on the intended primary | a `WARN` means traffic is not on the intended primary (wired) or the classifier is not `OK`; see the network section |

---

## The network

`bin/status.sh` prints a `=== network transport ===` section and warns when the traffic is not on the
intended primary — wired first, Wi-Fi as the backup. The streamer also runs its own transport
watchdog, started by `stream.sh`:

```bash
bin/net_watch.sh status   # one screen: state, route, resolvers, wired vs wifi, intent vs reality
bin/net_watch.sh once     # probe once; prints OK/NOLINK/NOGW/NOWAN/NODNS, exit 0 iff OK
```

It probes every `NET_CHECK_EVERY` (30 s) and, after three consecutive failures and inside a rate
limit, re-asserts DNS, then DHCP, then power-cycles the wireless radio. It never power-cycles the
wired service and never reorders the service list. To suspend its actions while you work on the
machine, write a future epoch deadline:

```bash
date -v+1H +%s > log/net_hold     # take no action until then
```

After a network outage, read `log/net_events.log` first: it records every transition and every repair
action on an append-only timeline that survives an outage longer than `stream.log`'s trim window.
`log/net_state` holds the last classification.

---

## Watch it work

```bash
tail -f log/stream.log        # the streamer: rotations, publisher restarts, watchdog
tail -f log/monitor.log       # the watchdog: what it pulled from YouTube and what it decided
tail -f log/publisher.log     # ffmpeg's stderr (quiet: -loglevel error)
tail -f log/reader.log        # the camera -> local UDP hop
```

launchd's own stdout/stderr live outside the project, in `~/Library/Logs/YTLive/`.

The two lines that tell you a rotation went well:

    PREPARE: {"status":"READY", ...}      <- the NEXT broadcast was created and bound
    publisher up (pid 12345)              <- and only now does ingest start

`PREPARE` appearing **before** `publisher up` is the invariant that makes the whole thing work.
Reversed, the broadcast sits in `ready` forever and the channel stays dark.

---

## Force a rotation right now

```bash
touch log/rotate_now
grep ROTATE log/stream.log | tail -20
```

A rotation cuts the current broadcast so YouTube closes and archives it, waits ~3 minutes, then
starts the next one under a new URL. Expect about five minutes of downtime. A rotation is refused
if one happened within `ROTATE_MIN_INTERVAL` (15 min) — that floor exists to stop the watchdog and
the rotation from killing each other in a loop.

**If the API is not usable the rotation is refused and the stream stays up.** That is deliberate:
a lost recording is better than a dark channel, because darkness needs a human anyway. You will
see `REFUSED` in `log/stream.log`, and `bin/yt_api.py token` will tell you why. Set
`ROTATE_WITHOUT_API="yes"` only if you would rather cut and go dark.

---

## Reshuffle the music

```bash
bin/shuffle_playlist.sh
```

Rebuilds `conf/playlist.txt` from everything in `MP3/`, reshuffling several passes so the list is
longer than one broadcast. It takes effect at the next publisher start. To get a fresh order at
**every** restart, set in `conf/stream.env`:

    RESHUFFLE_ON_START="yes"

The shuffle refuses to write a playlist it cannot measure — if `ffprobe` is missing or a track is
unreadable it stops with an error rather than writing a short list that would kill the publisher
mid-broadcast.

---

## Change a setting

All tunables live in **`conf/stream.env`**, which is *sourced* by the scripts:

```bash
$EDITOR conf/stream.env
launchctl unload ~/Library/LaunchAgents/com.user.cctv-stream.plist
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-stream.plist
```

Useful ones:

| Setting | Default | What it does |
|---|---|---|
| `ROTATE_HOURS` + `ROTATE_MINUTES` | `8` + `3` | the cut period. 8h10m so the *saved recording* clears 8 h; YouTube will not archive a stream past 12 h |
| `MODE` | `crop` | `crop` streams the top panel of the camera's 3-up composite; `encode` letterboxes the whole tall frame |
| `ENC_BITRATE` | `6800k` | upload bitrate for the publisher's `h264_videotoolbox` encode |
| `OUT_FPS` | `30` | output frame rate (the camera delivers ~14 fps, so frames are duplicated) |
| `STALL_TIMEOUT` | `30` | restart the publisher if the output frame counter has not moved for this long |
| `CHECK_INTERVAL` | `20` | seconds between watchdog checks of the public stream |
| `CORR_MIN` | `0.15` | how far the picture may drift from `conf/golden.jpg` before it counts as wrong |
| `FAIL_SECONDS` | `90` | seconds of *sustained* bad picture before the watchdog acts |
| `OFFLINE_SECONDS` | `300` | seconds of confirmed darkness before the watchdog tries to bring the channel back |
| `YT_TITLE_FMT` | (hashtags) | only used when creating a broadcast before a reference exists |
| `YT_TOKEN_TTL_DAYS` | `7` | the advisory Testing-mode countdown. **Set `0` once the OAuth app is published** |
| `LOG_MAX_BYTES` | `524288` | per-log cap, trimmed in place |

`conf/stream.env.example` documents every one of them and marks the few that are **read by no
code** (`FILLER`, `SRC_FPS`, `ENC_FPS`, `FPS_MODE`, `SNAP_INTERVAL`, `CAM_LINK_TIMEOUT`) so you
do not tune something that does nothing.

> `conf/stream.env` is the source of truth. Where a `docs/*.md` page disagrees with it, **the
> config wins**.

---

## Stop, start, restart

```bash
# stop everything
launchctl unload ~/Library/LaunchAgents/com.user.cctv-stream.plist
launchctl unload ~/Library/LaunchAgents/com.user.cctv-monitor.plist

# start everything
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-stream.plist
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-monitor.plist
```

Stopping the streamer stops the ingest but **does not** end the broadcast: YouTube's auto-stop does
that when the stream stops arriving, and the recording is saved. If you restart within a minute or
so, the same broadcast usually carries on.

While it is stopped, do not leave the watchdog running — it will try to bring the channel back.
Stop both, or stop only the streamer and accept the watchdog's `ensure-live` attempts.

### The Shorts feed is off, and switching it back on

`com.user.cctv-vertical` is **unloaded since 2026-11-13** ("until further notice") and
`conf/vertical.env` says `VERT_ENABLED="no"`. Off is deliberately two steps, because either one
alone is not enough:

```bash
sed -i '' 's/^VERT_ENABLED=.*/VERT_ENABLED="no"/' ~/Downloads/YTLive/conf/vertical.env
launchctl unload -w ~/Library/LaunchAgents/com.user.cctv-vertical.plist
```

Switched off this way, nothing brings it back: `bin/vertical.sh` exits on the config, the
watchguard's recovery pass skips the label, and `install.sh --start` leaves the agent out of its
list. **A missing `com.user.cctv-vertical` is not a fault to repair** — read the config before
loading it, or you will silently reverse the decision. To switch it back on, reverse both steps
(`VERT_ENABLED="yes"`, `launchctl load -w …`); the feed prepares its own broadcast on start.

Stopping it ends the ingest, so YouTube closes the Shorts broadcast within seconds and saves that
segment's recording, exactly like a rotation.

---

## The YouTube API commands

```bash
bin/yt_api.py status             # what YouTube thinks is live, as JSON
bin/yt_api.py token              # probe the credential: LIVE / DEAD / UNKNOWN, exit 0/1/2
bin/yt_api.py token --offline    # the day countdown only, no network
bin/yt_api.py prepare            # create + bind the next broadcast, ready for ingest to start it
bin/yt_api.py ensure-live        # idempotent: if nothing is live, create + bind + go live
bin/yt_api.py auth               # one-time OAuth device flow (needs a terminal, not a pipe)
```

Broadcast configuration — `conf/broadcast_template.json` is the **enforced reference**. A new
broadcast inherits almost nothing, and tags in particular do not carry over, so this is what keeps
the title, description, tags, category, language and privacy intact across every rotation:

```bash
bin/yt_api.py capture            # adopt what is live now as the reference
bin/yt_api.py verify             # 0 = matches, 1 = drifted (names what differs), 2 = no reference
bin/yt_api.py enforce            # apply the reference and retry until it matches
```

The streamer re-checks every `ENFORCE_EVERY` (30 min) and repairs drift by itself.

> **Editing settings in YouTube Studio?** The drift check treats a Studio edit as drift and reverts
> it. Move the reference aside first:
> ```bash
> mv conf/broadcast_template.json conf/broadcast_template.json.held   # enforcement OFF
> # ... edit in Studio, wait for it to appear (the API lags) ...
> cp conf/broadcast_template.json.held conf/broadcast_template.json
> bin/yt_api.py capture                                              # adopt the change
> ```

Two commands are **destructive** and you should not run them casually:

```bash
bin/yt_api.py end                # ENDS the broadcast YouTube is serving right now
bin/yt_api.py ensure-live        # creates and deletes broadcasts while it works
```

---

## Thumbnails

```bash
bin/yt_api.py thumbnail conf/thumbnail.jpg     # adopt a file as the golden thumbnail and apply it
bin/yt_api.py thumbnail --check                # is the live thumbnail actually ours?
bin/yt_api.py pick-thumbnail <videoId> 1       # adopt YouTube's own suggested frame
bin/yt_api.py frame-thumbnail <videoId>        # or grab a frame from the video itself
```

The golden thumbnail is re-applied and verified at every rotation, and compared against **YouTube's
render** of it rather than the source file. When a broadcast becomes a video YouTube sometimes
throws the thumbnail away and offers three suggestions instead; the streamer waits `THUMB_DELAY`
(1 h) and adopts one only if the video still has the auto-pick. Nothing overwrites a thumbnail you
chose deliberately.

---

## The camera

```bash
bin/cam_ip.py                    # resolve the camera's address (--onvif to force discovery)
bin/camscan.py                   # find cameras on the LAN (ONVIF + port sweep)
bin/onvif_probe.py <host>        # pull RTSP URLs from an ONVIF camera
bin/cam_config.py get            # what the camera has been TOLD (not what it delivers)
bin/cam_time.py get              # the camera's own clock and timezone
bin/cam_time.py set WIB-7        # set it (NTP on, no DST) - see the note below
bin/cam_reboot.py                # reboot the camera
```

**The clock burned into the picture is an hour fast, and it cannot be fixed.** The camera renders
UTC+8 on a UTC+7 island, so every viewer sees a time an hour ahead. `bin/cam_time.py set WIB-7` is
accepted by the camera and read straight back — and the on-screen time does not move, exactly like
the encoder settings it also ignores. The camera's UTC clock is correct and NTP-synced, so nothing
downstream depends on the display. Do not spend time on it; it is recorded in the repository's
`docs/camera.md`.

The camera is on DHCP. A background watcher probes port 554 every 30 s and re-discovers it via
ONVIF when it stops answering, rewriting `log/cam_ip` and `CAM_URL` — so a moved camera repairs
itself within a minute. Force it by hand with `bin/cam_ip.py --onvif` if you are impatient.

`bin/cam_config.py` reports the camera's configuration, and this firmware **accepts encoder writes,
reports them back correctly, and ignores them** — the delivered stream stays at ~2.3 Mbit/s and
14 fps whatever the bitrate setting says. Do not tune the camera expecting an effect.

To probe the camera directly, stop the reader first: it holds the only RTSP session, and this camera
is unreliable with two.

```bash
pkill -f 'ffmpeg.*rtsp://'        # reader_loop reconnects on its own in ~2s
ffprobe -rtsp_transport tcp -i "rtsp://$(bin/cam_ip.py)/live/ch00_0"
```

---

## Disk and logs

Logs are capped and **trimmed in place, on the same inode** rather than rotated — `ffmpeg` holds an
append-mode file descriptor on `publisher.log`, so renaming the file would leave it writing to an
unlinked inode forever. `log/progress.txt` is deliberately never trimmed: `ffmpeg` writes it at a
fixed offset, and it is truncated at each publisher start instead.

    log/                        runtime state (gitignored)
    log/stream.log              the streamer
    log/monitor.log             the watchdog
    log/publisher.log           ffmpeg stderr
    log/reader.log              the camera hop
    log/rotation_history.log    one line per rotation: mode, seconds to live, ids
    log/vod_status              one line per broadcast: was the recording saved?
    log/broadcast_started       "<id> <epoch>" — the rotation clock follows the broadcast, not the process
    log/rotating                epoch deadline; the watchdog stands down until then
    log/rotate_now              touch this to force a rotation
    log/monitor.heartbeat       the watchdog writes here; the streamer watches it
    log/heartbeat.log           the streamer's pushes to the watchdog host (one line per push)
    conf/heartbeat.token        the shared dead-man secret: 600, gitignored, never on a command line
    log/cam_ip                  the resolved camera address
    log/golden.jpg? -> conf/golden.jpg   the watchdog's reference frame

Which recordings actually survived — the whole point of cutting at 8 h:

```bash
tail -5 log/vod_status
grep -c ' ok ' log/vod_status       # saved and reviewable
grep -c ' MISSING ' log/vod_status  # ran past 12h, never archived
```

Which path each rotation took:

```bash
tail -10 log/rotation_history.log
```

`mode=native` means YouTube's auto-start took the already-bound broadcast live without needing the
`ensure-live` fallback. It does **not** mean the API was optional — the next broadcast is created
and bound by the API on every single cut.
