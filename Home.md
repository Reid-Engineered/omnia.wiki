# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 76% | 20 | 0 | 5 | 0 | 1 | Milestone A3: jobs |
| [Application UI](Application-UI-roadmap) | 71% | 32 | 0 | 10 | 0 | 3 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 56% | 13 | 0 | 10 | 0 | 0 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 14 | 0 | 1 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 25% | 6 | 0 | 17 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **69%** | 159 | 0 | 63 | 0 | 8 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [A3.4](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/mcp-roadmap.md#a34-gate-milestone-a3--needs-human) Gate: milestone A3 · needs-human
- [U1.9](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/ui-roadmap.md#u19-golden-harness-and-workspace-goldens--needs-human--uh2) Golden harness and workspace goldens · needs-human → UH2
- [U3.2](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/ui-roadmap.md#u32-theme-switching--needs-human) Theme switching · needs-human
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [C1.8](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/context-roadmap.md#c18-gate-milestone-c1--needs-human--hc2) Gate: milestone C1 · needs-human → HC2
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/8315bc2bde8dbe97c0f981e8292db6f6b73c5a98/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (4)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-04** (Agent control) A3.4 needs-human — prepared the frozen Milestone A3 Orion gate campaign (`AB1`, `AB2`, `AINV1`–`AINV12`, Milestone A3 job/MCP/batch checks) in `docs/measurements/A3.4/` and …
- **2026-12-04** (Application UI) U5.5 needs-human — Hosted `T7.3`'s animated `omnia_canvas::InstrumentStub` inside `U4.1`'s `FloatingFrame` (`UD5`, `UK10`, `U3.2`/`UD13`, `D7`, `G6`, `B8`, `INV6`, `INV11`, `UINV1`, `UINV2`, `UG19`). …
- **2026-12-04** (Application UI) U3.2 needs-human — Runtime theme switching (`UD13`, `UD14`, `UG12`, `D7`, `UINV1`, `UINV2`, `UINV5`, `UINV13`, `UTC-theme`, `UQ6`). `theme.rs` adds `set_choice` (View > Theme through `SetTheme` on …
- **2026-12-04** (Simulation) S2.2 done (STC-wien-01, SB7, SK5, SINV10, XD1, XD3) — Added the separately modelled RON v3 Wien bridge oscillator fixture (`tests/sim/fixtures/wien-oscillator-sim.ron`) built strictly through public …
- **2026-12-04** (Circuit context) C1.8 needs-human — prepared the one-command Orion reference campaign for `HC2` (`bash docs/measurements/C1.8/run.sh`) and archive validator/summarizer (`docs/measurements/C1.8/summarize.py`) with a …
- **2026-12-03** (Agent control) A3.3 final recheck follow-up — retained the reviewer attribution per the owner's 2026-12-03 rule-1 update (#232). Fixed the remaining cancellation-isolation finding: registry enqueues now create …
- **2026-12-03** (Agent control) A3.3 independent review follow-up — addressed Sonnet review of 9be59c7. Job starts now have a distinct document-scoped Output::JobStarted and JobStart schema definition, restoring mandatory …
- **2026-12-03** (Agent control) A3.3 done — added explicit `apply_job` / `omnia_apply_job` using unchanged AK2/AK3 limits and tier-1 policy (AD2, AD4, AD5, AD8, D8, AQ15). The job captures a fork and wiring preferences, prepares …
- **2026-12-03** (Application UI) U4.5 done — Keyboard reach and focus (`UD20`, `UD3`, `UG8`, `UG9`, `UINV1`, `UINV2`, `UINV3`, `UINV12`, `UQ6`, `UQ14`, `UQ15`). Added `chrome::tab_order` in `crates/omnia-app/src/chrome/mod.rs` …
- **2026-12-03** (Application UI) U3.5 done — First boot screen (`UD15`, `UK9`, `UK1`, `UK7`, `UD1`, `UD3`, `UD10`, `UQ1`, `UQ9`, `UQ12`, `UQ14`, `UINV1`, `UINV5`, `UINV12`, `UTC-first-boot`). Created …

All entries: [Log](Log).
