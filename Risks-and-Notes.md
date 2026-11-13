# Risks and notes

Context this page carries because nothing else does: recorded incidents and
decisions that were accepted rather than fixed. Nothing here is open work.

## The 2026-09-18 transport loss

At **10:19:54Z** the streamer `ternak-macbook` lost its network — DNS and its own LAN — 5 h 14 m into
an 8 h 10 m segment (last broadcast `3Cnxr6fTrWk`; Tailscale's last contact `10:20:00Z`). The shop's
own uplink stayed up — its public egress IP answered ICMP 10/10 at ~5 ms — so this was **not an ISP
outage**. It was recorded for a day as **host loss**: a momentary mains interruption while the lid was
shut, after which a closed-lid Mac slept on battery and nothing woke it. The machine's own records
falsify that. `kern.boottime` was still Mon Aug 31 01:55:19 2026 (uptime 19 days), so there was no
reboot, no panic and no login window; the console user was `user` and both LaunchAgents were loaded. A
`pmset -g log` window covering 09-12 → 09-19 holds **zero** Sleep/Wake lines and **zero** AC/battery
transitions. The host was **awake and logging** 640–760 lines per hour throughout, with `nodename nor
servname provided` for YouTube and no answer from the camera on its own LAN (`192.168.1.3` on 554, no
ONVIF responder). This was a **transport loss with the host alive**. The channel stayed dark
**~19 h 26 m** (the network returned 09-19 ~05:00Z; first successor broadcast `D9kF4Rf9uPU` live
**05:46:12Z**, current stable `ycAbb2G_Q2U` live **08:06:55Z**), not the 10 h 23 m first recorded.

Two false leads belong in the record because both looked like evidence. A bare `*.panic` glob in
`bin/forensics.sh` injected an unmatched-glob error into the report on a healthy host (fixed in 2.4),
and the sleep theory fit the owner's account — a closed lid, a brief power blip — while the boot time
and the empty `pmset` window contradicted it. The lesson that outlives the incident: read the host's
own records before writing a cause.

This is the failure the standing **"no notifications — every failure path retries"** rule could not
cover as recorded: every retry loop retried the *application* layer (ffmpeg, ONVIF discovery, the
OAuth probe) and none of them ever touched the interface. 2.4 adds that missing bottom layer,
`bin/net_watch.sh` (see [How it works](How-It-Works)). The
[external watchdog](External-Watchdog) remains the deliberate, documented exception — it runs off the
streamer and is the only component permitted to notify a human.

## Accepted risk — public git history

On 2026-09-16 the owner **accepted**, rather than rewrote, the fact that shop CCTV footage (a 20 s
clip *with audio*, `log/combined.flv`) and camera stills are in this repository's **public** git
history, along with the shop's LAN and egress IPs. A history rewrite is the only removal and it is
irreversible. It is not a task; it is recorded here so the decision stays deliberate. Background: §3 of
the [archived 2026-09-16 audit](https://github.com/Pummelchen/YTLive_Laundry/blob/d603fdcf92dff17bfb7aa770562b04b84e37e71d/AUDIT/2026-09-16-full-audit.md).

## Nothing is written on either feed (2026-11-13)

Until this date both offline cards carried three lines of Indonesian copy — "LAUNDRY BUKA 24 JAM -
TETAP BEROPERASI / Kamera CCTV akan kembali dalam beberapa jam" and a WIB timestamp — that an agent
had written on 2026-10-27 and recorded as an operator request. **The operator had never authorised a
word of it.** On 2026-11-13 at 07:14 WIB the camera left the LAN and both feeds went on publishing
that promise next to a clock frozen at 07:14: a claim about a return nobody could schedule, on a
channel where every other word is deliberate.

The rule is now permanent and lives in the repository's `AGENTS.md`: **a card may show the shop, it
may not speak for the shop.** The offline card is the last good camera frame (dimmed for 16:9, on
the black Shorts canvas for the 9:16), with no text, no timestamp and no caption; any message,
caption, overlay or title card on either feed needs an explicit instruction from the operator,
recorded in `AGENTS.md` or `CHANGELOG.md` — never an inference from an earlier session's prose. The
regression test (`tests/t17`) fails if either card draws text, and it is the one check in the suite
that guards content rather than behaviour.

## 2026-11-13 — a camera off the LAN, a six-minute power cut, and a silent watchdog

On 2026-11-13 the camera left the LAN at **07:14 WIB** (no ARP, no ping, no listener on 554 or on
the ONVIF port anywhere in `192.168.1.0/24`) and came back at **09:09 WIB on a new address**,
`192.168.1.22`. In between, at **08:49**, the shop lost mains power for about six minutes: the
router went with it, the MacBook rode it out on its battery, the channel was dark **08:51 -> 09:02**,
and YouTube saved the segment it closed. The transport watchdog brought the network back by itself.

Two things from that morning belong here rather than in a task list:

- **The Shorts stayed dark for 18 minutes after everything else recovered** because
  `log/vertical.live_ok` still named the broadcast YouTube had stopped — the liveness poll is
  skipped while that id matches, so it never re-asked. Fixed in 2.12: a publisher start clears the
  confirmation. The full sequence is in the repository's `docs/2026-11-13-outage.md`.
- **The off-host watchdog sends no email by operator decision.** It runs with
  `WATCH_ALERT_MODE="file"`: every signal is evaluated and the message it *would* send is written to
  `/var/ytlive-watchdog/alerts/*.eml`, and nothing leaves the host. That is deliberate — do not
  "restore" the mail path without being asked. The consequence for an operator is blunt: **silence
  from the watchdog host is not evidence that the channel is fine.** `yt_watchdog.py status` is the
  only way to read what it decides.
