# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/7337b304fce8d4efc35b572bdc5a8e95a51c8faa/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/7337b304fce8d4efc35b572bdc5a8e95a51c8faa/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 87% | 42 | 0 | 6 | 0 | 0 | Milestone 6: wiring |
| [Wiring](Wiring-roadmap) | 56% | 14 | 0 | 11 | 0 | 0 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 42% | 11 | 0 | 15 | 0 | 0 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 26% | 12 | 0 | 32 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 19 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 50% | 7 | 0 | 7 | 0 | 0 | Milestone P1: `omnia-parts`, containers and built-in compiler |
| [Circuit context](Circuit-context-roadmap) | 12% | 3 | 0 | 22 | 0 | 0 | Milestone C1: the engine |
| **All** | **44%** | 91 | 0 | 112 | 0 | 3 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U0.3](https://github.com/Reid-Engineered/omnia/blob/7337b304fce8d4efc35b572bdc5a8e95a51c8faa/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/7337b304fce8d4efc35b572bdc5a8e95a51c8faa/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/7337b304fce8d4efc35b572bdc5a8e95a51c8faa/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human

## In progress

None.

## Ready to start (6)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-25** (Canvas) T6.2 review fixes  done  Addressed independent review findings on PR #147 (`claude-opus-5-5`, verdict approve, 0 P0/P1, 3 P2 + nits): guarded `SheetCanvas` Space key-repeat (`space_consumed_by_wire`) …
- **2026-11-25** (Canvas) T6.2  done  Implemented the interactive wire tool (`K14`, `D7`, `INV2`, `INV4`, `INV5`, `INV6`, `INV9`, `INV10`, `INV11`, `B10`, `WK1`, `WK3`, `WK4`, `WD5`, `WD6`, `TC-corner-01..04`, `TC-snap-09`). …
- **2026-11-25** (Canvas) T5.6 review fixes  done  Addressed independent review findings on PR #144 (`gemini-4-neon`): converted `CanvasZoomArea` into `{ Cancel { doc }, Fit { doc, area } }` so starting a `ZoomArea` drag …
- **2026-11-25** (Canvas) T5.6  done  Added `SheetCanvas::select_all` (`crates/omnia-canvas/src/input.rs`, forwarding via `gesture_owner` to `OverlayView::select_all`) and `Tool::ZoomArea` across …
- **2026-11-25** (Canvas) T5.4  done  Certifying Orion reference campaign on `8579e6a` (`owner-run.sh --remote`, owner-approved, `18:35:20–19:18:57 EST` / `2026-11-25T23:35:20Z–2026-11-26T00:18:57Z`, binary SHA-256 …
- **2026-11-25** (Canvas) T5.4  needs-human  Full Orion remote campaign on `a022e6a` (`owner-run.sh --remote`, owner-approved, `22:10:50–22:54:24Z`, binary SHA-256 `598170c1…`, 160/160 runs) exited `1` (`fail`) on a single …
- **2026-11-25** (Canvas) T5.4  needs-human  First Orion remote campaign on `343a331` (`owner-run.sh --remote`, owner-approved) aborted `incomplete` (gate exit 2) on `s100/1k-drag-part-1` ( …
- **2026-11-25** (Canvas) T5.4 needs-human — implemented `--script drag-part` (native and `--headless`) in `crates/omnia-bench/src/drag_part.rs` (wired in `driver.rs`, `harness.rs`, `lib.rs`, `main.rs`, `scripts.rs`; public …
- **2026-11-25** (Canvas) T5.3 done — implemented place, move, rotate, mirror, delete and overlay ghosts (D7, K2, INV4, INV5, INV6, INV7, INV11, B10, WD3, WD10, parts-plan §14, ui-plan §14). `tool/place.rs`: `PlaceRequest`, …
- **2026-11-25** (Wiring) W3.3 review fixes - done. Addressed independent review findings on PR #143: updated `canvas-plan.md` (`ToolState::DraggingSegment`, `SegmentDragGesture`, `SegmentPreview`, `segment_offset`, …

All entries: [Log](Log).
