---
topic: perf
evidence: verified
---

# Clarity on the Mirror 1.1: what it takes to grade it, and what the first run found

**Status (2026-12-30): working.** Clarity v1 graded the Mirror 1.1 on both engines with 3 of 3 graded runs
each: web **D**, Vitro **C**. Getting there needed three options the frame's defaults don't give, and the run
turned up four Mirror 1.1 findings: Vitro never finishes the heavy reference dashboard, Android ignored the
first force-stop on Android 10, `adb reverse` over network adb shows nothing, and an approved adb computer
only stays in for the connection it was approved on.

Device: lululemon Studio Mirror 1.1 (`mirror_v1_1`, NXP i.MX8M Mini, 1944 MB RAM), stock Android 10, frame
1.1.7 (bundle installed from Home Assistant), app 1.3.0-beta.1 (`dev.glassworks.generic_android`, Vitro on).
Tools: `tools/perf/run.sh` from `main` at 9618854f, Debian 12 with Python 3.11.2, `adb` 1.0.41 and
`ffmpeg` with libx264. Test computer on wired Ethernet; the Mirror on Wi-Fi.
Starting state: the owner's Mirror, its own dashboard and sign-in, screen mode `presence` (set to `always`
for the run), camera privacy on (the reference cameras are the fake's, not the Mirror's).

## Question

The Mirror 1.1 had no published Clarity result. How does it grade on web and on Vitro, and does the runner
work on this frame as it is?

## How we got here

The run needs adb, and Network ADB on this panel only kept a computer in for the connection that was open
when it was allowed (see the adb finding below), so every run happened on one adb session that was never
dropped. The runner's defaults then failed at three points before the first graded run, each fixed with an
option; after that the web run's first graded run failed on a restart, and Vitro's heavy view never became
usable. The web run was repeated for a clean 3 of 3; the published web result is the repeat.

## What we tried

1. **Default package and activity** (2026-12-30, verified)
   ```
   $ tools/perf/run.sh --frame lululemon-mirror-1.1 ... --sf-check-only
   dev.glassworks.generic_android has no task on the device to read its activity from: start the app, or give --activity
   ```
   `frame.json` for this frame lists no app, so `--package` has to be given. The activity wasn't detected
   either, though the app was on screen (`mResumedActivity: dev.glassworks.generic_android/dev.glassworks.generic.Launcher`).
   `--package dev.glassworks.generic_android --activity dev.glassworks.MainActivity` works.

2. **`--ha-transport auto` over network adb** (2026-12-30, verified)
   ```
   SurfaceFlinger check failed: the check page drew no new frames on the app's layer (is it on screen,
   and the fake Home Assistant reachable: adb reverse up, or the LAN with --ha-transport lan?)
   ```
   `adb reverse` didn't fail here (unlike the original Mirror's Android 6), so `auto` kept it, but the page
   never drew. `--ha-transport lan` passed the same check (SurfaceFlinger reaches back 2100 ms, 126 frames).
   All graded runs used `lan`; camera video went `lan-udp`.

3. **WebRTC venv** (2026-12-30, verified): on stock Debian 12, `webrtcenv.py`'s `python3 -m venv` fails
   until `python3.11-venv` is installed. Not Mirror-specific.

4. **Restart in graded run 1 of the first web run** (2026-12-30, verified)
   ```
   Android ignored the force-stop (the app kept its process): restarting it with the app's own restart
   refstart 1: Android ignored the force-stop, and the app's own restart started no new process within 90 s
   ```
   The app is not a Device Owner and this is Android 10, so this isn't the Android 11 protected-package case
   in perf.md. It happened once: right after the runner's compile and engine switch, with 13 wake keys sent.
   Every later restart in both engines' runs (8 of 8) was `relaunched-by-system`. The repeat web run had no
   failure.

5. **Vitro, heavy reference dashboard** (2026-12-30, verified, 3 of 3 runs)
   ```
   heavy cameras, run 1 (detail): decoders 8 (c2.imx.avc.decoder), 0 flushes, 0 drains.
   heavy cameras, run 2 (detail): decoders 16 (c2.imx.avc.decoder), 0 flushes, 0 drains.
   heavy cameras, run 3 (detail): decoders 16 (c2.imx.avc.decoder), 0 flushes, 0 drains.
   heavy cameras over HLS, the fallback: run 1: first frame 2716 ms, 100 % shown; run 2: no frame; run 3: no frame.
   ```
   The view drew in about 0.35 s, then never became usable (300 s limit) in any run, so tap, updates,
   cameras, blocking and the dialog all failed. Web on the same panel and the same views opened 8 decoders
   per run and finished heavy (usable at about 30 s). The original Mirror (Qualcomm) finished heavy on Vitro.

