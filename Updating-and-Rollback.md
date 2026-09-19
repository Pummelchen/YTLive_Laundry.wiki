# Updating and rollback

Every version is a **source archive** — there is nothing to compile and no binary to sign. A
rollback is therefore a download, not a dig through git history.

---

## Where versions live

| Source | How | When to use it |
|---|---|---|
| A **release** | [Releases](https://github.com/Pummelchen/YTLive_Laundry/releases) — a `.tar.gz` plus a `.sha256` | you want a known-good, checked version, or you are rolling back |
| **git** | `git fetch && git checkout v2.4` | you are working on the code |

`VERSION` at the repository root is the only version declaration, and `CHANGELOG.md` is the record
of what changed. `release.sh` refuses to build a release whose `VERSION` disagrees with its tag.

Archives never contain:

- **`conf/stream.env`** — your stream key. Gitignored, never committed.
- **`conf/yt_oauth.json`** — your OAuth refresh token. Same.
- **`MP3/`** — the 328 MB music library. It is byte-identical in git at every tag:
  `git checkout v2.4 -- MP3`, or copy it from your existing install.
- **`backup/`** — the frozen snapshots of older deployed versions.

They do contain a generated `README-ARCHIVE.txt` explaining all of the above, `LICENSE`, and
`VERSION`.

---

## Which version is which

| Version | What it is |
|---|---|
| **2.4** | the transport layer (`bin/net_watch.sh`) and the corrected record of the 2026-09-18 outage — a transport loss with the host awake, not a power/sleep event. **Deploy this.** |
| **2.3** | host forensics (`bin/forensics.sh`) and a `pmset` hardening you can verify (`bin/harden-host.sh`). |
| **2.2** | the external watchdog: it runs off the streamer and emails when the channel goes dark. |
| **2.1** | the installer fixes — `install.sh` could not complete and installed the wrong `yt-dlp`. First deployed and verified 2026-09-17 04:00 WIB. |
| **2.0** | the September 2026 audit fixes. |
| **1.0** | the code that was running on `ternak-macbook` on 2026-09-16. The rollback target — and it contains both publisher-killing bugs described in its release notes. |

Full details, including the checks that were and were not run for each, are in the release notes on
the Releases page and in `docs/release-notes-vX.Y.md` in the repository.

---

## Deploying an update

### Pre-flight: scan the machine before you touch it

**Do this first, every time.** On 2026-09-17 a deploy was run without it and the rollback reported
success while leaving the machine's tooling broken — see the lesson below.

`install.sh` writes **outside** the project directory, so you need to know what it will do to the
machine before you let it:

```bash
# which pythons exist, and which one install.sh will actually pick
echo "PATH resolves python3 to: $(command -v python3)  ($(python3 -V 2>&1))"
for p in /usr/local/bin/python3 /opt/homebrew/bin/python3 \
         /Library/Frameworks/Python.framework/Versions/*/bin/python3 /usr/bin/python3; do
  [ -x "$p" ] && printf '  %-58s %s\n' "$p" "$("$p" -V 2>&1)"
done

# the yt-dlp the monitor depends on, and whether it still works
ls -l ~/.local/bin/yt-dlp
~/.local/bin/yt-dlp --version
~/.local/bin/yt-dlp --no-warnings --print '%(id)s' \
  'https://www.youtube.com/@ternaklaundrybengkong/live'      # must print a video id
```

**If `command -v python3` is not the newest Python on the box, stop.** `install.sh` trusts PATH
order, so an old system Python makes pip install an old yt-dlp — and then symlinks it over the
working one. Note what `~/.local/bin/yt-dlp` points at before you start.

### Back up the machine, not just the tree

Your stream key and OAuth token survive an unpack — they are not in the archive — but these **are**
in the archive and will be overwritten:

```bash
cd ~/Downloads/YTLive
mkdir -p ~/ytlive-backup
cp conf/broadcast_template.json ~/ytlive-backup/          # your captured reference
cp conf/thumbnail.*             ~/ytlive-backup/ 2>/dev/null   # your adopted thumbnail, if any
cp conf/stream.env conf/yt_oauth.json ~/ytlive-backup/    # paranoia: also copy the credentials
```

**And back up what `install.sh` writes outside the project**, because restoring the tree does
**not** restore any of it:

```bash
cp -a ~/.local/bin          ~/ytlive-backup/dot-local-bin        # it ln -sf's yt-dlp here
cp -a ~/Library/LaunchAgents ~/ytlive-backup/LaunchAgents
cp -a ~/Library/Logs/YTLive  ~/ytlive-backup/Logs-YTLive 2>/dev/null
```

`install.sh` also runs `pip install --user yt-dlp`, which lands in `~/Library/Python/<ver>/`, and
writes a temporary FDA-probe plist. None of that is covered by a `cp -a` of the project directory.

Then unpack and gate the new version **before** starting it:

```bash
shasum -a 256 -c YTLive_Laundry-2.4-source.tar.gz.sha256    # must say OK
tar -xzf YTLive_Laundry-2.4-source.tar.gz -C ~/Downloads/YTLive

cd ~/Downloads/YTLive
tests/run.sh                 # 627 checks, no credentials needed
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
git checkout v2.4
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

**Also verify the tooling, not just the jobs.** A deploy can report success while leaving the
machine unable to check the picture:

```bash
~/.local/bin/yt-dlp --version
~/.local/bin/yt-dlp --no-warnings --print '%(id)s' \
  'https://www.youtube.com/@ternaklaundrybengkong/live'   # must print a video id, not an ERROR
tail -3 log/monitor.log                                    # must NOT say "lookup failing"
cat log/monitor.heartbeat                                  # must start with an epoch and "OK"
```

> **Why this section exists.** On 2026-09-17 a deploy ran `install.sh` against the wrong Python. It
> installed a stale `yt-dlp` (2025.10.14, too old to parse YouTube's live page) and `ln -sf`'d it
> over the working one. `install.sh` then failed on an unrelated bug, the rollback restored the
> project tree, and it **printed "rollback done" while the monitor was left blind** — because the
> damage was outside the tree, where nothing had been backed up. The stream itself never stopped,
> which is exactly what made it easy to miss. Hence: scan the machine first, back up the machine,
> and check the tooling afterwards.

### There is no email notification, and that is deliberate

A deploy is an **attended** operation: run the pre-flight, read it, watch the deploy.

A remote monitor that polled `ternak-macbook` over SSH and emailed progress every minute was tried
and then **retired**. It twice reported the wrong thing — it called a deploy that had rolled back
"PUBLISHING", and it raised a false "never started" alarm — because it inferred what was happening
from momentary snapshots taken over the network rather than from the result. That is a design
flaw, not a bug to patch.

`bin/deploy-release.sh` already knows the real outcome, locally: the exit code, the verification
result and whether the rollback was clean. **If notifications are ever wanted, put them inside that
script** rather than polling it from another machine.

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
git checkout v2.4            # or v1.0
git status                   # must be clean before you trust it
```

`backup/1.0/` in the repository holds the same 1.0 tree as plain files, with `SHA256SUMS` and a
`MANIFEST.md`, for when you want to read or diff a deployed version without checking anything out.

---

## Building a release (maintainers)

```bash
./release.sh --version 2.4 --tag v2.4                  # dry run: build and verify, upload nothing
./release.sh --version 2.4 --tag v2.4 --publish --latest
```

`release.sh` exports the tagged tree, proves every file hash-matches the tag, runs the syntax gate
and the `tests/` suite **from the archive**, writes the `.sha256`, substitutes the digest into
`docs/release-notes-vX.Y.md`, publishes, and then verifies the published release by downloading its
checksum. It refuses to publish a tag that is not on the remote, because `gh release create` would
otherwise invent the tag from the default branch.

Before tagging: bump `VERSION`, add a `CHANGELOG.md` entry and a `docs/release-notes-vX.Y.md`, and
read [`RELEASE.md`](https://github.com/Pummelchen/YTLive_Laundry/blob/main/RELEASE.md) — this
repository's own release standard.
