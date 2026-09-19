# Risks and notes

Context the [Project tracker](Project-Tracker) deliberately does not carry: recorded incidents and
decisions that were accepted rather than fixed. Nothing here is open work.

## The 2026-09-18 transport loss

At **10:19:54Z** the streamer `ternak-macbook` lost its network — DNS and its own LAN — 5 h 14 m into
an 8 h 03 m segment (last broadcast `3Cnxr6fTrWk`; Tailscale's last contact `10:20:00Z`). The shop's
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
