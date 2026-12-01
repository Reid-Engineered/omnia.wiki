# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/ce80156ef3f509c4ec00a0302814fd9913c5bda8/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/ce80156ef3f509c4ec00a0302814fd9913c5bda8/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 57% | 15 | 0 | 11 | 0 | 0 | Milestone A2: planner-backed tools and parity |
| [Application UI](Application-UI-roadmap) | 31% | 14 | 0 | 31 | 0 | 0 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 26% | 6 | 0 | 15 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 92% | 13 | 0 | 1 | 0 | 0 | Milestone P3: verification and Orion gate |
| [Circuit context](Circuit-context-roadmap) | 20% | 5 | 0 | 20 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **53%** | 122 | 0 | 103 | 0 | 5 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/ce80156ef3f509c4ec00a0302814fd9913c5bda8/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/ce80156ef3f509c4ec00a0302814fd9913c5bda8/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/ce80156ef3f509c4ec00a0302814fd9913c5bda8/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/ce80156ef3f509c4ec00a0302814fd9913c5bda8/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/ce80156ef3f509c4ec00a0302814fd9913c5bda8/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (7)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-30** (Agent control) A2.4 done — added read-only SVG rendering operation `render_svg` (`omnia_render_svg {doc_id, area?, theme}`) in `crates/omnia-agent/src/render.rs` (`INV6`, `K5`–`K8`, `AD8`, `AINV3`, `AINV5`, …
- **2026-11-30** (Agent control) A2.2 done — added optional `invert_follow: bool` (omitted / default `false`) on `move` and `reorient` edit operations (`EditOp::Move`, `EditOp::Reorient`) and built `FollowPolicy` from the session's …
- **2026-11-30** (Agent control) A2.1 done — added read-only planner query operations `route` (`omnia_route`), `snap` (`omnia_snap`) and `hit` (`omnia_hit`) in `crates/omnia-agent/src/plan_tools.rs` backing …
- **2026-11-30** (Agent control) A1.10 done (HA2 accepted) — owner completed the `mcp-plan.md` section 13 safe edit loop against `omnia mcp --root <throwaway-dir>` (built from `44aa0d0`, including PR #182) from an external MCP …
- **2026-11-30** (Agent control) A1.10 needs-human — ran one fresh frozen Orion section 2.1 campaign at clean main `67cce77` (owner-approved, started remotely over SSH after owner-confirmed user apps were closed), with AC, four …
- **2026-11-30** (Application UI) U0.6 done — Tabulated `US1`–`US5` against what each decides in `docs/measurements/U0-results.md` from `U0.3.md`, `U0.4.md` and `U0.5.md`, and updated `ui-plan.md` to match. Outcomes: `US1` (`U0.3`, …
- **2026-11-30** (Simulation) S3.2 done — Review fixes for PR #189. Rail pills clear the supply stubs and reserve their painted margins in label placement. The Wien fixture routes channel B below the negative pill. ERC005 covers …
- **2026-11-30** (Simulation) S3.2 done — Added catalog-backed XSC1, XMM1 and XBP1 symbols and strip placement (SD10, XD3, XD5). Input loads default to 10 MΩ to ground and support ideal open (SQ5). Document ERC reports an unwired …
- **2026-11-30** (Simulation) S1.3 done — Self-check fixes (PR #180): the owner signed off on the widened `ERC009` predicate (recorded in the `SD8` heading); the `SD3` unmodelled-parts bullet and the context plan section 9.4 …
- **2026-11-30** (Simulation) S1.3 done — Review fixes (PR #180): `run_erc` now raises an Error wherever `CircuitIr::lower` would refuse the part: `ERC009` for a `PowerRail`-class part with binding `None` (connected or not), a …

All entries: [Log](Log).
