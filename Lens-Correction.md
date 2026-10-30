# Lens correction (known fix, deliberately deferred)

The camera's lens is a cheap wide-angle and it shows **barrel distortion**: straight lines bow
outward, most visible at the left and right borders and along the ceiling/wall junction. It is a
fixed optical property of the lens — no camera setting changes it, and it does not drift over time.

**We know exactly how to fix it, and we are not doing it yet.** The streamer — an Intel
Core i5-5250U from 2015 with 2 physical cores — has no CPU to spare, and the correction is a
serial, single-threaded step in the live filter chain. This page records the whole finding so the
work can be picked up the day the CCTV Mac is replaced. Deferred until the CCTV Mac is replaced; recorded here rather than in a tracker.

---

## The fix

One filter, `lenscorrection`, inserted into the camera branch of the filter chain in
`bin/stream.sh`:

```
lenscorrection=cx=0.5:cy=0.5:k1=-0.06:k2=0
```

In the current chain it would go right after the crop:

```
[1:v]crop=1920:1080:0:0,lenscorrection=cx=0.5:cy=0.5:k1=-0.06:k2=0,hqdn3d=3:2:4:4,...
```

### Rules learned by testing, not by reading the docs

- **`k1` must be negative.** A positive `k1` makes barrel distortion *worse* and starts sampling
  outside the source frame, so the filter begins painting the fill colour at the borders.
- **With a negative `k1`, the fill colour is never used.** We confirmed this by rendering the same
  correction twice with different `fc` values and comparing the bytes — the outputs were identical.
  The filter only ever samples *inside* the frame, so **no crop and no zoom are needed** and the
  framing is unchanged. Do not add a `scale`/`crop` pair to "hide the corners"; there is nothing to
  hide, and it only costs you scene.
- `k2` refines the extreme corners. `cx`/`cy` matter if the lens centre is not the exact image
  centre — worth trying before raising `k1`.

### Strength versus field of view

Straightening barrel geometry pushes outer-edge content outward, so the frame tightens slightly.
This is optics, not a limitation of the filter — every lens-correction tool does it.

| `k1` | loses at left/right edges | loses at corners | verdict |
|---|---|---|---|
| -0.01 | 0.25% | 0.5% | nearly a no-op at normal viewing size |
| **-0.04** | **1.0%** | **2.0%** | visible fix, minimal framing change |
| **-0.06** | **1.5%** | **3.0%** | good middle ground |
| -0.08 | 2.0% | 4.0% | machine column clearly straighter |
| -0.10 | 2.5% | 5.0% | about the practical limit before you lose scene |

**`k1=-0.20` is too strong for this lens** — it visibly yanks the shop content inward.

---

## Why it is deferred: CPU

Every figure below is measured at 1080p/30 fps, single-threaded (the feed now runs 20 fps; the
per-frame costs are what matter):

| Filter | ms per frame | already running? |
|---|---|---|
| `hqdn3d=3:2:4:4` | 9.17 | yes |
| `unsharp=5:5:0.7` | 6.14 | yes |
| `lenscorrection` k1=-0.06 | **3.15** | no |
| `lenscorrection` k1=-0.10 | **3.25** | no |

Two findings decide this:

1. **`lenscorrection` is not multi-threaded.** Running it with 1, 2 and 4 filter threads gave 6.88 s,
   6.96 s and 7.36 s of real time — more threads is slightly *worse*. Its entire cost lands on one
   core, as a serial step the frame cannot pass until it is done.
2. **The correction is cheap in isolation and expensive on this machine.** It costs about a third of
   what `hqdn3d` already costs, but the streamer is a 2015 dual-core already running ffmpeg at
   ~237% CPU, with a load average near 5 on 4 threads and only ~34% idle. Scaling the measured
   3.15 ms/frame to that chip gives roughly **9–13 ms per frame, or 27–39% of one core**,
   continuously — against a 33 ms per-frame budget at 30 fps. It fits on paper and not with
   confidence in practice.

Those timings were taken on the operator's Apple M2, **not** on the streamer. Benchmarking the live
box means loading a real-time encoder, which risks dropping frames on air — so the definitive
number can only be taken in a maintenance window, or after the hardware is replaced.

---

## When a stronger Mac arrives

1. Add `LENS_K1` to `conf/stream.env` with a default of `0` (off), and thread it into the camera
   branch in `bin/stream.sh`. A knob, not a hard-coded filter, so it can be reverted without
   editing code while on air.
2. Measure on the real machine before trusting it: watch the frame counter in `log/progress.txt`
   for stalls, and `bin/status.sh` for the stall verdict.
3. If it does not fit, there is an obvious trade available: **`hqdn3d` costs about 3× what lens
   correction does.** Softening it (for example `3:2:4:4` → `2:1:2:2`) pays for the correction
   several times over. That denoise setting is aggressive in its own right and is likely costing
   real detail, so it is worth revisiting on its own merits.

---

## Reference images

The before/after frames used to choose `k1` were generated locally while investigating this and are
**deliberately not committed** — they are CCTV frames of the shop with customers and staff visible,
and this wiki is public. They are easy to regenerate: pull one 1080p frame from the live stream and
apply the filter above at several `k1` values. Do not open a second RTSP connection to the camera to
do it, as a cheap camera can cap concurrent sessions and dropping the reader glitches the broadcast;
take the frame from the YouTube side instead.

**See also:** [How it works](How-It-Works)
