# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/4f0b05a1463fb3d3e4e654263bdd516b99478668/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/4f0b05a1463fb3d3e4e654263bdd516b99478668/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 65% | 17 | 0 | 9 | 0 | 0 | Milestone A2: planner-backed tools and parity |
| [Application UI](Application-UI-roadmap) | 48% | 22 | 0 | 23 | 0 | 0 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 34% | 8 | 0 | 13 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 92% | 13 | 0 | 1 | 0 | 0 | Milestone P3: verification and Orion gate |
| [Circuit context](Circuit-context-roadmap) | 36% | 9 | 0 | 16 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **60%** | 138 | 0 | 87 | 0 | 5 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/4f0b05a1463fb3d3e4e654263bdd516b99478668/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/4f0b05a1463fb3d3e4e654263bdd516b99478668/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/4f0b05a1463fb3d3e4e654263bdd516b99478668/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/4f0b05a1463fb3d3e4e654263bdd516b99478668/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/4f0b05a1463fb3d3e4e654263bdd516b99478668/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (14)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-01** (Agent control) A3.1 done — added the transport-neutral, async-free step-function job model in `crates/omnia-agent/src/jobs.rs` and re-exported its public API from `crates/omnia-agent/src/lib.rs` (`mcp-plan.md` …
- **2026-12-01** (Application UI) U2.5 done — Edit actions and enabled states (`UD3`, `UINV1`, `UINV5`, `UINV6`, `UINV14`, `UTC-disabled`). `actions.rs`: added `CanvasEdits::workspace()` enabling `undo: true` while keeping `delete`, …
- **2026-12-01** (Application UI) U2.4 done — Dialogs, modal layer, and toasts (`UD5`, `UD7`, `UD11`, `UK12`, `UINV1`, `UINV2`, `UINV7`, `UINV9`, `UINV13`, `UINV14`, `UQ14`, `UQ15`, `UTC-close-dirty`, `UTC-quit-dirty`, …
- **2026-12-01** (Application UI) U2.3 done — File actions (UD7, UD8, UG4, UG10, UINV1, UINV7, UINV14, PD8, PTC-unknown-symbol, UTC-open, UTC-open-twice, UTC-open-bad, UTC-open-drop, UTC-save-untitled, UTC-save-cancel, …
- **2026-12-01** (Simulation) S0.3 needs-human — Completed the headless CPU-only Orion Linux (`i5-7300U`, Arch Linux `7.2.7-arch1-1`, AC `Mains online=1`, `performance` governors across all 4 CPUs, `balooctl6` suspended) …
- **2026-12-01** (Simulation) S1.5 done — Owner decision 2026-12-01 approved ignoring `RUSTSEC-2024-0436` (`paste` unmaintained, reached transitively through pinned `risc-c` via `faer`/`gemm`/`pulp`/`peroxide`) in `deny.toml` …
- **2026-12-01** (Circuit context) C1.6 done — implemented all 11 Tier 0 findings of §9.4 (`pin.unconnected`, `net.single_pin`, `label.dangling`, `net.no_pins`, `names.multiple`, `names.case`, `designator.duplicate`, …
- **2026-12-01** (Circuit context) C1.5 done — implemented budgeted circuit views, cursors, handle resolution, `OutlineCache`, `lines/1` and JSON rendering, and strict `CK9` escaping/parser in `crates/omnia-circuit/src/view/` …
- **2026-11-30** (Agent control) A2.3 done — added optional `with_wires: bool` (omitted / default `false` per `WQ4`) to `EditOp::Delete` (`delete`), mapping `with_wires` directly onto `Command::Delete { items, with_wires }` (`WD10`) …
- **2026-11-30** (Agent control) A2.4 done — added read-only SVG rendering operation `render_svg` (`omnia_render_svg {doc_id, area?, theme}`) in `crates/omnia-agent/src/render.rs` (`INV6`, `K5`–`K8`, `AD8`, `AINV3`, `AINV5`, …

All entries: [Log](Log).
