# Updating and rollback

Every version is a **source archive** — there is nothing to compile and no binary to sign. A
rollback is therefore a download, not a dig through git history.

---

## Where versions live

| Source | How | When to use it |
|---|---|---|
| A **release** | [Releases](https://github.com/Pummelchen/YTLive_Laundry/releases) — a `.tar.gz` plus a `.sha256` | you want a known-good, checked version, or you are rolling back |
| **git** | `git fetch && git checkout v2.0` | you are working on the code |

`VERSION` at the repository root is the only version declaration, and `CHANGELOG.md` is the record
of what changed. `release.sh` refuses to build a release whose `VERSION` disagrees with its tag.

Archives never contain:

- **`conf/stream.env`** — your stream key. Gitignored, never committed.
- **`conf/yt_oauth.json`** — your OAuth refresh token. Same.
- **`MP3/`** — the 328 MB music library. It is byte-identical in git at every tag:
  `git checkout v2.0 -- MP3`, or copy it from your existing install.
- **`backup/`** — the frozen snapshots of older deployed versions.

They do contain a generated `README-ARCHIVE.txt` explaining all of the above, `LICENSE`, and
`VERSION`.

---

## Which version is which

| Version | What it is |
|---|---|
| **2.0** | the September 2026 audit fixes. **Deploy this.** |
| **1.0** | the code that was running on `ternak-macbook` on 2026-09-16. The rollback target — and it contains both publisher-killing bugs described in its release notes. |

Full details, including the checks that were and were not run for each, are in the release notes on
the Releases page and in `docs/release-notes-vX.Y.md` in the repository.

---

## Deploying an update

**Back up two things first.** Your stream key and OAuth token survive an unpack — they are not in the
archive — but these three **are** in the archive and will be overwritten:

```bash
cd ~/Downloads/YTLive
mkdir -p ~/ytlive-backup
cp conf/broadcast_template.json ~/ytlive-backup/          # your captured reference
cp conf/thumbnail.*             ~/ytlive-backup/ 2>/dev/null   # your adopted thumbnail, if any
cp conf/stream.env conf/yt_oauth.json ~/ytlive-backup/    # paranoia: also copy the credentials
```

Then unpack and gate the new version **before** starting it:

```bash
shasum -a 256 -c YTLive_Laundry-2.0-source.tar.gz.sha256    # must say OK
tar -xzf YTLive_Laundry-2.0-source.tar.gz -C ~/Downloads/YTLive

cd ~/Downloads/YTLive
tests/run.sh                 # 84 checks, no credentials needed
bin/smoke_test.sh            # exit 0 = safe to restart

# restore anything you had customised
cp ~/ytlive-backup/broadcast_template.json conf/ 2>/dev/null
cp ~/ytlive-backup/thumbnail.* conf/ 2>/dev/null

./install.sh                 # reinstalls binaries/agents and rebuilds the playlist; does not start
```

Stop the old version before unpacking if it is running, and read the restart section below. To
restore your own broadcast reference over the shipped one:

```bash
cp ~/ytlive-backup/broadcast_template.json conf/
```

### If the install is already a git checkout

`ternak-macbook` is one: its tree is a checkout of this repository on `main`. Checking out the tag
is cleaner than unpacking an archive, because everything that must survive is **untracked** and so
cannot be touched — `log/`, `conf/stream.env`, `conf/yt_oauth.json`, `conf/golden.jpg`. Only
`conf/broadcast_template.json` is tracked *and* locally modified, so preserve that one first:

```bash
cd ~/Downloads/YTLive
cp conf/broadcast_template.json ~/ytlive-backup/
git fetch --tags origin
git checkout v2.0
cp ~/ytlive-backup/broadcast_template.json conf/
tests/run.sh && bin/smoke_test.sh
./install.sh
```

Then confirm you are actually on the release with `git rev-parse HEAD` (it must match the tagged
commit), as well as the checks below.

### Restarting after an update

```bash
launchctl unload ~/Library/LaunchAgents/com.user.cctv-stream.plist
launchctl unload ~/Library/LaunchAgents/com.user.cctv-monitor.plist
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-stream.plist
launchctl load -w ~/Library/LaunchAgents/com.user.cctv-monitor.plist
bin/status.sh
```

The rotation clock follows the **broadcast**, so a restart does not give the running broadcast
another eight hours. But a restart *does* drop the RTMP session briefly, so prefer to update right
after a rotation rather than in the middle of one — check `log/rotation_history.log`, or wait until
`bin/status.sh` shows a recently-started broadcast.

Verify afterwards: `bin/status.sh` should show both jobs running, a moving frame counter, a recent
heartbeat, `probe: LIVE`, and `LIVE` from YouTube. Then watch one rotation go through before you
walk away — `grep ROTATE log/stream.log`.

---

## Rolling back

Exactly the same procedure with the older archive. Because the archives are self-contained and the
credentials are never in them, switching is:

```bash
shasum -a 256 -c YTLive_Laundry-1.0-source.tar.gz.sha256
tar -xzf YTLive_Laundry-1.0-source.tar.gz -C ~/Downloads/YTLive
cd ~/Downloads/YTLive
tests/run.sh || true         # 1.0 has no tests/ suite; this will simply not be there
bin/smoke_test.sh
./install.sh
# then restart both agents as above
```

Two warnings specific to going back to **1.0**:

1. It contains the two defects that can kill a healthy publisher (the watchdog treating
   `NOGOLDEN`/`NOCONFIG`/`ERROR` as a bad picture, and `conf/golden.jpg` never being creatable). Read
   `docs/release-notes-v1.0.md` before running it for any length of time.
2. Its own `docs/` and `AGENTS.md` describe the rotation **incorrectly** — they claim YouTube
   creates the next broadcast by itself and that the API is only a fallback. It is not. If you are
   working on the code, use the docs from 2.0.

---

## If you keep a copy checked out

```bash
git fetch --tags
git checkout v2.0            # or v1.0
git status                   # must be clean before you trust it
```

`backup/1.0/` in the repository holds the same 1.0 tree as plain files, with `SHA256SUMS` and a
`MANIFEST.md`, for when you want to read or diff a deployed version without checking anything out.

---

## Building a release (maintainers)

```bash
./release.sh --version 2.0 --tag v2.0                  # dry run: build and verify, upload nothing
./release.sh --version 2.0 --tag v2.0 --publish --latest
```

`release.sh` exports the tagged tree, proves every file hash-matches the tag, runs the syntax gate
and the `tests/` suite **from the archive**, writes the `.sha256`, substitutes the digest into
`docs/release-notes-vX.Y.md`, publishes, and then verifies the published release by downloading its
checksum. It refuses to publish a tag that is not on the remote, because `gh release create` would
otherwise invent the tag from the default branch.

Before tagging: bump `VERSION`, add a `CHANGELOG.md` entry and a `docs/release-notes-vX.Y.md`, and
read [`RELEASE.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/RELEASE.md) — this
repository's own release standard.
