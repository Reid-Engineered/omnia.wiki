# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 24 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 88% | 23 | 0 | 2 | 0 | 1 | Milestone A4: app-hosted mode |
| [Application UI](Application-UI-roadmap) | 75% | 34 | 0 | 3 | 0 | 8 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 69% | 16 | 0 | 6 | 0 | 1 | Milestone S3: live ERC, Run controls, and virtual instruments in `omnia-app` |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 14 | 0 | 1 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **77%** | 177 | 0 | 40 | 0 | 12 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [A4.3](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/mcp-roadmap.md#a43-agent-ghosts-and-approval-dialog--needs-human) Agent ghosts and approval dialog · needs-human
- [U1.9](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ui-roadmap.md#u19-golden-harness-and-workspace-goldens--needs-human--uh2-signed-2026-12-05) Golden harness and workspace goldens · needs-human → UH2 (signed 2026-12-05)
- [U1.10](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ui-roadmap.md#u110-gate-milestone-u1--needs-human) Gate: milestone U1 · needs-human
- [U3.2](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ui-roadmap.md#u32-theme-switching--needs-human) Theme switching · needs-human
- [U3.7](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ui-roadmap.md#u37-home-and-first-boot-goldens--needs-human--uh3) Home and First boot goldens · needs-human → UH3
- [U4.3](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ui-roadmap.md#u43-small-sizes--needs-human) Small sizes · needs-human
- [U4.4](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ui-roadmap.md#u44-scale-factors--needs-human) Scale factors · needs-human
- [U4.6](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ui-roadmap.md#u46-home-previews--needs-human) Home previews · needs-human
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [S4.2](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/sim-roadmap.md#s42-bundled-ngspice-distribution-packaging--final-licence-audit--needs-human-hs2) Bundled `ngspice` distribution packaging & final licence audit · needs-human (HS2)
- [C1.8](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/context-roadmap.md#c18-gate-milestone-c1--needs-human--hc2) Gate: milestone C1 · needs-human → HC2
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/a2c80bd704a3ea2fc602e1f4600c6f279fd46b36/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (4)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-08** (Agent control) A4.3 needs-human — Addressed all 6 Major and 5 Minor findings from PR #282 independent review (`approval.rs`, `agent_host.rs`, `agent_approval_golden.rs`). (1) Major 1 (`AINV13`): Phase-1 entrypoints …
- **2026-12-08** (Agent control) A4.3 needs-human — Implemented agent preview ghosts (`crates/omnia-canvas/src/overlay/agent.rs`) and interactive in-app approval dialog and tier coordinator (`crates/omnia-app/src/approval.rs`) per …
- **2026-12-07** (Wiring) W2.3 done — owner waived the remaining interactive Orion Linux/Wayland `Alt`-during-drag desktop session check to keep development momentum (revisiting later if needed); recorded the dated waiver in …
- **2026-12-07** (Wiring) W4.5 done — certified `WB5` on Orion (`8eb586548a8c98639d96a4d529e2352bd9ba57ac`, Intel Core i5-7300U, Intel HD 620, Arch Linux 7.2.7 KDE Wayland, `eDP-1` 1920×1080 @ 60 Hz 100%, AC mains online, …
- **2026-12-07** (Wiring) W4.5 needs-human — wrote the final wiring report in `docs/wiring-report.md` consolidating certified Orion results from `W2.5` (`ff24e25`: `WB1` `0.025 ms`, `WB2` `0.735 ms`, `WB3` `1.846 ms`, `WB4` …
- **2026-12-07** (Wiring) W3.7 done — all Milestone W3 gate requirements pass on Orion. W2.5 certified the Orion table (WB1–WB4, WB7, T2.7 and 10× WINV on `ff24e25`) and W3.7 recorded passing WB6, T2.7 and 10× WINV on …
- **2026-12-07** (Agent control) A4.2 done — Addressed the PR #277 review (verdict: comment; all five findings were non-blocking and all are fixed). (1) Major: a turn is now panic-safe. `checked_out` runs the service under …
- **2026-12-07** (Agent control) A4.2 done — New `crates/omnia-app/src/agent_host.rs`: `GestureGate`, `GestureBlockReason` (all five §11.6.2 categories), `AppDocHost` (a `DocHost` over `Workspace` tabs, using check-out turns) and …
- **2026-12-07** (Agent control) A4.1 done — Owner approved `HA4` on `2026-12-07`, accepting all five designed defaults in `mcp-plan.md` §11.6.6 (agent ghost visual grammar, approval dialog layout and `Reject` safe default, …
- **2026-12-07** (Application UI) U3.7 needs-human — Home, First boot and dialog goldens (`UD21`, `UD15`, `UK8`, `UK9`, `UQ1`, `UQ9`, `UH3`). New standalone `crates/omnia-app/tests/home_firstboot_golden.rs` (`harness = false`; the …

All entries: [Log](Log).
