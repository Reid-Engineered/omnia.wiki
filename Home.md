# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/f4169b11ae8cdb3a07603d9e4c3900fcb5168b4f/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/f4169b11ae8cdb3a07603d9e4c3900fcb5168b4f/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 50% | 13 | 0 | 13 | 0 | 0 | Milestone A2: planner-backed tools and parity |
| [Application UI](Application-UI-roadmap) | 31% | 14 | 0 | 31 | 0 | 0 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 21% | 5 | 0 | 16 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 92% | 13 | 0 | 1 | 0 | 0 | Milestone P3: verification and Orion gate |
| [Circuit context](Circuit-context-roadmap) | 20% | 5 | 0 | 20 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **51%** | 119 | 0 | 106 | 0 | 5 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/f4169b11ae8cdb3a07603d9e4c3900fcb5168b4f/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/f4169b11ae8cdb3a07603d9e4c3900fcb5168b4f/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/f4169b11ae8cdb3a07603d9e4c3900fcb5168b4f/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/f4169b11ae8cdb3a07603d9e4c3900fcb5168b4f/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/f4169b11ae8cdb3a07603d9e4c3900fcb5168b4f/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (10)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-30** (Agent control) A2.1 done — added read-only planner query operations `route` (`omnia_route`), `snap` (`omnia_snap`) and `hit` (`omnia_hit`) in `crates/omnia-agent/src/plan_tools.rs` backing …
- **2026-11-30** (Agent control) A1.10 done (HA2 accepted) — owner completed the `mcp-plan.md` section 13 safe edit loop against `omnia mcp --root <throwaway-dir>` (built from `44aa0d0`, including PR #182) from an external MCP …
- **2026-11-30** (Agent control) A1.10 needs-human — ran one fresh frozen Orion section 2.1 campaign at clean main `67cce77` (owner-approved, started remotely over SSH after owner-confirmed user apps were closed), with AC, four …
- **2026-11-30** (Application UI) U0.6 done — Tabulated `US1`–`US5` against what each decides in `docs/measurements/U0-results.md` from `U0.3.md`, `U0.4.md` and `U0.5.md`, and updated `ui-plan.md` to match. Outcomes: `US1` (`U0.3`, …
- **2026-11-30** (Simulation) S1.3 done — Self-check fixes (PR #180): the owner signed off on the widened `ERC009` predicate (recorded in the `SD8` heading); the `SD3` unmodelled-parts bullet and the context plan section 9.4 …
- **2026-11-30** (Simulation) S1.3 done — Review fixes (PR #180): `run_erc` now raises an Error wherever `CircuitIr::lower` would refuse the part: `ERC009` for a `PowerRail`-class part with binding `None` (connected or not), a …
- **2026-11-29** (Agent control) A1.10 needs-human — executed the frozen Orion campaign (`bash docs/measurements/A1.10/run.sh --with-invariants`) on `orion-laptop` (`i5-7300U`, 2 cores / 4 threads, `HD Graphics 620` [unused, …
- **2026-11-29** (Application UI) U0.3 done — Owner completed `UH1` chrome-gesture verification (`US1`/`US5`, `UD1`, `UG5`, `UG12`, `UD21`) on both machines; raw logs added under `docs/measurements/U0.3/` (`orion-gestures.jsonl`, …
- **2026-11-29** (Simulation) S1.3 done — Implemented deterministic ERC engine in `crates/omnia-sim/src/erc.rs` (re-exported from `crates/omnia-sim/src/lib.rs`): `run_erc(doc, bindings)` and …
- **2026-11-29** (Simulation) S1.2 done (pass-4 review fixes) — Addressed pass-4 independent review finding `B1-b` and nit `N1` on `5ca4ebb`: trimmed and split `.model`/`.subckt` names with `is_spice_head_delim`, refused empty …

All entries: [Log](Log).
