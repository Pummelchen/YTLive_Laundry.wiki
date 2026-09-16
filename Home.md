# YTLive_Laundry Wiki

A shop CCTV camera in Bengkong, Batam, streamed 24/7 to YouTube from a Mac. macOS-only
operational system: zsh scripts plus stdlib-only Python drive ffmpeg from an ONVIF camera into an
8h03m broadcast rotation, with a second process watching the public stream and repairing it.

**Live channel:** <https://www.youtube.com/@ternaklaundrybengkong>

## Start here

| Page | What it is |
|---|---|
| **[Project Tracker](Project-Tracker)** | Open work, owner decisions, and what was just fixed. Updated after every push. |
| [Full audit, 2026-09-16](https://github.com/Pummelchen/YTLive_Laundry/blob/main/AUDIT/2026-09-16-full-audit.md) | Read-only audit of the whole repository, with evidence and measurements. |

## Repository documentation

The repository documents itself; these are the pages that matter most:

| Document | Contents |
|---|---|
| [`README.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/README.md) | What it is, how to run it, the rules that cost the most to learn |
| [`docs/architecture.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/architecture.md) | The two-process design, the filter chain, the watchdogs |
| [`docs/rotation.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/rotation.md) | The 8h03m rotation, recording verification, the bind-before-ingest invariant |
| [`docs/youtube.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/youtube.md) | The API, the OAuth token, broadcast configuration, thumbnails |
| [`docs/operations.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/operations.md) | Day to day: control, the smoke test, disk and logs |
| [`docs/camera.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/docs/camera.md) | The camera: what it really does, and how it is found |
| [`AGENTS.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/AGENTS.md) | The one instruction file, including the traps |

## Three facts that are easy to get wrong

1. **The YouTube Data API is required for every rotation.** `prepare_broadcast()` creates and binds
   the next broadcast on every cut, before any ingest flows. YouTube retired automatic broadcast
   creation in 2020 and does not create one when ingest arrives at a bare stream key. A dead OAuth
   token therefore means the channel goes dark at the next rotation — the stream keeps running and
   the current segment's recording is still saved, but nothing can create its successor.
2. **The 7-day OAuth expiry is a "Testing" behaviour, and it costs nothing to escape.** Publishing
   the consent screen to "In production" removes it, and an *unverified* published app works for its
   own account. Verification is only needed to remove the warning screen for other users. See T-01.
3. **The shipped configuration wins over the documentation.** When `conf/stream.env.example` and a
   doc disagree, the config is right. The audit corrected a large amount of drift in September 2026.
