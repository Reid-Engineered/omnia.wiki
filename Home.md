# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 24 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 88% | 23 | 0 | 3 | 0 | 0 | Milestone A4: app-hosted mode |
| [Application UI](Application-UI-roadmap) | 75% | 34 | 0 | 4 | 0 | 7 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 60% | 14 | 0 | 8 | 0 | 1 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 14 | 0 | 1 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **76%** | 175 | 0 | 44 | 0 | 10 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U1.9](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/ui-roadmap.md#u19-golden-harness-and-workspace-goldens--needs-human--uh2-signed-2026-12-05) Golden harness and workspace goldens · needs-human → UH2 (signed 2026-12-05)
- [U1.10](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/ui-roadmap.md#u110-gate-milestone-u1--needs-human) Gate: milestone U1 · needs-human
- [U3.2](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/ui-roadmap.md#u32-theme-switching--needs-human) Theme switching · needs-human
- [U4.3](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/ui-roadmap.md#u43-small-sizes--needs-human) Small sizes · needs-human
- [U4.4](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/ui-roadmap.md#u44-scale-factors--needs-human) Scale factors · needs-human
- [U4.6](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/ui-roadmap.md#u46-home-previews--needs-human) Home previews · needs-human
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [S2.3](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/sim-roadmap.md#s23-gate-milestone-s2-dual-engine-parity--orion-solver-bench--needs-human) Gate: Milestone S2 (dual-engine parity & Orion solver bench) · needs-human
- [C1.8](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/context-roadmap.md#c18-gate-milestone-c1--needs-human--hc2) Gate: milestone C1 · needs-human → HC2
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/820d64995940d5390b9147e8af13600e18e1ff3c/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (3)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-07** (Wiring) W2.3 done — owner waived the remaining interactive Orion Linux/Wayland `Alt`-during-drag desktop session check to keep development momentum (revisiting later if needed); recorded the dated waiver in …
- **2026-12-07** (Wiring) W4.5 done — certified `WB5` on Orion (`8eb586548a8c98639d96a4d529e2352bd9ba57ac`, Intel Core i5-7300U, Intel HD 620, Arch Linux 7.2.7 KDE Wayland, `eDP-1` 1920×1080 @ 60 Hz 100%, AC mains online, …
- **2026-12-07** (Wiring) W4.5 needs-human — wrote the final wiring report in `docs/wiring-report.md` consolidating certified Orion results from `W2.5` (`ff24e25`: `WB1` `0.025 ms`, `WB2` `0.735 ms`, `WB3` `1.846 ms`, `WB4` …
- **2026-12-07** (Wiring) W3.7 done — all Milestone W3 gate requirements pass on Orion. W2.5 certified the Orion table (WB1–WB4, WB7, T2.7 and 10× WINV on `ff24e25`) and W3.7 recorded passing WB6, T2.7 and 10× WINV on …
- **2026-12-07** (Agent control) A4.2 done — Addressed the PR #277 review (verdict: comment; all five findings were non-blocking and all are fixed). (1) Major: a turn is now panic-safe. `checked_out` runs the service under …
- **2026-12-07** (Agent control) A4.2 done — New `crates/omnia-app/src/agent_host.rs`: `GestureGate`, `GestureBlockReason` (all five §11.6.2 categories), `AppDocHost` (a `DocHost` over `Workspace` tabs, using check-out turns) and …
- **2026-12-07** (Agent control) A4.1 done — Owner approved `HA4` on `2026-12-07`, accepting all five designed defaults in `mcp-plan.md` §11.6.6 (agent ghost visual grammar, approval dialog layout and `Reject` safe default, …
- **2026-12-06** (Wiring) W2.5 done — The 200-invocation Orion gate passed at release commit `ff24e25b7b3adc328a84b0cef2fb19cc6fa20963` with `rustc 1.98.1` on the Intel Core i5-7300U at 2.60 GHz (four logical CPUs), Intel HD …
- **2026-12-06** (Wiring) W4.2 done — owner signed off `HW2` after running all 13 Batch 1 Move scenarios on macOS with an Apple M1 Max and debug `omnia-app` build `7d5e434`. Twelve matched the specified result. `TC-move-11` …
- **2026-12-06** (Wiring) W3.7 needs-human — Archived the Orion reference campaign on `716e5fb` (Core i5-7300U, Intel HD Graphics 620 Mesa Vulkan, Linux `7.2.7-arch1-1` Wayland, native `eDP-1` 1920×1080 at 60 Hz, AC, …

All entries: [Log](Log).
