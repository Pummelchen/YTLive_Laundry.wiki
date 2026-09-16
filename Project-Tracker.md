# YTLive_Laundry — Project Tracker

Single source of truth for open work. Updated after every push to `main`.

| | |
|---|---|
| **Repository** | <https://github.com/Pummelchen/YTLive_Laundry> (public) |
| **Channel** | <https://www.youtube.com/@ternaklaundrybengkong> |
| **Latest audit** | [2026-09-16 full audit](https://github.com/Pummelchen/YTLive_Laundry/blob/main/AUDIT/2026-09-16-full-audit.md) |
| **Audit fixes landed in** | [`df233ca`](https://github.com/Pummelchen/YTLive_Laundry/commit/df233ca) (38 files, +1834/−286) and [`3066ea6`](https://github.com/Pummelchen/YTLive_Laundry/commit/3066ea6) |
| **Deployed version** | **1.0** — what `ternak-macbook` runs today. **2.0 is published and ready**; deploying it is T-22. |
| **Releases** | [`v2.0`](https://github.com/Pummelchen/YTLive_Laundry/releases/tag/v2.0) (latest) and [`v1.0`](https://github.com/Pummelchen/YTLive_Laundry/releases/tag/v1.0) — source archives + `.sha256`, see [Releases](#releases) |
| **Last updated** | 2026-09-16 |

**Legend** — Pri: `P0` release/live-safety, `P1` correctness, `P2` hardening, `P3` tidy.
Status: `OPEN`, `BLOCKED` (needs the owner), `DONE`, `ACCEPTED` (deliberate, no action).

Reminder from `AGENTS.md`: the **shipped configuration wins over the docs**; when a doc and
`conf/stream.env.example` disagree, the config is right and the doc needs editing.

---

## Releases

Source archives only — nothing is compiled. Built and published by [`release.sh`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/release.sh);
notes live in `docs/release-notes-vX.Y.md`. To switch versions, unpack the archive over the
install directory and re-run `./install.sh`; no git history is involved.

| Version | Tag | Commit | Archive | SHA-256 | What it is |
|---|---|---|---|---|---|
| **2.0** *(latest)* | [`v2.0`](https://github.com/Pummelchen/YTLive_Laundry/releases/tag/v2.0) | `3ae8157` | `YTLive_Laundry-2.0-source.tar.gz` (784 KB) | `8dd48754b723ddceca57b0238de0f9470d42fcb2317fcd84aceb774e7a3ce613` | The 2026-09-16 audit fixes. **Deploy this.** |
| **1.0** | [`v1.0`](https://github.com/Pummelchen/YTLive_Laundry/releases/tag/v1.0) | `fd8698f` | `YTLive_Laundry-1.0-source.tar.gz` (704 KB) | `0598e068bbc50ce85e51dbd8f1e56595300e53b205cbd46f31ebcb5b16c8a642` | The code that was live on `ternak-macbook` on 2026-09-16. Rollback target; contains the two publisher-killing bugs. |

Both verified by downloading the published asset and running `shasum -a 256 -c`. Neither contains
`MP3/` (328 MB, byte-identical in git at the same tag) nor `backup/`.

    shasum -a 256 -c YTLive_Laundry-2.0-source.tar.gz.sha256
    mkdir -p ~/Downloads/YTLive && tar -xzf YTLive_Laundry-2.0-source.tar.gz -C ~/Downloads/YTLive

**Production is not on either release yet** until someone deploys it — see T-22.

---

## Needs the owner (cannot be done in code)

| ID | Pri | Item | Why it matters | Status |
|---|---|---|---|---|
| T-01 | **P0** | Publish the OAuth consent screen to **"In production"** (unverified). Console → APIs & Services → OAuth consent screen → Audience → Publishing status → *Publish app*. Do **not** submit for verification. Then re-run `bin/yt_api.py auth`. | This is the *only* real fix for the 7-day refresh-token expiry. Verification is **not** required — an unverified published app works for its own account behind one click-past warning. Without it a human must re-authorise every 7 days or the channel goes dark at the next rotation. | BLOCKED |
| T-21 | **P0** | Shop CCTV footage (incl. a 20 s clip **with audio**, `log/combined.flv`) plus camera stills and the shop's LAN/egress IPs are in the **public** git history. Decision 2026-09-16: **accept and document**, do not rewrite history. | Permanent, publicly clonable footage. A history rewrite is the only removal, and it is irreversible — the owner declined it. | ACCEPTED |
| T-22 | **P0** | **Deploy 2.0 to `ternak-macbook`.** Production still runs 1.0, which contains both publisher-killing bugs. | The releases are published and verified, but nothing pushes to the streamer — deploying is an explicit rsync + `./install.sh`. Until that happens the fixes exist only in git and in the archive. | OPEN |
| T-02 | P1 | Consider rotating the YouTube stream key. | The key itself was **never** committed (verified), so this is precautionary, not remedial. Only matters if the accepted exposure is judged material. | BLOCKED |
| T-09 | P1 | Camera/ONVIF is unauthenticated on the LAN (`:8899`, no auth) and WS-Discovery trusts any responder, which can redirect the public video source. | A LAN attacker can reboot or reconfigure the camera, read the stream, or substitute their own video. Needs a VLAN/credentials, not code. | BLOCKED |
| T-10 | P2 | Full Disk Access is granted to `/bin/zsh`. | TCC keys on the binary, so every script and every postinstall run from zsh inherits full-disk access, for the whole account, and it outlives this project. A signed wrapper would be narrower. | BLOCKED |

---

## Open — code

| ID | Pri | Item | Evidence | Status |
|---|---|---|---|---|
| T-06 | **P1** | API quota can exceed 10,000 units/day (worst case **10,290**), driven by `ENFORCE_EVERY=1800` re-enforcing a field that will not persist. A `403 quotaExceeded` does not stop anything and can take the channel dark at a rotation. | `AUDIT/2026-09-16-full-audit.md` §5 | OPEN |
| T-08 | **P1** | Suspected: a slow publisher restart can trip `enableAutoStop` and fragment the 8 h VOD, and `refresh_broadcast_clock` only runs every 300 s so the rotation loop can hold a stale clock for up to 5 min. | `stream.sh:708-711`, `:690` | OPEN |
| T-12 | P2 | `verify_pending_vods` de-duplicates against `rotation_history.log`, trimmed to ~100 lines, so a lost VOD can drop out of the retried set. | `stream.sh:379-381`, `:420-443` | OPEN |
| T-13 | P2 | `status.sh` reports disk *usage*, not free space. `stream.sh`'s `housekeep` now warns below 200 MB, but the health page still cannot. | `status.sh:73-75` | OPEN |
| T-14 | P2 | `bin/preflight.sh` hardcodes `$HOME/Downloads/YTLive` with no `BASE` override, and every entry point defaults to that path — a checkout in another directory silently inspects the wrong tree. | `preflight.sh:2`, `stream.sh:12` | OPEN |
| T-15 | P2 | `bin/cam_config.py` indexes `sys.argv` with no arity check; `bin/onvif_probe.py` takes camera credentials on argv (world-readable in `ps`). | `cam_config.py:81,86`; `onvif_probe.py:8-9` | OPEN |
| T-16 | P3 | `pkill -f` patterns (`ffmpeg.*rtmp`, `zsh.*yt_monitor.sh`) can match an unrelated same-UID process. | `yt_monitor.sh:190`; `stream.sh:82` | OPEN |
| T-17 | P3 | Duplicated WS-Discovery code in `find_cam.py` and `camscan.py` despite `cam_ip.py` claiming one implementation. | `find_cam.py:7`, `camscan.py:19` | OPEN |
| T-18 | P3 | No CI. `.github/` does not exist; only GitHub's dynamic CodeQL (Python) runs. The new `tests/` suite (84 checks) is not run by anything automatic. | `AGENTS.md` Gates | OPEN |
| T-19 | P2 | `await_broadcast` runs in a backgrounded subshell that snapshots `$PUBPID`; its `kill -9 "$PUBPID"` can target a stale or recycled pid if the watchdog restarted the publisher in the meantime — and conversely can miss the live one, making the ingest bounce a no-op. Suspected race, not observed. | `stream.sh:555-558` (pre-audit numbering) | OPEN |
| T-20 | P2 | The monitor writes its heartbeat only *after* a check completes, so a single `yt_check.py` run slower than `MONITOR_STALE` (600 s) lets `check_monitor` kill a healthy watchdog. The reverse of the guard's intent. | `stream.sh:74-86`, `yt_monitor.sh:131` | OPEN |

---

## Done

| ID | Item | Where |
|---|---|---|
| D-01 | Monitor classified `NOGOLDEN`/`NOCONFIG`/`ERROR` as a bad picture and killed a healthy publisher forever. Moved to the never-act arm. | `yt_monitor.sh`; `tests/t02` |
| D-02 | `conf/golden.jpg` could never be bootstrapped (zsh `-nt` is false against a missing file), so every check said `NOGOLDEN`. | `yt_monitor.sh`; `tests/t03` |
| D-03 | `yt_api.py token` trusted a hardcoded 7-day countdown. It now **probes** the credential (`probe_refresh_token`), reports `LIVE/DEAD/UNKNOWN`, and keeps the countdown advisory. `token --offline` for `--no-net`. | `yt_api.py`; `tests/t04` |
| D-04 | `save_creds()` created the token file 0644 and chmod'd afterwards — a window on a credential that grants control of the channel. Now 0600 from the first byte. | `yt_api.py`; `tests/t04` |
| D-05 | The false "the API is a FALLBACK" comment (corrected in code by `9a8d458` but never in the comment) replaced with the accurate account: the API is load-bearing on every cut. | `stream.sh`; all docs |
| D-06 | A rotation with no usable API now **refuses to cut and stays live** instead of guaranteeing a dark channel. `ROTATE_WITHOUT_API`, `ROTATE_API_RETRY`, `ROTATE_BLOCKED_UNTIL`. | `stream.sh`; `tests/t05` |
| D-07 | `cam_ip_watcher` rewrote `conf/stream.env` after a DHCP move but left the in-memory `CAM_URL` stale, so the per-start snapshot failed and the filler degraded to a colour frame. | `stream.sh` |
| D-08 | No disk-space check anywhere; `housekeep` now warns below 200 MB free. | `stream.sh` |
| D-09 | `smoke_test.sh` passed on `{"status":"ERROR"}` because it grepped only for `"status"`. It now judges the status. | `smoke_test.sh` |
| D-10 | `install.sh` aborted on a fresh clone (no `conf/stream.env`) before writing the LaunchAgents; the empty-`YT_KEY` check matched only a one-character key; the FDA probe used a fixed, spoofable world-writable `/tmp` path; `conf/yt_oauth.json` was never `chmod`'d. | `install.sh` |
| D-11 | `cam_reboot.py` rebooted the camera merely on import. Everything moved into `main()`. | `cam_reboot.py` |
| D-12 | `shuffle_playlist.sh` silently ignored a raised `ROTATE_HOURS` (sourced, not exported) and wrote a too-short playlist when `ffprobe` was missing. Now fails loudly. | `shuffle_playlist.sh` |
| D-13 | No automated test of runtime behaviour existed. Added a credential-free harness: `tests/` with 5 files and **84 checks**. | `tests/` |
| D-14 | 40+ documentation claims contradicted the code (`CORR_MIN`, `LOG_MAX_BYTES`, `ENC_BITRATE`, `aac_at`, `enableAutoStop`, `MODE="copy"`, `ROTATE_GRACE`, a phantom `--host` flag, a non-existent install bundle, …). All corrected, and every doc now explains *why* the old text was wrong so the history is not lost. | `README.md`, `docs/*`, `AGENTS.md`, `.gitignore` |
| D-15 | `YT_TOKEN_TTL_DAYS` never reached `yt_api.py` at all — `conf/stream.env` is sourced, not exported, and `yt_api_call` did not pass it. Now exported in the example *and* passed explicitly in `lib.sh`. | `lib.sh`, `conf/stream.env.example` |
| D-16 | `AGENTS.md`'s line counts, `set -u` claim, monitor-`*` behaviour, fresh-clone behaviour and OAuth trap were all stale or wrong. Reconciled with the code, and two new traps added: the API-is-required account and the dead-knobs list. | `AGENTS.md` |
| D-17 | **Version 1.0 frozen.** The code that was live in production (`fd8698f`) is tagged `v1.0` and snapshotted in `backup/1.0/` — 41 files, everything tracked except `MP3/`, `SHA256SUMS`-verified and **proved byte-identical to the commit** by `git hash-object` against `git rev-parse fd8698f:<path>` (41/41). `backup/1.0/MANIFEST.md` also records the defects that version contains. Not a release: no artifacts, no Release page. | `backup/` |
| D-18 | **Both releases published.** `v1.0` and `v2.0` now exist as GitHub Releases with a source archive and a `.sha256` beside it, built from the tag by `release.sh` and verified by downloading the published asset and running `shasum -c`. Identity is established: `VERSION` at the root is authoritative and the build fails when it disagrees with the tag. `RELEASE.md` Part 2 states what a release here is and overrides §1.6's `-macos-arm64` naming. | `release.sh`, `VERSION`, `CHANGELOG.md`, `docs/release-notes-v1.0.md`, `docs/release-notes-v2.0.md` |

---

## Standing facts worth remembering

- **The API is required for every rotation.** `prepare_broadcast()` creates and binds the next
  broadcast on every cut. YouTube's automatic broadcast creation was retired in 2020 and a
  controlled test on 2026-09-05 (six minutes of clean ingest against a dark channel) produced
  nothing. `mode=native` in the rotation history only means "autoStart took the broadcast we had
  already created live".
- **What YouTube does do without the API:** `enableAutoStop` closes and archives the broadcast when
  ingest stops (~9 s), so a cut still saves that segment's VOD.
- **The rotation is healthy.** Last 25 archived broadcasts all exceed 8 h (28,885–29,003 s);
  cycles average 8h07m55s; downtime averages ~5 min; 3 h 57 m inside the 12 h archive limit.
