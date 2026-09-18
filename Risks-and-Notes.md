# Risks and notes

Context the [Project tracker](Project-Tracker) deliberately does not carry: recorded incidents and
decisions that were accepted rather than fixed. Nothing here is open work.

## The 2026-09-18 host loss

At **10:19:54Z** the streamer `ternak-macbook` dropped off the network, 5 h 14 m into an 8 h 03 m
segment (last broadcast `3Cnxr6fTrWk`; Tailscale's last contact `10:20:00Z`). The shop's own uplink
stayed up — its public egress IP answered ICMP 10/10 at ~5 ms — so this was **host loss, not an ISP
outage**. **Leading cause: a mains interruption while the lid was shut, and nothing else fits as
well.** The owner confirmed the shop stayed open with power and wifi up, and that the MacBook's lid is
always closed and had streamed that way for days. What kept it awake was `caffeinate -ism` in
`stream.sh` — but `caffeinate -s`'s system-sleep assertion is valid **on AC only**, and lid-close
sleep is a separate assertion that none of those flags touch. So a *momentary* mains interruption is
enough: on battery with the lid shut the Mac sleeps at once, nothing wakes a closed-lid Mac, and it
stays dark until a human opens the lid. A hang, or a reboot to a login window where the user
LaunchAgents never start, remain possible; `bin/forensics.sh` (read-only, run before rebooting) and the
machine's own `pmset -g log` will settle it. The channel stayed dark **10 h 23 m** with nobody
notified.

This is exactly the failure the standing **"no notifications — every failure path retries"** rule
could not cover: a host that is off cannot retry. The [external watchdog](External-Watchdog) is the
deliberate, documented exception — it runs off the streamer and is the only component permitted to
notify a human.

## Accepted risk — public git history

On 2026-09-16 the owner **accepted**, rather than rewrote, the fact that shop CCTV footage (a 20 s
clip *with audio*, `log/combined.flv`) and camera stills are in this repository's **public** git
history, along with the shop's LAN and egress IPs. A history rewrite is the only removal and it is
irreversible. It is not a task; it is recorded here so the decision stays deliberate. Background: §3 of
the [archived 2026-09-16 audit](https://github.com/Pummelchen/YTLive_Laundry/blob/d603fdcf92dff17bfb7aa770562b04b84e37e71d/AUDIT/2026-09-16-full-audit.md).
