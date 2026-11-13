# YTLive Laundry — operator's guide

A shop CCTV camera in Bengkong, Batam, streamed 24/7 to YouTube from a Mac, cut every 8h10m so each
segment is archived as a watchable recording instead of being lost past YouTube's 12-hour limit.

**Live channel:** <https://www.youtube.com/@ternaklaundrybengkong> ·
**Code:** <https://github.com/Pummelchen/YTLive_Laundry>

This wiki is how you run it. The repository holds the design notes and the full history; the pages
here are the tasks in front of you.

---

## Quick start

```bash
# 1. install (once). The project must live at ~/Downloads/YTLive.
cd ~/Downloads/YTLive && ./install.sh

# 2. put your stream key in conf/stream.env, then authorise the YouTube API
bin/yt_api.py auth

# 3. start the jobs, and check
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-stream.plist
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-watchguard.plist
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-monitor.plist
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-camscan.plist
# the Shorts feed is OPTIONAL and OFF since 2026-11-13 - see Day-to-day before loading it
bin/status.sh
```

Four jobs are required (stream, watchguard, monitor, camscan); the fifth, `com.user.cctv-vertical`,
is the Shorts feed and is switched off at present. `bin/status.sh` is the single place that answers
**"is it healthy"** — run it first whenever anything looks wrong.

---

## The guide

| Page | Read it when |
|---|---|
| **[Getting started](Getting-Started)** | you are installing for the first time, or setting up the credentials |
| **[Day-to-day](Day-to-Day)** | you want the commands: health, logs, forcing a rotation, changing settings, camera tools |
| **[How it works](How-It-Works)** | you want to understand the two processes, the 8h10m cut, and what needs the API |
| **[Lens correction](Lens-Correction)** | you are wondering why the borders curve, or you have just replaced the CCTV Mac |
| **[Troubleshooting](Troubleshooting)** | the channel is dark, the picture is frozen, a rotation was refused, a recording is missing |
| **[External watchdog](External-Watchdog)** | you want to know what emails you when the channel goes dark, and how it decides |

---

## Three things that surprise people

**1. The YouTube Data API is not optional.** Every 8h10m the project must **create and bind the next
broadcast** before ingest starts. YouTube retired automatic broadcast creation in 2020, and it was
proven here in September 2026: six minutes of clean ingest against a dark channel produces nothing.
What YouTube *does* do by itself is stop the old broadcast and save the recording. So with a dead
OAuth credential, the current segment is still saved but no successor can be created — and the
streamer now **refuses to cut** in that case and stays live, because a dark channel needs a human
anyway. See [How it works](How-It-Works).

**2. The 7-day token expiry is a setting, not a limitation.** Google expires the refresh token every
7 days only while the OAuth consent screen's publishing status is **"Testing"**. Publishing it to
**"In production" removes that entirely, and Google verification is NOT required** — an unverified
published app still works for its own account behind one click-past warning. Do not submit for
verification. See [Getting started](Getting-Started).

**3. A frozen picture is a camera problem.** The camera and YouTube are separated by a local UDP
hop, precisely so a camera dropout never tears down the stream. The publisher keeps sending a
constant-frame-rate stream with the last good frame held over the top. Restarting things will not fix a camera;
[Troubleshooting](Troubleshooting) tells you what to check.

---

## Before you restart anything

```bash
tests/run.sh           # 977 checks; no camera, network, ffmpeg or credentials needed
bin/smoke_test.sh      # exit 0 means it is safe to restart
```

Both of this project's outages came from editing a path and validating everything except that path.
`bin/smoke_test.sh` needs `conf/yt_oauth.json`, so it cannot pass on a bare clone — that is expected.

---

## Where things are

    ~/Downloads/YTLive/            the project (must be exactly this path)
      bin/                         the scripts you run
      conf/stream.env              your settings and stream key  (gitignored)
      conf/yt_oauth.json           your OAuth token              (gitignored)
      conf/broadcast_template.json the enforced broadcast reference (16:9)
      conf/vertical_template.json  the 9:16 overrides (title only; inherits the above)
      conf/playlist.txt            the shuffled music order
      MP3/                         the music library
      log/                         runtime state and logs
      docs/                        design and operations notes
    ~/Library/Logs/YTLive/         launchd stdout/stderr
