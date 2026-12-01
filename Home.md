# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/c98109900db2ee874e7d9cc2474489b46f8b5b80/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/c98109900db2ee874e7d9cc2474489b46f8b5b80/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 61% | 16 | 0 | 10 | 0 | 0 | Milestone A2: planner-backed tools and parity |
| [Application UI](Application-UI-roadmap) | 44% | 20 | 0 | 25 | 0 | 0 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 34% | 8 | 0 | 13 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 92% | 13 | 0 | 1 | 0 | 0 | Milestone P3: verification and Orion gate |
| [Circuit context](Circuit-context-roadmap) | 32% | 8 | 0 | 17 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **58%** | 134 | 0 | 91 | 0 | 5 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/c98109900db2ee874e7d9cc2474489b46f8b5b80/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/c98109900db2ee874e7d9cc2474489b46f8b5b80/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/c98109900db2ee874e7d9cc2474489b46f8b5b80/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/c98109900db2ee874e7d9cc2474489b46f8b5b80/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/c98109900db2ee874e7d9cc2474489b46f8b5b80/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (13)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-01** (Application UI) U2.3 done — File actions (UD7, UD8, UG4, UG10, UINV1, UINV7, UINV14, PD8, PTC-unknown-symbol, UTC-open, UTC-open-twice, UTC-open-bad, UTC-open-drop, UTC-save-untitled, UTC-save-cancel, …
- **2026-12-01** (Simulation) S1.5 done — Owner decision 2026-12-01 approved ignoring `RUSTSEC-2024-0436` (`paste` unmaintained, reached transitively through pinned `risc-c` via `faer`/`gemm`/`pulp`/`peroxide`) in `deny.toml` …
- **2026-12-01** (Circuit context) C1.5 done — implemented budgeted circuit views, cursors, handle resolution, `OutlineCache`, `lines/1` and JSON rendering, and strict `CK9` escaping/parser in `crates/omnia-circuit/src/view/` …
- **2026-11-30** (Agent control) A2.3 done — added optional `with_wires: bool` (omitted / default `false` per `WQ4`) to `EditOp::Delete` (`delete`), mapping `with_wires` directly onto `Command::Delete { items, with_wires }` (`WD10`) …
- **2026-11-30** (Agent control) A2.4 done — added read-only SVG rendering operation `render_svg` (`omnia_render_svg {doc_id, area?, theme}`) in `crates/omnia-agent/src/render.rs` (`INV6`, `K5`–`K8`, `AD8`, `AINV3`, `AINV5`, …
- **2026-11-30** (Agent control) A2.2 done — added optional `invert_follow: bool` (omitted / default `false`) on `move` and `reorient` edit operations (`EditOp::Move`, `EditOp::Reorient`) and built `FollowPolicy` from the session's …
- **2026-11-30** (Agent control) A2.1 done — added read-only planner query operations `route` (`omnia_route`), `snap` (`omnia_snap`) and `hit` (`omnia_hit`) in `crates/omnia-agent/src/plan_tools.rs` backing …
- **2026-11-30** (Agent control) A1.10 done (HA2 accepted) — owner completed the `mcp-plan.md` section 13 safe edit loop against `omnia mcp --root <throwaway-dir>` (built from `44aa0d0`, including PR #182) from an external MCP …
- **2026-11-30** (Agent control) A1.10 needs-human — ran one fresh frozen Orion section 2.1 campaign at clean main `67cce77` (owner-approved, started remotely over SSH after owner-confirmed user apps were closed), with AC, four …
- **2026-11-30** (Application UI) U1.8 merge with U2.2 - Merged `origin/main` (`dd1b22b`, U2.2 documents and tabs) into the U1.8 branch. The `workspace.rs` conflict was the anticipated integration: U2.2 supplied document counts and …

All entries: [Log](Log).
