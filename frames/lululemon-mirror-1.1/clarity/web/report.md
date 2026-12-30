# Clarity report: lululemon Studio Mirror 1.1

freescale mirror_v1_1, Android 10 (API 29), arm64-v8a, 4 cores, 1944 MB RAM, app 1.3.0-beta.1, GeckoView 159.0.

Graded compiled: speed-profile (unknown, arm64, arm64-v8a, compiled code 44.5 MB). Clarity compiled the app before the runs, as an update does, from speed-profile (unknown).

**lululemon Studio Mirror 1.1: Clarity D, a good wall panel for light dashboards. Held back by typical dashboards without a camera: the main thread is blocked for 1.8 s after the view is drawn.**

Light dashboards feel good: taps, live updates, opening a view and more-info dialogs are quick. Bigger dashboards slow down: typical without a camera blocks for 1.8 s after it is drawn, and heavy takes 400 ms to show a switch and takes 4.3 s to open a more-info dialog. Memory is a limit: the app peaks at 1029 MB, over its 972 MB budget.

Scrolling: not applicable, this frame has no touch.

The grade comes only from the reference dashboards this test ships (light, typical without and with a camera, heavy), so it doesn't depend on your Home Assistant. Background load (panes, the radio, heat) still reaches it.

Each page's tasks (median of runs; scroll and live-update levels are the median of each run's level). A page is good when scrolling averages at least 50 fps (p95 at most 50 ms), 95% of live changes show within 150 ms (a sensor's number within 300 ms), taps within 200 ms, the view is drawn within 4 s and its main thread blocks for at most 600 ms after that, and HA's more-info dialogs (a light's, a thermostat's and a sensor's with its history graph) settle within 1 s (the slowest of them, from the tile's event); fluid at 30 fps (scroll p95 at most 67 ms), changes within 250 ms (numbers 400 ms) and dialogs within 2 s; premium when scrolling, the live changes and the dialogs' open animation also hold 60 fps (A+ on heavy). Live-update pacing is detail, not graded.

| Page | Level | Tap (INP) | Scroll | Live updates | Open the view (drawn) | Blocking after it | Cameras | More-info dialog | Holds it back |
|---|---|---|---|---|---|---|---|---|---|
| light (20 cards) | good | 56 ms (48 to 72, n=3), good | n/a (no touch) | 141 ms (138 to 162, n=3) to show (p95), good; pacing p95 83 ms (83 to 100, n=3) | 2221 ms (1601 to 2238, n=3), good | 0 ms (0 to 0, n=3), good (usable at 2221 ms (1601 to 2238, n=3)) | none | settled in 967 ms (897 to 1000, n=3), good | updates, dialog |
| typical-nocam (50 cards) | neither | 176 ms (96 to 176, n=3), good | n/a (no touch) | 151 ms (148 to 181, n=3) to show (p95), fluid; pacing p95 133 ms (117 to 233, n=3) | 1549 ms (1452 to 2246, n=3), good | 1766 ms (1684 to 2033, n=3), poor (usable at 3948 ms (3810 to 4925, n=3)) | none | settled in 1114 ms (1032 to 1195, n=3), fluid | blocking |
| typical (50 cards) | neither | 320 ms (184 to 360, n=3), needs-improvement | n/a (no touch) | 272 ms (268 to 317, n=3) to show (p95), fluid; pacing p95 317 ms (300 to 333, n=3) | 2012 ms (1726 to 2052, n=3), good | 3550 ms (3038 to 4150, n=3), poor (usable at 6737 ms (5734 to 7334, n=3)) | first frame 4130 ms (3861 to 4788, n=3), 92.2 % (90.4 to 93.5, n=3) shown, stalls 0 ms (0 to 0, n=3), slow | settled in 1594 ms (1538 to 1642, n=3), fluid | tap, camera, blocking |
| heavy (120 cards) | neither | 592 ms (432 to 784, n=3), poor | n/a (no touch) | 484 ms (468 to 624, n=3) to show (p95), slow; pacing p95 417 ms (367 to 517, n=3) | 1202 ms (1077 to 1850, n=3), good | 25478 ms (23231 to 28768, n=3), poor (usable at 29873 ms (27653 to 33653, n=3)) | first frame 5592 ms (5429 to 5755, n=2), 89.5 % (88.8 to 90.2, n=2) shown, stalls 130 ms (0 to 259, n=2), slow, 1 of 3 run(s) had a stream that showed no frame | settled in 4281 ms (3997 to 5850, n=3), slow | tap, updates, camera, blocking, dialog |

Restart, app process to a usable reference dashboard: 13824 ms (13689 to 15774, n=3) (poor; relaunched-by-system; first page about:blank). Engine ready 3046 ms (2961 to 4443, n=3), not graded. Android's TTID 1676 ms (1422 to 3317, n=3): the first frame of the kiosk's loading screen; not graded.
Viewport (CSS px, device pixel ratio): ((720, 1280), 1.5); zoom check: ok.
CPU clock while each view was open (detail, every core, every 5 s): light 1800 MHz (1800 to 1800); typical-nocam 1800 MHz (1800 to 1800); typical 1800 MHz (1800 to 1800); heavy 1800 MHz (1800 to 1800); the CPU's top clock is 1800 MHz.
**Home Assistant over the LAN:** the fake Home Assistant reached the panel over this computer's network, not through adb reverse (with --ha-transport lan: set with --ha-transport lan). Its pages and live updates crossed that network, as a real Home Assistant's do; the network check below counts them.
Camera video over the LAN (UDP), as in a real home: the panel reached this computer over UDP on the LAN, as a real setup's video goes.
The test computer's network (wired): to its gateway p95 0.3 ms, max 0.4 ms; to the panel p95 18.3 ms, max 42.5 ms. It carried the live updates and the camera video.
Narrow-layout camera window (run 1 heavy). A video was off screen during interactions. Playback was timed separately after taps with live updates running.
typical cameras, run 1 (detail): decoders 2 (c2.imx.avc.decoder), 0 flushes, 0 drains; 0 segments, fetch p95 n/a (queued p95 n/a), longest gap between a stream's segments n/a.
typical cameras, run 2 (detail): decoders 2 (c2.imx.avc.decoder), 0 flushes, 0 drains; 0 segments, fetch p95 n/a (queued p95 n/a), longest gap between a stream's segments n/a.
typical cameras, run 3 (detail): decoders 2 (c2.imx.avc.decoder), 0 flushes, 0 drains; 0 segments, fetch p95 n/a (queued p95 n/a), longest gap between a stream's segments n/a.
heavy cameras, run 1 (detail): decoders 10 (c2.imx.avc.decoder), 0 flushes, 0 drains; 165 frames presented inside the stalls (the callbacks', not the stream's); 30 segments, fetch p95 118 ms (queued p95 22 ms), longest gap between a stream's segments 1289 ms.
heavy cameras, run 2 (detail): decoders 8 (c2.imx.avc.decoder), 0 flushes, 0 drains; 603 frames presented inside the stalls (the callbacks', not the stream's); 0 segments, fetch p95 n/a (queued p95 n/a), longest gap between a stream's segments n/a.
heavy cameras, run 3 (detail): decoders 8 (c2.imx.avc.decoder), 0 flushes, 0 drains; 593 frames presented inside the stalls (the callbacks', not the stream's); 0 segments, fetch p95 n/a (queued p95 n/a), longest gap between a stream's segments n/a.
typical cameras over WebRTC, run 1 (detail): decoder not reported, 407 frames decoded, 43 dropped, 0 freezes (0.0 s), candidate host/None; the page's frame callbacks (detail, how busy the page was): 137 for 407 frames, stalls by them up to 0.0 s.
typical cameras over WebRTC, run 2 (detail): decoder not reported, 421 frames decoded, 29 dropped, 0 freezes (0.0 s), candidate host/None; the page's frame callbacks (detail, how busy the page was): 142 for 421 frames, stalls by them up to 0.0 s.
typical cameras over WebRTC, run 3 (detail): decoder not reported, 415 frames decoded, 34 dropped, 0 freezes (0.0 s), candidate host/None; the page's frame callbacks (detail, how busy the page was): 140 for 415 frames, stalls by them up to 0.0 s.
typical cameras over HLS, the fallback (detail, not graded; slow by the camera bars): run 1: first frame 6017 ms, 100 % shown, stalls 0 ms, slow; run 2: first frame 4711 ms, 100 % shown, stalls 533 ms, slow; run 3: first frame 4860 ms, 100 % shown, stalls 0 ms, slow.
heavy cameras over WebRTC, run 1 (detail): decoder not reported, 1203 frames decoded, 105 dropped, freezes n/a (the receiver's counts cover 29.0 s of the window's 30.1 s), candidate host/None; the page's frame callbacks (detail, how busy the page was): 275 for 1203 frames, stalls by them up to 5.0 s.
heavy cameras over WebRTC, run 2 (detail): decoder not reported, 1637 frames decoded, 162 dropped, 0 freezes (0.0 s), candidate host/None; the page's frame callbacks (detail, how busy the page was): 320 for 1637 frames, stalls by them up to 12.7 s.
heavy cameras over WebRTC, run 3 (detail): decoder not reported, 1643 frames decoded, 151 dropped, 2 freezes (0.5 s), candidate host/None; the page's frame callbacks (detail, how busy the page was): 339 for 1643 frames, stalls by them up to 12.3 s.
heavy cameras over HLS, the fallback (detail, not graded; slow by the camera bars): run 1: first frame 7375 ms, 100 % shown, stalls 11284 ms, slow; run 2: first frame 5585 ms, 100 % shown, stalls 8917 ms, slow; run 3: first frame 5461 ms, 100 % shown, stalls 2750 ms, slow.
light: more-info dialogs (detail): the first frame of the open 264 ms (247 to 334, n=3) after the tile's event, closed in 786 ms (696 to 1000, n=3); their open animations missed 321 refresh(es) in all, the longest frame of an open 750 ms; shown as bottom-sheet.
typical-nocam: more-info dialogs (detail): the first frame of the open 526 ms (496 to 1032, n=3) after the tile's event, closed in 704 ms (683 to 855, n=3); their open animations missed 261 refresh(es) in all, the longest frame of an open 1032 ms; shown as bottom-sheet.
typical: more-info dialogs (detail): the first frame of the open 755 ms (744 to 809, n=3) after the tile's event, closed in 1349 ms (966 to 1890, n=3); their open animations missed 423 refresh(es) in all, the longest frame of an open 1200 ms; shown as bottom-sheet.
heavy: more-info dialogs (detail): the first frame of the open 2753 ms (2711 to 2784, n=3) after the tile's event, closed in 1282 ms (1277 to 1904, n=3); their open animations missed 528 refresh(es) in all, the longest frame of an open 2753 ms; shown as bottom-sheet.

Order of the pages (it turns each run): light, typical-nocam, typical, heavy; typical-nocam, typical, heavy, light; typical, heavy, light, typical-nocam.

| Page | 1st | 2nd | 3rd | 4th |
|---|---|---|---|---|
| light | scroll n/a, updates p95 141 ms (good), opens in 1601 ms |  | scroll n/a, updates p95 162 ms (fluid), opens in 2238 ms | scroll n/a, updates p95 138 ms (good), opens in 2221 ms |
| typical-nocam | scroll n/a, updates p95 151 ms (fluid), opens in 2246 ms | scroll n/a, updates p95 148 ms (good), opens in 1549 ms |  | scroll n/a, updates p95 181 ms (fluid), opens in 1452 ms |
| typical | scroll n/a, updates p95 268 ms (fluid), opens in 2052 ms | scroll n/a, updates p95 317 ms (slow), opens in 1726 ms | scroll n/a, updates p95 272 ms (fluid), opens in 2012 ms |  |
| heavy |  | scroll n/a, updates p95 624 ms (slow), opens in 1202 ms | scroll n/a, updates p95 468 ms (slow), opens in 1077 ms | scroll n/a, updates p95 484 ms (slow), opens in 1850 ms |

## Detail: where each view's open went (not graded)

From the kiosk's own frames while each view opened, until its main thread was free (median of runs). With the web engine, Home Assistant's own work runs in GeckoView's content process and isn't in it. The main thread's work between frames, which Android's frame metrics don't see, is profile.sh's: a graded run doesn't record it.

| Page | Window | Frames (over 50 ms) | Where the frames' time went | Vitro build |
|---|---|---|---|---|
| light | 503 ms | 0 (0) | no frame over its budget |  |
| typical-nocam | 502 ms | 0 (0) | no frame over its budget |  |
| typical | 502 ms | 0 (0) | no frame over its budget |  |
| heavy | 503 ms | 0 (0) | no frame over its budget |  |

## RAM on the reference dashboards (not graded)

PSS per process, from `dumpsys meminfo`: at idle on the typical reference dashboard after each graded run, and between the graded pages. The peak is the largest of the between-page samples only (the idle samples aren't in it, so the idle median can be above it). They are taken between tasks, not inside them (a dumpsys would disturb what a task measures), so a short peak inside a task can be missed. The VmHWM line below is each process's peak RSS since it started, so it includes such a peak, but RSS counts shared pages in full: it bounds the PSS peak from above and doesn't measure it. It covers only the processes still running, with a readable VmHWM, when it is read: one that exited earlier isn't in it.

| Process | Idle (median of runs) | Peak, sampled between the graded pages |
|---|---|---|
| crashhelper | 30.0 MB (27.1 to 30.1, n=3) | 31 MB |
| gpu | 186 MB (181 to 187, n=3) | 226 MB |
| main | 262 MB (257 to 264, n=3) | 249 MB |
| media | 42.6 MB (39.2 to 43.5, n=3) | 44 MB |
| tab | 475 MB (473 to 489, n=3) | 439 MB |
| utility | 44.6 MB (41.7 to 44.8, n=3) | 46 MB |
| app, all processes | 1040 MB (1035 to 1043, n=3) | 1029 MB |

Peak RSS of the app's processes since they started (VmHWM, summed): 1910 MB, from 12 sample(s) between pages.

Budgets (frames/<id>/budgets.json):
- app_pss_peak (sampled between pages): 1029 MB against 972 MB: over
- device_available_min: 416 MB against 292 MB: ok

## Detail: animations it can handle (test page, not graded)

Largest element count before the first step that missed the target (median of runs). A + means it held at the ladder's last step.

| Family | 60 fps | 30 fps |
|---|---|---|
| css-transform | 0 (0 to 0, n=3) | 0 (0 to 0, n=3) |
| css-opacity | 0 (0 to 0, n=3) | 0 (0 to 0, n=3) |
| svg | 0 (0 to 0, n=3) | 0 (0 to 0, n=3) |
| canvas2d | 0 (0 to 0, n=3) | 0 (0 to 0, n=3) |
| ha-cards | 0 (0 to 0, n=3) | 0 (0 to 0, n=3) |

Scroll p95 83 ms (67 to 100, n=3). JS state burst 20 ms (19 to 20, n=3) (band needs-improvement, checksum ok). Test page LCP 130 ms (115 to 133, n=3).

## Real use on this dashboard (not graded)

Your own dashboard and panes. These numbers change with your Home Assistant, so they are not in the grade.

App process start to dashboard load 2607 ms (2497 to 2665, n=3) (relaunched-by-system). Dashboard load 7462 ms (6564 to 7897, n=3) (quiet-gap); its load event 4436 ms (4283 to 4550, n=3); force-stop to a settled dashboard 10111 ms (9260 to 10668, n=3).
Idle: app PSS 824 MB (820 to 845, n=3), device RAM in use 61.4 % (61.4 to 62.3, n=3), app CPU 7.6 % of a core (6.1 to 9.4, n=3), device busy 5.9 % (5.7 to 6.9, n=3), 0 frames/s (0 to 0, n=3) presented.

| Process | PSS at idle |
|---|---|
| crashhelper | 29.0 MB (28.9 to 29.1, n=3) |
| gpu | 109 MB (109 to 124, n=3) |
| main | 233 MB (232 to 233, n=3) |
| tab | 453 MB (450 to 459, n=3) |

## Memory budget (real use, not graded)

- app_pss_peak: 845 MB against 972 MB: ok
- device_available_min: 733 MB against 292 MB: ok

## Panes (real use, not graded)

| Pane | Method | PSS | CPU |
|---|---|---|---|
| radio | process | 0.0 MB | 0.0 % |
