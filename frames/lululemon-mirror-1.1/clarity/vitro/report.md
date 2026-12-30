# Clarity report: lululemon Studio Mirror 1.1

freescale mirror_v1_1, Android 10 (API 29), arm64-v8a, 4 cores, 1944 MB RAM, app 1.3.0-beta.1, measured on Vitro (Settings → Home Assistant & dashboard).

Graded compiled: speed-profile (unknown, arm64, arm64-v8a, compiled code 44.5 MB). Clarity compiled the app before the runs, as an update does, from speed-profile (unknown).

**lululemon Studio Mirror 1.1: Clarity C, a good wall panel for typical dashboards without a camera. Held back by typical dashboards with a camera: a camera takes 0.7 s to show its first frame and shows 85% of its frames; the main thread is blocked for 0.6 s after the view is drawn.**

Typical dashboards feel good without a camera: taps, opening a view and more-info dialogs are quick, and live updates are fluid; with one, it blocks for 0.6 s after it is drawn. Bigger dashboards slow down: heavy takes 300 s to answer a tap, blocks for 300 s after it is drawn and doesn't open a more-info dialog fully. Memory isn't the limit (238 of 972 MB).

Scrolling: not applicable, this frame has no touch.

The grade comes only from the reference dashboards this test ships (light, typical without and with a camera, heavy), so it doesn't depend on your Home Assistant. Background load (panes, the radio, heat) still reaches it.

