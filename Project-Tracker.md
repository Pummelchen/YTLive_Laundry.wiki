# Project tracker

Standard: [Task table standard](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-32 | Move the datacenter side to a Hetzner Singapore VPS and port the streamer to Linux (v3.0). | Improvement | Architecture | L | Parked | here | Design is in [`docs/v3-datacenter-plan.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/v3-datacenter-plan.md) — proposal only; it needs the macOS-only rule in `AGENTS.md` revisited, and its sizing rests on this streamer's measured CPU (`MacBookAir7,2`, macOS 12.7.6, load ~5). **Revive when the shop MacBook is replaced or dies**, or if the shop's power/network situation changes enough to justify a VPS. Nothing is blocked by parking it: the streamer is healthy on 2.10 with a wired LAN, an armed dead-man signal and an off-host watchdog. |
| T-24 | Correct the camera's lens distortion. | Improvement | Camera | S | Parked | here | Revive when the laundry CCTV Mac is replaced: the verified filter (`lenscorrection=cx=0.5:cy=0.5:k1=-0.06:k2=0`) costs an estimated 27–39% of one core on the dual-core i5-5250U this streamer actually has. Recipe and measurements are on [Lens correction](Lens-Correction). |
