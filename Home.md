# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 76% | 20 | 0 | 5 | 0 | 1 | Milestone A3: jobs |
| [Application UI](Application-UI-roadmap) | 71% | 32 | 0 | 8 | 0 | 5 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 56% | 13 | 0 | 9 | 0 | 1 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 14 | 0 | 1 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 25% | 6 | 0 | 17 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **69%** | 159 | 0 | 60 | 0 | 11 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [A3.4](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/mcp-roadmap.md#a34-gate-milestone-a3--needs-human) Gate: milestone A3 · needs-human
- [U1.9](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/ui-roadmap.md#u19-golden-harness-and-workspace-goldens--needs-human--uh2) Golden harness and workspace goldens · needs-human → UH2
- [U3.2](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/ui-roadmap.md#u32-theme-switching--needs-human) Theme switching · needs-human
- [U4.3](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/ui-roadmap.md#u43-small-sizes--needs-human) Small sizes · needs-human
- [U4.6](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/ui-roadmap.md#u46-home-previews--needs-human) Home previews · needs-human
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [S2.3](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/sim-roadmap.md#s23-gate-milestone-s2-dual-engine-parity--orion-solver-bench--needs-human) Gate: Milestone S2 (dual-engine parity & Orion solver bench) · needs-human
- [C1.8](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/context-roadmap.md#c18-gate-milestone-c1--needs-human--hc2) Gate: milestone C1 · needs-human → HC2
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/6708cf23d145f90aff484ad807704b008e817686/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (1)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-04** (Agent control) A3.4 needs-human — prepared the frozen Milestone A3 Orion gate campaign (`AB1`, `AB2`, `AINV1`–`AINV12`, Milestone A3 job/MCP/batch checks) in `docs/measurements/A3.4/` and …
- **2026-12-04** (Application UI) U4.3 needs-human — Small sizes (`UD12`, `UK1`, `UK11`, `UB3`, `UINV1`, `UINV2`, `UINV5`, `UINV12`, `UQ14`, `UQ15`, `UTC-small`). Toolbar (`chrome/toolbar.rs`): `ToolbarOverflow` gives way in `UD12`'s …
- **2026-12-04** (Application UI) U4.6 needs-human — Home card schematic previews (`UD15`, `D4`, `D5`, `K5`, `K9`, `INV6`, `UINV1`, `UINV10`, `UB1`, `UB10`, `UD7`). New `crates/omnia-app/src/home/preview.rs` (`pub mod preview;` and …
- **2026-12-04** (Application UI) U5.5 needs-human — Hosted `T7.3`'s animated `omnia_canvas::InstrumentStub` inside `U4.1`'s `FloatingFrame` (`UD5`, `UK10`, `U3.2`/`UD13`, `D7`, `G6`, `B8`, `INV6`, `INV11`, `UINV1`, `UINV2`, `UG19`). …
- **2026-12-04** (Application UI) U3.2 needs-human — Runtime theme switching (`UD13`, `UD14`, `UG12`, `D7`, `UINV1`, `UINV2`, `UINV5`, `UINV13`, `UTC-theme`, `UQ6`). `theme.rs` adds `set_choice` (View > Theme through `SetTheme` on …
- **2026-12-04** (Simulation) S2.3 needs-human — Implemented the Milestone S2 gate harness and recorded non-reference M1 Max runs, leaving reference certification (`SB1`–`SB4`) for Orion: added `StressSheet::Modelled1k` …
- **2026-12-04** (Simulation) S2.2 done (STC-wien-01, SB7, SK5, SINV10, XD1, XD3) — Added the separately modelled RON v3 Wien bridge oscillator fixture (`tests/sim/fixtures/wien-oscillator-sim.ron`) built strictly through public …
- **2026-12-04** (Circuit context) C1.8 needs-human — prepared the one-command Orion reference campaign for `HC2` (`bash docs/measurements/C1.8/run.sh`) and archive validator/summarizer (`docs/measurements/C1.8/summarize.py`) with a …
- **2026-12-03** (Agent control) A3.3 final recheck follow-up — retained the reviewer attribution per the owner's 2026-12-03 rule-1 update (#232). Fixed the remaining cancellation-isolation finding: registry enqueues now create …
- **2026-12-03** (Agent control) A3.3 independent review follow-up — addressed Sonnet review of 9be59c7. Job starts now have a distinct document-scoped Output::JobStarted and JobStart schema definition, restoring mandatory …

All entries: [Log](Log).
