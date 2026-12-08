# Electron → GPUI rewrite

**English** | [한국어](README.ko.md)

**G-Tracker**, a Windows companion app for an online game, rewritten from Electron to Rust + [GPUI](https://www.gpui.rs/) — same screens, same features, measured before and after.

![G-Tracker: Electron version, then the GPUI version](assets/demo.gif)

| | v1 (Electron) | v2 (Rust · GPUI) | Change |
| --- | --- | --- | --- |
| Memory, idle | 147.5 MB | **32.8 MB** | 4.5× less |
| Install size | 330.8 MB (folder) | **38.1 MB** (single exe) | 8.7× smaller |
| Processes | 8 | **1** | |
| Packet parsing, per hour of gameplay | 321 ms | **73 ms** | 4.4× faster |
| Startup | 338 ms | **241 ms** | ~100 ms faster |
| CPU while scrolling | 37.0% | **13.5%** | 2.7× lighter |
| CPU while switching tabs | 25.3% | **3.1%** | 8× lighter |
| CPU, idle | **0.78%** | 1.02% | v1 slightly lower |

CPU is relative to one core (100% = one full core). Numbers were measured on v2.0.0; the current release, v2.0.1, is a 45 MB installer that installs a single 42 MB exe. Full numbers and method are below.

## What the app does

G-Tracker reads the game's network packets and turns them into live dashboards that sit next to the game:

- **EXP and profit tracking** — per-character experience, loot value and hourly rates, updated after every battle
- **Inventory valuation** — prices every item in the bag against current market listings
- **Market, guild, tavern, events, gathering** — one tab each, fed by the same packet stream
- **Multi-client management** — one-click login, queue status and window placement for several game clients
- **In-game overlays** — compact always-on-top panels for battle status and profit
- **Notifications** — Discord alerts for chat keywords and timers

v1 shipped as an Electron app. v2 is a from-scratch rewrite in Rust on GPUI, the GPU-accelerated UI framework behind the Zed editor, keeping the UI visually identical.

## Why rewrite

The app runs all day beside a game, so its own footprint matters more than for a typical desktop app. Electron cost 150–250 MB of memory and eight processes for what is mostly tables and charts. The goal for v2 was: **same screens, lighter everything underneath.**

## How it was measured

Measured on 2026-12-01 with the installed builds (v1 1.6.2, v2 2.0.0) on a 16-core Windows 11 PC, 60 Hz monitor.

- **Same input for both apps.** A packet recording from a real play session (18.9 minutes, 3 game clients) was replayed into both apps at the same pace. Only the packet entry point was swapped for the recording; parsing, bookkeeping and rendering ran the real code.
- **Same output verified.** After each replay, the totals in both apps' record files (28 fields) matched on every run. The parsing engines were also compared event by event.
- **Alternating runs.** The two apps were launched in turn so background load was shared evenly. Values are medians.
- **What was counted.** CPU is the sum over every process the app spawns (for v1 that includes renderer and GPU processes). Memory is private working set, the same number Task Manager shows.
- **Measurement code is not shipped.** It lives on a measurement branch only.

### Detailed results

**Packet parsing engine only** — 144 recordings (57.7 MB, 7.8 hours of gameplay), parse loop only:

| | First pass | Warmed up | Per hour of gameplay | Peak memory |
| --- | --- | --- | --- | --- |
| v1 | 2342 ms | 2514 ms | 321 ms | 341 MB |
| v2 | **579 ms** | **572 ms** | **73 ms** | **74 MB** |

**Whole app, replay at 10× speed** (simulating heavy play, 3 runs):

| | CPU average | CPU p95 | Memory |
| --- | --- | --- | --- |
| v1 | 1.19% | 5.8% | 185 → 147 MB |
| v2 | **0.78%** | **2.2–2.9%** | **35 → 33 MB** |

**Rendering** (3 runs, median):

| Scene | v1 CPU | v2 CPU | v1 GPU | v2 GPU |
| --- | --- | --- | --- | --- |
| Scrolling (30 rows/s for 10 s) | 37.0% | **13.5%** | 2.48% | **0.38%** |
| Switching tabs (20 times, 1 s apart) | 25.3% | **3.1%** | 0.58% | **0.05%** |
| Sitting still on a tab | **0.05–0.26%** | 0.57–0.78% | 0 | 0 |

| Time for one tab switch (60 samples) | Median | p90 | Slowest |
| --- | --- | --- | --- |
| v1 | 41.8 ms | 51.6 ms | 56.2 ms |
| v2 | **27.7 ms** | **33.1 ms** | **36.0 ms** |

### Where v1 is still ahead

The rewrite did not win everywhere, and the numbers above include the losses:

- **Idle CPU is slightly higher in v2** (1.02% vs 0.78% of one core). v2 has a constant baseline — a service thread polling for game processes every 1.5 s, plus the UI and frame-pacing threads — while v1's CPU falls when packets slow down.
- **At real play speed** (1× replay) v1 used 0.48–0.68% CPU against v2's 0.73–1.87%.
- Both are around 1% of a single core, so neither is noticeable in practice.

### Caveats

- Replay tests exclude the cost of capturing packets (v2 uses Npcap directly, v1 spawns a `dumpcap` process), which slightly favours v1. The idle and startup numbers use the real apps and include it.
- Features that follow the game window (overlays, window placement) did not run during replay.
- All measurements were on a 16-core machine at 60 Hz. Lower-end PCs and high-refresh monitors were not measured.

## Engineering notes: building `React.memo` by hand

The hardest part of the port was not Rust — it was rendering. Coming from React, the usual performance workflow is: open the Profiler, add `React.memo`, and let the browser handle scrolling and compositing. GPUI has none of the three. It re-runs render, layout and paint for everything visible on every frame, and offers one primitive, `.cached(style)`, that reuses last frame's output if the inputs and the bounds are unchanged.

So the port needed its own memoization layer, in two shapes:

| | `Stills` | `Fitted` |
| --- | --- | --- |
| React equivalent | remount on `key` change | `React.memo` |
| When the value changes | builds a new view | keeps the view, swaps the value |
| Size | fixed-size blocks only | measured then cached (`fitted_sized` for fixed heights) |
| Used for | equipment cells | client slot rows, market table rows |

The comparison is written by hand, and nothing warns you if a field is missing from the key — a stale picture just stays on screen. Every key field has a test asserting that changing it triggers a redraw.

```rust
// Everything the equipment cell needs to draw = the key
pub struct GearKey {
    gear: Option<Vec<Equipped>>,
    idle_title: &'static str,
    down: bool,
    items: Arc<Items>,
}

fn is(&self, gear: Option<&[Equipped]>, idle_title: &str, down: bool, items: &Arc<Items>) -> bool {
    self.gear.as_deref() == gear
        && self.idle_title == idle_title
        && self.down == down
        && Arc::ptr_eq(&self.items, items) // dictionary compared by identity
}
```

**Result:** screens with caching cost 21–39% less per frame, and redraw frequency dropped separately through a shared animation pacer:

| Case | Before | After |
| --- | --- | --- |
| Spinner while the game has focus | 60 redraws/s | 5 redraws/s |
| Queue indicator, visible | 60 redraws/s | 15 redraws/s |
| Queue indicator, minimized | 30–60 redraws/s | 0 |
| Cooldown running on a hidden tab | 1–5 redraws/s | 0 |

### Things that went wrong

Some are classic React mistakes in Rust clothing; others are jobs the browser used to do silently.

1. **Caching made it slower.** The cooldown's remaining milliseconds went into the cache key, so the key changed every frame — the equivalent of passing `Date.now()` as a prop. Fixed by keying on the visible clock tick instead.
2. **A fresh empty dictionary every frame.** `unwrap_or_default()` created a new `Arc` each render, so the identity comparison always failed. Fixed by reusing one shared empty instance.
3. **Reading is subscribing.** GPUI treats any entity read during render as a subscription, so one stray read made the whole window redraw on unrelated updates.
4. **One device pixel caused three redraws.** Height measured in-flow and out-of-flow differed by a rounding pixel, triggering repeated re-layout. Fixed with a one-device-pixel tolerance.
5. **Cached title bars can't be dragged.** Reused frames drop window-control hit regions, so the title bar and caption buttons are never cached.
6. **Visible icons were evicted first.** Cached blocks don't re-request their images, so the LRU saw on-screen icons as the least recently used. Cached blocks now record and re-touch the images they use.
7. **Single-row lists showed stale values.** `uniform_list` draws the first row extra times to measure it, and the measuring pass consumed the value swap. Measuring calls now always bypass the cache.
8. **Looked right in screenshots, wouldn't scroll.** A cached block became a childless leaf and collapsed inside a flex container. Verification screenshots now come from a build that redraws every frame.
9. **Caching does not speed up scrolling.** Positions change every frame, so the cache never hits; the best achievable was making scroll no slower.

### Tooling built along the way

GPUI has no profiler, so the port includes its own: a `frame-probe` build feature that logs redraw count and mean frame cost every 5 seconds, and a script that launches each screen and collects the results into a table. Per-block cost is measured by subtraction — draw with and without the block. Neither ships in the release exe.

## Stack

- **v2:** Rust, GPUI, Npcap (direct packet capture), single-process, single exe
- **v1:** Electron, `dumpcap` subprocess for capture
- **Platform:** Windows 10/11

## Download

Windows installers for both versions are under [Releases](../../releases):

- **v2.0.1 (Rust · GPUI)** — 45 MB installer; installs one 42 MB exe
- **v1.6.2 (Electron)** — 102 MB installer, kept as the comparison baseline

Requires [Npcap](https://npcap.com/#download) for packet capture.

## Source

The application source is not public. This repository holds the benchmark results, engineering write-ups and release builds.

<!-- TODO (optional): publish a small piece of real code here — for example the Stills/Fitted memoization helpers or the frame-cost script — so readers can inspect actual source. -->

## Write-ups

Longer versions of the sections above (in Korean):

- [Electron vs Rust · GPUI performance comparison](https://app.notion.com/p/Electron-vs-Rust-GPUI-Electron-GPUI-Rewrite-4283d0e480ab814bb709de62f7766a96)
- [What I ran into building React.memo by hand in GPUI](https://app.notion.com/p/GPUI-React-memo-4253d0e480ab808ebd78e6ab267e4c28)

## What's next

The rewrite has reached feature parity. The next phase is to keep building on GPUI and make v2 clearly better than the original, not just equal to it:

- **Lower the always-on CPU baseline.** Idle CPU is the one headline number where v1 still wins. The first candidates are the 1.5-second game-process poll and the frame-pacing thread.
- **Apply caching and animation pacing to every screen.** The memoization layer currently covers the heaviest blocks. Each remaining screen goes through the same measure-first checklist: cache only what the frame-cost numbers justify.
- **Measure on weaker hardware.** Everything so far was measured on a 16-core PC at 60 Hz. Low-core machines and high-refresh monitors are where the difference should matter most, and they are untested.
- **Re-run the benchmark every release** and publish the results here, including the cases that get worse.

I plan to do this work with Grok Build as the coding agent. GPUI has very little public example code, so progress depends on reading the framework's source and reasoning from measurements — a demanding test for an agent, and one I intend to write up.

## Author

[@kwonbongsoo](https://github.com/kwonbongsoo)
