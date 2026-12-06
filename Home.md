# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 68% | 17 | 0 | 6 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 80% | 21 | 0 | 5 | 0 | 0 | Milestone A4: app-hosted mode |
| [Application UI](Application-UI-roadmap) | 71% | 32 | 0 | 8 | 0 | 5 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 60% | 14 | 0 | 8 | 0 | 1 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 14 | 0 | 1 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 29% | 7 | 0 | 16 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **70%** | 163 | 0 | 57 | 0 | 10 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [U1.9](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/ui-roadmap.md#u19-golden-harness-and-workspace-goldens--needs-human--uh2) Golden harness and workspace goldens · needs-human → UH2
- [U3.2](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/ui-roadmap.md#u32-theme-switching--needs-human) Theme switching · needs-human
- [U4.3](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/ui-roadmap.md#u43-small-sizes--needs-human) Small sizes · needs-human
- [U4.6](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/ui-roadmap.md#u46-home-previews--needs-human) Home previews · needs-human
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [S2.3](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/sim-roadmap.md#s23-gate-milestone-s2-dual-engine-parity--orion-solver-bench--needs-human) Gate: Milestone S2 (dual-engine parity & Orion solver bench) · needs-human
- [C1.8](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/context-roadmap.md#c18-gate-milestone-c1--needs-human--hc2) Gate: milestone C1 · needs-human → HC2
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/ba656ec8a29622a520848710a945a9d4a3bd9b24/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (4)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-05** (Wiring) W4.1 done — started under explicit 2026-12-05 owner waiver while `W3.7` remains `needs-human` on Orion (all `W3.1`–`W3.6` code is `done` on `main`; no `HW2` checkpoint crossed). Added workspace test …
- **2026-12-05** (Agent control) A3.4 done — owner accepted the Orion `attempt-kDxl6xNm` campaign (run `2026-12-04` at clean `2244096a`; the only subsequent commit on `main`, `6708cf23` / PR #244 `U4.3`, changed UI small-size code …
- **2026-12-05** (Simulation) S4.1 pass-3 review fixes (independent review of #250 at `827d389e`) — Addressed all three remaining findings within `S4.1`'s agent/CLI/schema integration scope without modifying engine-lane crates …
- **2026-12-05** (Simulation) S4.1 pass-2 review fixes (independent review of #250 at `e58dd9ab`) — Merged `origin/main` (`c92ea81`) and fixed both P2 findings within `S4.1`'s agent/CLI/schema integration scope without modifying …
- **2026-12-05** (Simulation) S4.1 review fixes (independent review of #250 at `708efe5a`) — Merged `origin/main` (`ed3e046`) and fixed all three P2 findings within `S4.1`'s agent/CLI/schema integration scope without modifying …
- **2026-12-05** (Simulation) S4.1 done (SD8, SD14, SK5, SQ10, XD4, XD8, AD7, AD8, AD12, AINV5, AINV11) — Started under the 2026-12-05 owner waiver while `S2.3` and `A3.4` remain `needs-human` on Orion (all S2 and A3 code merged …
- **2026-12-05** (Plugins) E1.3 review fixes — Addressed all 3 P1 findings and 1 P2 hardening nit from independent review of PR #247 (`0cb7dc8`): (1) changed `RawThemeVariant.base` to `Option<ThemeBase>` in …
- **2026-12-05** (Plugins) E1.3 done — Implemented GPUI-free Level 0 declarative content bundle loaders and registry in …
- **2026-12-04** (Agent control) A3.4 needs-human — prepared the frozen Milestone A3 Orion gate campaign (`AB1`, `AB2`, `AINV1`–`AINV12`, Milestone A3 job/MCP/batch checks) in `docs/measurements/A3.4/` and …
- **2026-12-04** (Application UI) U4.3 needs-human — Small sizes (`UD12`, `UK1`, `UK11`, `UB3`, `UINV1`, `UINV2`, `UINV5`, `UINV12`, `UQ14`, `UQ15`, `UTC-small`). Toolbar (`chrome/toolbar.rs`): `ToolbarOverflow` gives way in `UD12`'s …

All entries: [Log](Log).
