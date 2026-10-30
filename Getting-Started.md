# Getting started

This is the operator's guide. It assumes you have a Mac, an ONVIF camera and a YouTube channel
you can stream to. There is no installer for the camera and nothing to compile.

**The project must live at `~/Downloads/YTLive`.** macOS protects `~/Downloads`, and a launchd
background job has no window to ask for permission there — so it needs Full Disk Access, and the
paths in `install.sh` and `bin/preflight.sh` assume exactly that directory. A copy anywhere else
will not start.

---

## 1. What you need first

| Thing | Where to get it |
|---|---|
| A Mac that stays on | macOS only: the scripts use `launchctl`, `caffeinate`, `stat -f`, `plutil`, `nc -G`, `sed -i ''` |
| An ONVIF camera on the LAN | the default config expects `192.168.1.x`, RTSP main stream at `/live/ch00_0` |
| A YouTube channel you own | with live streaming enabled |
| The channel's **stream key** | YouTube Studio → Go Live → Stream settings |
| An OAuth client for the YouTube Data API | <https://console.cloud.google.com/apis/credentials> — see step 3 |

The camera is never trusted to be at a fixed address: it is on DHCP, so the project re-discovers it
and rewrites its own config when it moves.

---

## 2. Install

```bash
mkdir -p ~/Downloads/YTLive
cd ~/Downloads/YTLive
# clone the repository
./install.sh
```

`install.sh` downloads static `ffmpeg`/`ffprobe` into `~/.local/bin`, installs `yt-dlp` with pip,
puts `~/.local/bin` on your `PATH`, rebuilds the music playlist, and writes four LaunchAgents
(16:9 stream, 9:16 Shorts, monitor, camera scanner). It needs no `sudo`, and it is safe to re-run.

It also **creates `conf/stream.env` and `conf/vertical.env` from their examples if missing** — a
fresh clone has neither, because both hold stream keys and are gitignored. The Shorts config
ships disabled (`VERT_ENABLED="no"`), so the second feed stays off until its key is pasted in.
It installs but does not start.

Then grant Full Disk Access, which you must do by hand once:

> System Settings → Privacy & Security → Full Disk Access → **+** → <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> → `/bin/zsh`

`install.sh` probes for this with a temporary LaunchAgent and **refuses `--start` until it
passes**. If the probe fails, nothing is broken — grant access and re-run.

### Optional: verify the downloads

`install.sh` fetches unpinned "latest" ffmpeg builds over TLS and verifies nothing unless you tell
it what to expect. If you have trusted digests:

```bash
FFMPEG_SHA256=<sha256 of ffmpeg.zip> FFPROBE_SHA256=<sha256 of ffprobe.zip> ./install.sh
```

With no digest it says plainly in its output that it verified nothing. It never claims a check it
did not do.

---

## 3. Put the stream key in, and authorise the API

```bash
cp conf/stream.env.example conf/stream.env     # only if install.sh did not already
$EDITOR conf/stream.env
```

Set at least:

    YT_KEY="xxxx-xxxx-xxxx-xxxx-xxxx"     # YouTube Studio > Go Live > Stream settings

Then authorise the YouTube Data API. **This is not optional** — nothing else can create a
broadcast, so without it the channel cannot rotate:

```bash
bin/yt_api.py auth
```

It prints a short code and asks you to open <https://google.com/device> on any device, then
pastes the client id and secret from the Google Cloud console:

1. <https://console.cloud.google.com/apis/credentials> → enable **YouTube Data API v3**
2. Create Credentials → OAuth client ID → application type **TVs and Limited Input devices**
3. OAuth consent screen → **publish the app ("In production")** — see below
4. Then run `bin/yt_api.py auth` and paste the id and secret

### About the 7-day token

While the OAuth consent screen's publishing status is **"Testing"**, Google expires the refresh
token after **7 days** — and the command that renews it needs a human. **Publishing the app to
"In production" removes that expiry, and Google verification is NOT required**: an unverified
published app still works for its own account, with one "Google hasn't verified this app → Advanced
→ Go to app" warning to click past and a 100-user cap that does not matter for one channel.

**Do not submit for verification.** Just publish it. Re-run `bin/yt_api.py auth` afterwards,
because a token issued while Testing keeps its 7-day life.

If you cannot publish, you must re-run `bin/yt_api.py auth` before day 7. Check where you stand at
any time — this **probes** the credential rather than guessing:

```bash
bin/yt_api.py token              # {"status": "OK", "probe": "LIVE", ...}   exit 0 fine, 1 soon, 2 dead
bin/yt_api.py token --offline    # the day countdown only, no network; used by status.sh --no-net
```

---

## 4. Start it

Both jobs are required. The streamer pushes; the watchdog watches the public stream and repairs it.

```bash
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-stream.plist
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-monitor.plist
```

Or, having already run `install.sh`:

```bash
./install.sh --start
```

---

## 5. Check it worked

```bash
bin/status.sh
```

One page, and it is the single place that answers "is it healthy": both launchd jobs, whether the
frame counter is moving, the watchdog's heartbeat age, the OAuth probe, what YouTube itself thinks
is live, the camera on port 554, free disk, recent rotations, config drift against
`conf/broadcast_template.json`, and the recording tally. Every line starts with `OK`, `WARN` or
`FAIL`.

```bash
bin/status.sh --no-net     # skip the YouTube API calls; everything else is local and instant
```

What you are hoping for: both jobs running, `pushing to YouTube (frame N -> N+k)`, a recent
heartbeat, `probe: LIVE`, and `LIVE` from YouTube.

The stream takes a few minutes to appear publicly — YouTube does not bring a broadcast up the
instant ingest arrives. Watch it settle in the log:

```bash
tail -f log/stream.log
```

You are looking for `PREPARE:` **before** `publisher up`, and then `LIVE:`.

---

## 6. Before you ever restart it

```bash
tests/run.sh          # 856 checks; needs no camera, network, ffmpeg or credentials
bin/smoke_test.sh     # syntax/AST plus the real API commands and prepare --dry-run
```

`bin/smoke_test.sh` exits 0 only when it is safe to restart. It needs `conf/yt_oauth.json`, so it
cannot pass on a bare clone — that is expected, not a fault.

`tests/run.sh` also runs automatically in CI (`.github/workflows/ci.yml`, macOS runners) on every
push to `main` and on every pull request. `bin/smoke_test.sh` is deliberately **not** in CI because
it needs that credential, so it stays a by-hand gate — a green check does not cover it.

Both outages this project has had came from editing a path and validating everything except that
path. Run the gates.

---

Next: **[Day-to-Day](Day-to-Day)** for the commands you will actually use, and
**[Troubleshooting](Troubleshooting)** when something looks wrong.
