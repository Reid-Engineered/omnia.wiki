# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/ROADMAP.md) for
product stages and the `docs/plans/*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 50 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 27 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Application UI](Application-UI-roadmap) | 92% | 50 | 0 | 3 | 0 | 1 | Milestone U5: integration and final report |
| [Simulation](Simulation-roadmap) | 96% | 25 | 0 | 0 | 0 | 1 | Milestone S5: multimeter measurement modes & instrument UX |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 80% | 20 | 0 | 1 | 0 | 4 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| [MCU support](MCU-roadmap) | 20% | 3 | 0 | 12 | 0 | 0 | Milestone MC1 — Place and connect the part |
| [Electrical accuracy](Electrical-accuracy-roadmap) | 9% | 2 | 0 | 19 | 0 | 0 | Milestone EA0 — Define and replay cases |
| **All** | **79%** | 225 | 0 | 50 | 0 | 7 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U6.5](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/docs/plans/ui-roadmap.md#u65-gpui-input-modality-invalidation--needs-human-canvas-10-oriongolden-upgrade-gate) GPUI input-modality invalidation · needs-human (canvas §10 Orion/golden upgrade gate)
- [S5.3](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/docs/plans/sim-roadmap.md#s53-figcraft-field-meter-controls--needs-human-windows-visual-review-pending) FigCraft field meter controls · needs-human (Windows visual review pending)
- [C2.5](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/docs/plans/context-roadmap.md#c25-gate-milestone-c2--needs-human--hc3) Gate: milestone C2 · needs-human → HC3
- [C3.3](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/docs/plans/context-roadmap.md#c33-gate-milestone-c3--needs-human--hc4) Gate: milestone C3 · needs-human → HC4
- [C4.4](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/docs/plans/context-roadmap.md#c44-gate-milestone-c4--needs-human--hc5) Gate: milestone C4 · needs-human → HC5
- [C5.2](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/docs/plans/context-roadmap.md#c52-connectivity-refinements--needs-human-optional) Connectivity refinements · needs-human (optional)
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/059708a6b6cb5d1a56a2af72ada9e0ca21e01fbb/docs/plans/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (10)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-20** (Electrical accuracy) EA0.2 review fixes (round 3) — Addressed R1, R2, N7, and N8 from independent Opus re-review of PR #397 at `5c6dd083`: added `ensure_entry_not_relaxed_relative_to` so `from_toml_str` and `merge_local` …
- **2026-12-20** (Electrical accuracy) EA0.2 review fixes (round 2) — Addressed B1, B2, N1, N2, N4, and N5 from independent Opus re-review of PR #397 at `dbf54563`: replaced open `observable: String` with closed `BudgetObservable` enum …
- **2026-12-20** (Electrical accuracy) EA0.2 review fixes — Addressed all 7 blocking findings and follow-ups from independent Opus review of PR #397: bound budgets per `(probe_id, method, profile, integration_method)` and added …
- **2026-12-20** (Electrical accuracy) EA0.2 done — Froze typed accuracy verification contracts in `tests/sim/src/accuracy/{mod,case}.rs` (`ContentDigest`, `SolverProfile`, `EngineTarget`, canonical unprefixed `SiUnit`, …
- **2026-12-19** (MCU support) MC1.0 done — Created GPUI-free `omnia-mcu` (`omnia-doc`, `omnia-circuit`, `sha2 = "0.10"`, `proptest` dev-dep, `iter_over_hash_type = "deny"`, no `avr-emulator`) with shared contracts in …
- **2026-12-19** (Electrical accuracy) EA0.1 follow-up — Assigned window test registration to EA5.1, named EA0.2 placeholders and specified where later tasks freeze budgets under EAK1.
- **2026-12-19** (Electrical accuracy) EA0.1 done — Addressed independent review of EAD2–6 and EAK1. Pinned mutation controls, separated adaptive refinement and window coverage, and scoped EA6 claims to available evidence. HX1–3 remain …
- **2026-12-19** (Electrical accuracy) EA0.1 revised — Updated EAD6, EATC8 and EAQ3 to use published evidence. EA6.1–5 replace the capture workflow. HX1 reviews sources and HX2 reviews the combined report. No laboratory work is required.
- **2026-12-19** (Electrical accuracy) EA0.1 initial — Defined EAD1–6, EAK1, EAINV1–4, EATC1–8 and EAQ1–3. EA0.2 starts implementation. HX1–3 remain open.
- **2026-12-18** (Application UI) U4.6 pre-merge review — Updated from current main, retaining both roadmap histories. Independent review by Claude Sonnet 5.5 of head de94632a reported no correctness blocker and accepted merge with …

All entries: [Log](Log).
