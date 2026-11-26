# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/5331a78ae1682d3c9f8860a4f261b22e4ee6ce83/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/5331a78ae1682d3c9f8860a4f261b22e4ee6ce83/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 95% | 46 | 0 | 1 | 0 | 1 | Milestone 7: finish |
| [Wiring](Wiring-roadmap) | 56% | 14 | 0 | 10 | 0 | 1 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 42% | 11 | 0 | 15 | 0 | 0 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 26% | 12 | 0 | 32 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 19 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 50% | 7 | 0 | 7 | 0 | 0 | Milestone P1: `omnia-parts`, containers and built-in compiler |
| [Circuit context](Circuit-context-roadmap) | 12% | 3 | 0 | 22 | 0 | 0 | Milestone C1: the engine |
| **All** | **46%** | 95 | 0 | 106 | 0 | 5 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [T7.3](https://github.com/Reid-Engineered/omnia/blob/5331a78ae1682d3c9f8860a4f261b22e4ee6ce83/canvas-roadmap.md#t73-instrument-window-stub--needs-human) Instrument window stub · needs-human
- [W2.3](https://github.com/Reid-Engineered/omnia/blob/5331a78ae1682d3c9f8860a4f261b22e4ee6ce83/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/5331a78ae1682d3c9f8860a4f261b22e4ee6ce83/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/5331a78ae1682d3c9f8860a4f261b22e4ee6ce83/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/5331a78ae1682d3c9f8860a4f261b22e4ee6ce83/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human

## In progress

None.

## Ready to start (5)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-26** (Canvas) T7.2 done — Implemented net-label placement, `WD9` wire-body splitting, and inline GPUI text editing across `omnia-doc` and `omnia-canvas` (`D2`, `INV2`, `INV4`, `INV5`, `INV6`, `INV10`, `INV11`, …
- **2026-11-26** (Canvas) T7.3 needs-human — Implemented the animated instrument stub content (`T7.3`, `G5`, `G6`, `G8`, `G16`, `D7`, `B8`, `B10`, `INV6`, `INV11`, `Q2`, `Q5`, `UD5`, `UK10`, `UQ6`). Added …
- **2026-11-26** (Canvas) T7.1 done — Implemented copy and paste across `omnia-doc` and `omnia-canvas` (`D2`, `K1`, `K2`, `INV2`, `INV4`, `INV5`, `INV6`, `INV10`, `INV11`, `B10`, `C4`, `UD3`, `WD9`, `WD10`). Added …
- **2026-11-26** (Canvas) T7.4 done — Audited all scale-factor caches across `sheet.rs` and `sheet/{lod,symbols,text,wires}.rs` (`S8`, `D4`, `D6`, `G12`, `G15`): confirmed no Omnia-side cache retains stale scale-dependent …
- **2026-11-26** (Canvas) T6.4 review — Independent review approved the Orion certification evidence. Clarified that invariant command/env provenance is in the coordinating execution record rather than the bare cargo log; …
- **2026-11-26** (Canvas) T6.4 done — Orion reference campaign on clean fecb2c1, frozen gate unchanged: all 160 invocations passed at 100% and 125% (43m 37s); all 120 motion attribution checks passed with zero over-limit …
- **2026-11-26** (Canvas) T6.4  needs-human  Prepared Milestone 6 gate (`B2`–`B6`, `B9`, `B10`, `INV2`, `INV5`, `INV9`, `INV10`, `INV11`). Added `crates/omnia-bench/src/drag_wire.rs` and wired `--script drag-wire` (native + …
- **2026-11-26** (Wiring) W2.3 review fixes — needs-human. Addressed PR #155 independent review findings: (1) P1-1 — corrected `docs/measurements/W2.3.md` to match `WK10` (`follow_pin_threshold = 10` instead of `8`, noting …
- **2026-11-26** (Wiring) W2.3 needs-human — implemented live move follow preview, mid-drag modifier and reorientation updates, refusal handling, and `SheetCanvas::set_wiring_prefs` (`WD3`, `WD4`, `WD11`, `WD12`, `WK3`, …
- **2026-11-25** (Canvas) T6.2 review fixes  done  Addressed independent review findings on PR #147 (`claude-opus-5-5`, verdict approve, 0 P0/P1, 3 P2 + nits): guarded `SheetCanvas` Space key-repeat (`space_consumed_by_wire`) …

All entries: [Log](Log).