7. **The i.MX AVC decoder's declared limits** (2026-12-30, verified, read over adb, nothing written)
   ```
   $ adb pull /vendor/etc/media_codecs_c2.xml
   <MediaCodec name="c2.imx.avc.decoder" type="video/avc" >
       <Limit name="size" min="48x48" max="1920x1088" />
       <Limit name="blocks-per-second" min="1" max="1036800" />
       <Limit name="concurrent-instances" max="32" />
       <Limit name="performance-point-1920x1080" value="120" />
       <Limit name="performance-point-1280x720" value="240" />
   ```
   Heavy's cameras (`tools/perf/page/tiers.json`) are one 720p and three 360p streams at 15 fps: about
   26 720p-frames a second against the decoder's 240, and 4 streams against 32 instances. Vitro opened 8
   decoders in run 1 (2 per camera) and 16 in runs 2 and 3, still under 32. In run 1 the cameras played
   (the HLS fallback showed 100 % of frames) and the view still never became usable. So the decoder's
   capacity doesn't explain the hang: it's in Vitro, and the decoders it doesn't release between views make
   runs 2 and 3 worse (no frames).

6. **Network ADB approvals** (2026-12-30, verified)
   ```
   $ adb connect 192.0.2.10:5556        # then Allow on Manage → Security
   $ adb devices                        # device
   $ adb shell cat /data/glassworks-pub/adb-result
   <id> ok allowed
   $ adb disconnect; adb connect 192.0.2.10:5556
   $ adb devices                        # unauthorized
   ```
   The agent's published `adb-keys` listed the new key, Manage listed it under Allowed computers, and it
   was still refused after a reconnect, a full reboot and the 1.1.7 frame bundle. This matches #2336 (ADB key
   folder owner and mode), which frame 1.1.8 ships; these runs were on 1.1.7. `su` (`/sbin/su`) refuses the adb shell, so the folder
   can't be checked or repaired from adb.

## Result

| Engine | Grade | Light | Typical, no camera | Typical, camera | Heavy | Restart |
|---|---|---|---|---|---|---|
| web | **D** (3 of 3) | tap 56 ms, opens 2.2 s, no blocking | tap 176 ms, blocks 1.8 s | tap 320 ms, blocks 3.6 s | tap 592 ms, blocks 25 s | 13.8 s |
| Vitro | **C** (3 of 3) | tap 64 ms, opens 0.25 s, no blocking | tap 56 ms, blocks 0.1 s | tap 136 ms, blocks 0.6 s, camera first frame 0.66 s | never usable (300 s), 3 of 3 | 4.1 s |

The original Mirror for reference: web E, Vitro B (provisional). Outside the heavy view, Vitro on the 1.1
opens views about twice as fast as the original Mirror's Vitro (0.25 s against 0.5 to 0.63 s). The Vitro grade is
held to C by the heavy view alone. The results are in [`../clarity/`](../clarity/report.md).

## How to reproduce

Read-only on the panel apart from what the runner itself changes and puts back (test hold, the Vitro switch,
the app's compile).

1. Network ADB on (Manage → Security). `adb connect <panel>:5556`, then Allow it on Manage, and keep that
   adb server and connection up until the end.
2. Screen mode `always` and the screen on, 10 minutes before the run.
3. For each engine:
   ```
   tools/perf/run.sh --frame lululemon-mirror-1.1 --name "lululemon Studio Mirror 1.1" \
     --serial <panel>:5556 --package dev.glassworks.generic_android --activity dev.glassworks.MainActivity \
     --ha-transport lan --runs 3 --engine web|vitro --out <dir>
   ```
   About 40 minutes for web, 40 for Vitro.

## Recovery and handback

The runner put Vitro back on and restored the dashboard. Screen mode was set back to `presence` from Home
Assistant afterward; camera privacy stayed on throughout. The owner's dashboard URL and sign-in were not
touched. Verified from Home Assistant's entities after the run.

## Open questions

- Where in Vitro does the heavy view stall, given the decoder has room (step 7)? Vitro's own logs during a
  heavy open, and whether a stable app does the same, would narrow it. Why 2 decoders per camera, and why
  aren't they released between views (8 → 16)?
- Why did `adb reverse` draw nothing on this panel while it succeeded?
- Why did the first force-stop of the run get ignored on Android 10, when later ones weren't?
- Does frame 1.1.8 (with #2336) make approved computers persist on the Mirror 1.1? Its faster restart (#4805)
  may also change the restart times above.
