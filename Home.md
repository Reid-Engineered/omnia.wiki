# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/fed0cb41d674fdf65a43596982c6ca9bd3e80b82/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/fed0cb41d674fdf65a43596982c6ca9bd3e80b82/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 76% | 35 | 0 | 10 | 0 | 1 | Milestone 4: selection and nets |
| [Wiring](Wiring-roadmap) | 44% | 11 | 1 | 12 | 1 | 0 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 34% | 9 | 0 | 17 | 0 | 0 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 24% | 11 | 0 | 33 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 21 | 0 | 0 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 14% | 2 | 0 | 12 | 0 | 0 | Milestone P0: plan, decisions and spike |
| [Circuit context](Circuit-context-roadmap) | 8% | 2 | 0 | 23 | 0 | 0 | Milestone C1: the engine |
| **All** | **35%** | 72 | 1 | 128 | 1 | 2 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

- [W2.2](https://github.com/Reid-Engineered/omnia/blob/fed0cb41d674fdf65a43596982c6ca9bd3e80b82/wiring-roadmap.md#w22-move-and-reorient-with-follow--blocked-wb3-fails-on-orion-median-p99-512-ms-vs-2-ms) Move and Reorient with follow · blocked (WB3 fails on Orion: median p99 51.2 ms vs 2 ms)

## Needs human

- [T4.6](https://github.com/Reid-Engineered/omnia/blob/fed0cb41d674fdf65a43596982c6ca9bd3e80b82/canvas-roadmap.md#t46-gate-milestone-4--needs-human) Gate: milestone 4 · needs-human
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/fed0cb41d674fdf65a43596982c6ca9bd3e80b82/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1

## In progress

- [W3.5](https://github.com/Reid-Engineered/omnia/blob/fed0cb41d674fdf65a43596982c6ca9bd3e80b82/wiring-roadmap.md#w35-delete-with-wires--doing-doc-half-delete-with_wires-done-tool-half-waits-t53) Delete with wires · doing (doc half: Delete with_wires done; tool half waits T5.3)

## Ready to start (6)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-23** (Canvas) T4.6 needs-human — Milestone 4 gate prepared; awaiting Orion reference campaign (`docs/measurements/T4.6/gate.py`). Implemented `bench run --script hover` in `crates/omnia-bench/src/hover.rs` (wired …
- **2026-11-23** (Canvas) T4.4 done — implemented `crates/omnia-canvas/src/overlay/net.rs` (`NetHighlight` and `paint_wires`), integrated into `crates/omnia-canvas/src/overlay.rs` (`OverlayView::highlighted_nets`, …
- **2026-11-23** (Canvas) T4.5 done — implemented `crates/omnia-canvas/src/camera_anim.rs` (`VIEW_ANIM_DURATION` 150 ms K13, `FIT_FILL_FRACTION` 0.9, `ease_out`, `doc_bounds`, `selection_bounds`, `fit_rect_camera`, …
- **2026-11-23** (Canvas) T2.9 done — Clean Orion reference gate (owner-approved, run remotely by the coordinating agent over SSH into the local Wayland session): `docs/measurements/T2.9/gate.py run` at `main` `b147027`, …
- **2026-11-23** (Canvas) T4.3 done — implemented `crates/omnia-canvas/src/selection.rs` (`Selection`, `RubberBand`, `SelectionState`, `SelectionUpdate`, K14 `hit_tolerance_nm`, WD8 `query_rubber_band`) and …
- **2026-11-23** (Canvas) T3.4 done — Orion reference campaign 2 (`3224084`, binary SHA-256 `faea6b7fdc52be5b40ae5aa4aea252eeca8f8947b0fc5a404a82f11ca1ba0744`, 160/160 runs on i5-7300U / HD Graphics 620 / Wayland eDP-1 …
- **2026-11-23** (Canvas) T3.4 needs-human — Orion reference campaign 1 (`4802b62`, binary SHA-256 `eba0bfaa4abd006b028791d4ad0f4a3972343959fe034d2e3a44c6c8bf134770`, 160/160 runs on i5-7300U / HD Graphics 620 / Wayland eDP-1 …
- **2026-11-23** (Wiring) W3.4 done — completed the canvas/tool half of WD8/WQ3 rubber-band selection on top of T4.3. `crates/omnia-canvas/src/selection.rs` adds `SelectionState::from_prefs` and `SelectionState::apply_prefs` …
- **2026-11-23** (Wiring) W2.2 Orion campaign - blocked (WB3 fails). Owner-approved section 2.1 run on Orion, done remotely by the coordinating agent: per-apply sampling added to the WB3 bench and the frozen …
- **2026-11-23** (Agent control) A1.7 done (review fixes) — independent review (a model other than the author) of 8649cb7 requested changes; all fixed on the same branch. (1) Blocking: `serve` dropped a `\r` at the end of the input …

All entries: [Log](Log).