Each page's tasks (median of runs; scroll and live-update levels are the median of each run's level). A page is good when scrolling averages at least 50 fps (p95 at most 50 ms), 95% of live changes show within 150 ms (a sensor's number within 300 ms), taps within 200 ms, the view is drawn within 4 s and its main thread blocks for at most 600 ms after that, and HA's more-info dialogs (a light's, a thermostat's and a sensor's with its history graph) settle within 1 s (the slowest of them, from the tile's event); fluid at 30 fps (scroll p95 at most 67 ms), changes within 250 ms (numbers 400 ms) and dialogs within 2 s; premium when scrolling, the live changes and the dialogs' open animation also hold 60 fps (A+ on heavy). Live-update pacing is detail, not graded.

| Page | Level | Tap (INP) | Scroll | Live updates | Open the view (drawn) | Blocking after it | Cameras | More-info dialog | Holds it back |
|---|---|---|---|---|---|---|---|---|---|
| light (20 cards) | fluid | 64 ms (64 to 64, n=3), good | n/a (no touch) | 278 ms (236 to 282, n=3) to show (p95), fluid; pacing p95 16.7 ms (16.7 to 16.7, n=3) | 254 ms (253 to 259, n=3), good | 0 ms (0 to 0, n=3), good (usable at 254 ms (253 to 293, n=3)) | none | settled in 429 ms (391 to 439, n=3), good | updates |
| typical-nocam (50 cards) | fluid | 56 ms (48 to 64, n=3), good | n/a (no touch) | 285 ms (271 to 309, n=3) to show (p95), fluid; pacing p95 16.7 ms (16.7 to 16.7, n=3) | 262 ms (237 to 276, n=3), good | 117 ms (100 to 133, n=3), good (usable at 785 ms (756 to 885, n=3)) | none | settled in 421 ms (405 to 421, n=3), good | updates |
| typical (50 cards) | neither | 136 ms (136 to 152, n=3), good | n/a (no touch) | 135 ms (132 to 153, n=3) to show (p95), good; pacing p95 50.0 ms (50.0 to 66.7, n=3) | 251 ms (229 to 265, n=3), good | 617 ms (317 to 716, n=3), poor (usable at 2894 ms (1288 to 2956, n=3)) | first frame 659 ms (647 to 670, n=3), 84.9 % (84.2 to 86.4, n=3) shown, stalls 0 ms (0 to 0, n=3), slow | settled in 503 ms (503 to 513, n=3), good | camera, blocking |
| heavy | neither | 300100 ms (300100 to 300100, n=3), poor | n/a (no touch) | n/a to show (p95), slow; pacing p95 n/a | 351 ms (299 to 391, n=3), good | 300100 ms (300100 to 300100, n=3), poor (usable at n/a) | the view didn't finish in 3 of 3 run(s), slow | the view didn't get to them, slow | tap, updates, camera, blocking, dialog |

Restart, app process to a usable reference dashboard: 4088 ms (2977 to 4248, n=3) (needs-improvement; relaunched-by-system; first page vitro). Engine ready 714 ms (710 to 775, n=3), not graded. Android's TTID 1223 ms (1210 to 1311, n=3): the first frame of the kiosk's loading screen; not graded.
Viewport (CSS px, device pixel ratio): ((720, 1280), 1.5), (None, None); zoom check: ok.
CPU clock while each view was open (detail, every core, every 5 s): light 1800 MHz (1800 to 1800); typical-nocam 1800 MHz (1800 to 1800); typical 1800 MHz (1800 to 1800); heavy 1800 MHz (1800 to 1800); the CPU's top clock is 1800 MHz.
Views that timed out (not usable within 300 s, or stuck in a task, saying nothing for 180 s), measured as failing what they didn't get to (not "not measured"): heavy in run 1 (blocking, camera, dialog, scroll, tap, updates); heavy in run 2 (blocking, camera, dialog, scroll, tap, updates); heavy in run 3 (blocking, camera, dialog, scroll, tap, updates).
**Home Assistant over the LAN:** the fake Home Assistant reached the panel over this computer's network, not through adb reverse (with --ha-transport lan: set with --ha-transport lan). Its pages and live updates crossed that network, as a real Home Assistant's do; the network check below counts them.
Camera video over the LAN (UDP), as in a real home: the panel reached this computer over UDP on the LAN, as a real setup's video goes.
typical cameras on Vitro: over WebRTC, 1 of 1 camera in each of 3 runs.
The test computer's network (wired): to its gateway p95 0.3 ms, max 0.4 ms; to the panel p95 26.0 ms, max 36.3 ms. It carried the live updates and the camera video.
typical cameras, run 1 (detail): decoders 2 (c2.imx.avc.decoder), 0 flushes, 0 drains.
typical cameras, run 2 (detail): decoders 2 (c2.imx.avc.decoder), 0 flushes, 0 drains.
typical cameras, run 3 (detail): decoders 2 (c2.imx.avc.decoder), 0 flushes, 0 drains.
heavy cameras, run 1 (detail): decoders 8 (c2.imx.avc.decoder), 0 flushes, 0 drains.
heavy cameras, run 2 (detail): decoders 16 (c2.imx.avc.decoder), 0 flushes, 0 drains.
heavy cameras, run 3 (detail): decoders 16 (c2.imx.avc.decoder), 0 flushes, 0 drains.
typical cameras over HLS, the fallback (detail, not graded; fluid by the camera bars): run 1: first frame 2508 ms, 100 % shown, stalls 0 ms, fluid; run 2: first frame 2518 ms, 100 % shown, stalls 0 ms, fluid; run 3: first frame 2484 ms, 100 % shown, stalls 0 ms, fluid.
heavy cameras over HLS, the fallback (detail, not graded; slow by the camera bars): run 1: first frame 2716 ms, 100 % shown, stalls 0 ms, fluid; run 2: no frame; run 3: no frame.
light: more-info dialogs (detail): the first frame of the open 39.0 ms (37.5 to 53.1, n=3) after the tile's event, closed in 365 ms (358 to 390, n=3); their open animations missed 130 refresh(es) in all, the longest frame of an open 100 ms; shown as bottom-sheet.
typical-nocam: more-info dialogs (detail): the first frame of the open 37.8 ms (37.5 to 42.6, n=3) after the tile's event, closed in 356 ms (340 to 357, n=3); their open animations missed 130 refresh(es) in all, the longest frame of an open 117 ms; shown as bottom-sheet.
typical: more-info dialogs (detail): the first frame of the open 49.0 ms (46.4 to 67.4, n=3) after the tile's event, closed in 455 ms (438 to 456, n=3); their open animations missed 161 refresh(es) in all, the longest frame of an open 167 ms; shown as bottom-sheet.

Order of the pages (it turns each run): light, typical-nocam, typical, heavy; typical-nocam, typical, heavy, light; typical, heavy, light, typical-nocam.

| Page | 1st | 2nd | 3rd | 4th |
|---|---|---|---|---|
| light | scroll n/a, updates p95 282 ms (premium), opens in 254 ms |  | scroll n/a, updates p95 236 ms (fluid), opens in 259 ms | scroll n/a, updates p95 278 ms (fluid), opens in 253 ms |
| typical-nocam | scroll n/a, updates p95 285 ms (fluid), opens in 262 ms | scroll n/a, updates p95 309 ms (fluid), opens in 276 ms |  | scroll n/a, updates p95 271 ms (fluid), opens in 237 ms |
| typical | scroll n/a, updates p95 153 ms (good), opens in 265 ms | scroll n/a, updates p95 132 ms (good), opens in 229 ms | scroll n/a, updates p95 135 ms (good), opens in 251 ms |  |
| heavy |  | scroll n/a, updates p95 n/a (slow), opens in 299 ms | scroll n/a, updates p95 n/a (slow), opens in 351 ms | scroll n/a, updates p95 n/a (slow), opens in 391 ms |

## Detail: where each view's open went (not graded)

From the kiosk's own frames while each view opened, until its main thread was free (median of runs). With the web engine, Home Assistant's own work runs in GeckoView's content process and isn't in it. The main thread's work between frames, which Android's frame metrics don't see, is profile.sh's: a graded run doesn't record it.

| Page | Window | Frames (over 50 ms) | Where the frames' time went | Vitro build |
|---|---|---|---|---|
| light | 803 ms | 2 (2) | command issue 99 ms, waiting for the main thread 56 ms, swap buffers 19 ms, animation 2 ms | first pass 62 ms, 0 chunks: make 0 ms, place 0 ms; measure 26 ms, layout 7 ms; tile 27 ms, entities 13 ms, glance 6 ms |
| typical-nocam | 1404 ms | 13 (12) | waiting for the main thread 614 ms, command issue 545 ms, swap buffers 118 ms, layout and measure 109 ms | first pass 68 ms, 9 chunks: make 104 ms, place 11 ms; measure 83 ms, layout 37 ms; tile 62 ms, entities 51 ms, sensor 16 ms |
| typical | 3911 ms | 56 (38) | command issue 3080 ms, waiting for the main thread 1629 ms, layout and measure 156 ms, draw 132 ms | first pass 66 ms, 10 chunks: make 111 ms, place 12 ms; measure 81 ms, layout 47 ms; tile 64 ms, entities 54 ms, glance 19 ms |
| heavy | 30120 ms | 499 (499) | command issue 28298 ms, waiting for the main thread 19286 ms, layout and measure 706 ms, swap buffers 518 ms |  |

## RAM on the reference dashboards (not graded)

PSS per process, from `dumpsys meminfo`: at idle on the typical reference dashboard after each graded run, and between the graded pages. The peak is the largest of the between-page samples only (the idle samples aren't in it, so the idle median can be above it). They are taken between tasks, not inside them (a dumpsys would disturb what a task measures), so a short peak inside a task can be missed. The VmHWM line below is each process's peak RSS since it started, so it includes such a peak, but RSS counts shared pages in full: it bounds the PSS peak from above and doesn't measure it. It covers only the processes still running, with a readable VmHWM, when it is read: one that exited earlier isn't in it.

| Process | Idle (median of runs) | Peak, sampled between the graded pages |
|---|---|---|
| main | 272 MB (261 to 274, n=3) | 238 MB |
| app, all processes | 272 MB (261 to 274, n=3) | 238 MB |

Peak RSS of the app's processes since they started (VmHWM, summed): 295 MB, from 9 sample(s) between pages.

Budgets (frames/<id>/budgets.json):
- app_pss_peak (sampled between pages): 238 MB against 972 MB: ok
- device_available_min: 1183 MB against 292 MB: ok
