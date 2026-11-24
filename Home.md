# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/d39778bd857de6ae505f220e56d35ee9c7a44d57/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/d39778bd857de6ae505f220e56d35ee9c7a44d57/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 76% | 35 | 0 | 10 | 0 | 1 | Milestone 4: selection and nets |
| [Wiring](Wiring-roadmap) | 48% | 12 | 1 | 12 | 0 | 0 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 34% | 9 | 0 | 17 | 0 | 0 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 24% | 11 | 0 | 33 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 21 | 0 | 0 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 14% | 2 | 0 | 12 | 0 | 0 | Milestone P0: plan, decisions and spike |
| [Circuit context](Circuit-context-roadmap) | 8% | 2 | 0 | 23 | 0 | 0 | Milestone C1: the engine |
| **All** | **35%** | 73 | 1 | 128 | 0 | 2 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [T4.6](https://github.com/Reid-Engineered/omnia/blob/d39778bd857de6ae505f220e56d35ee9c7a44d57/canvas-roadmap.md#t46-gate-milestone-4--needs-human) Gate: milestone 4 · needs-human
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/d39778bd857de6ae505f220e56d35ee9c7a44d57/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1

## In progress

- [W3.5](https://github.com/Reid-Engineered/omnia/blob/d39778bd857de6ae505f220e56d35ee9c7a44d57/wiring-roadmap.md#w35-delete-with-wires--doing-doc-half-delete-with_wires-done-tool-half-waits-t53) Delete with wires · doing (doc half: Delete with_wires done; tool half waits T5.3)

## Ready to start (6)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-24** (Canvas) T4.6 needs-human — made the owner-run campaign one command: `docs/measurements/T4.6/owner-run.sh` (`--check` for preflight only). It wraps the frozen `gate.py` unchanged. It refuses to start over SSH …
- **2026-11-24** (Canvas) T4.6 needs-human — prepared the next Orion campaign. T1.6's attribution rejected every hover trace because the hover driver (#120) draws three startup frames before its warm-up; `bench run` now …
- **2026-11-23** (Canvas) T4.6 needs-human — completed the 150-invocation post-fix Orion schedule from clean main `b6c7981`. Frozen script returned fail (exit 1). All 20 hover reports passed sampling and INV11 but their …
- **2026-11-23** (Canvas) T4.6 needs-human — Orion hover reports exposed an extra draw in the startup count. The hover driver now primes the window and starts its scripted warm-up from a profiler snapshot, so the harness …
- **2026-11-23** (Canvas) T4.6 needs-human — ran all 150 invocations on Orion at clean main `9abfe05` under §2.1 (AC, four performance governors, active 1920×1080 Wayland panel at 60 Hz, 100%/125%, Baloo suspended). Frozen …
- **2026-11-23** (Canvas) T4.6 needs-human — Milestone 4 gate prepared; awaiting Orion reference campaign (`docs/measurements/T4.6/gate.py`). Implemented `bench run --script hover` in `crates/omnia-bench/src/hover.rs` (wired …
- **2026-11-23** (Canvas) T4.4 done — implemented `crates/omnia-canvas/src/overlay/net.rs` (`NetHighlight` and `paint_wires`), integrated into `crates/omnia-canvas/src/overlay.rs` (`OverlayView::highlighted_nets`, …
- **2026-11-23** (Canvas) T4.5 done — implemented `crates/omnia-canvas/src/camera_anim.rs` (`VIEW_ANIM_DURATION` 150 ms K13, `FIT_FILL_FRACTION` 0.9, `ease_out`, `doc_bounds`, `selection_bounds`, `fit_rect_camera`, …
- **2026-11-23** (Canvas) T2.9 done — Clean Orion reference gate (owner-approved, run remotely by the coordinating agent over SSH into the local Wayland session): `docs/measurements/T2.9/gate.py run` at `main` `b147027`, …
- **2026-11-23** (Canvas) T4.3 done — implemented `crates/omnia-canvas/src/selection.rs` (`Selection`, `RubberBand`, `SelectionState`, `SelectionUpdate`, K14 `hit_tolerance_nm`, WD8 `query_rubber_band`) and …

All entries: [Log](Log).
