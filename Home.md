# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 88% | 22 | 0 | 1 | 1 | 1 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 80% | 21 | 0 | 4 | 0 | 1 | Milestone A4: app-hosted mode |
| [Application UI](Application-UI-roadmap) | 75% | 34 | 0 | 4 | 0 | 7 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 60% | 14 | 0 | 8 | 0 | 1 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 14 | 0 | 1 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **74%** | 171 | 0 | 46 | 1 | 12 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

- [W4.4](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/wiring-roadmap.md#w44-maze-router--blocked-not-needed) Maze router · blocked (not needed)

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [A4.1](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/mcp-roadmap.md#a41-app-host-design--needs-human--ha4) App host design · needs-human → HA4
- [U1.9](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/ui-roadmap.md#u19-golden-harness-and-workspace-goldens--needs-human--uh2-signed-2026-12-05) Golden harness and workspace goldens · needs-human → UH2 (signed 2026-12-05)
- [U1.10](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/ui-roadmap.md#u110-gate-milestone-u1--needs-human) Gate: milestone U1 · needs-human
- [U3.2](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/ui-roadmap.md#u32-theme-switching--needs-human) Theme switching · needs-human
- [U4.3](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/ui-roadmap.md#u43-small-sizes--needs-human) Small sizes · needs-human
- [U4.4](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/ui-roadmap.md#u44-scale-factors--needs-human) Scale factors · needs-human
- [U4.6](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/ui-roadmap.md#u46-home-previews--needs-human) Home previews · needs-human
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [S2.3](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/sim-roadmap.md#s23-gate-milestone-s2-dual-engine-parity--orion-solver-bench--needs-human) Gate: Milestone S2 (dual-engine parity & Orion solver bench) · needs-human
- [C1.8](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/context-roadmap.md#c18-gate-milestone-c1--needs-human--hc2) Gate: milestone C1 · needs-human → HC2
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/a2c42692c7c8fd4e2339e8738868ccc39e76448b/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (1)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-07** (Wiring) W3.7 done — all Milestone W3 gate requirements pass on Orion. W2.5 certified the Orion table (WB1–WB4, WB7, T2.7 and 10× WINV on `ff24e25`) and W3.7 recorded passing WB6, T2.7 and 10× WINV on …
- **2026-12-06** (Wiring) W2.5 done — The 200-invocation Orion gate passed at release commit `ff24e25b7b3adc328a84b0cef2fb19cc6fa20963` with `rustc 1.98.1` on the Intel Core i5-7300U at 2.60 GHz (four logical CPUs), Intel HD …
- **2026-12-06** (Wiring) W4.2 done — owner signed off `HW2` after running all 13 Batch 1 Move scenarios on macOS with an Apple M1 Max and debug `omnia-app` build `7d5e434`. Twelve matched the specified result. `TC-move-11` …
- **2026-12-06** (Wiring) W3.7 needs-human — Archived the Orion reference campaign on `716e5fb` (Core i5-7300U, Intel HD Graphics 620 Mesa Vulkan, Linux `7.2.7-arch1-1` Wayland, native `eDP-1` 1920×1080 at 60 Hz, AC, …
- **2026-12-06** (Wiring) W2.5 needs-human — Prepared the 200-invocation Orion gate (`docs/measurements/W2.5/{gate.py,owner-run.sh}`) for WB1–WB4, WB7, and T2.7 with frozen binaries, ten rotating repetitions per case, raw …
- **2026-12-06** (Wiring) W2.5 todo (pre-gate fix on `fix/W2.5-follow-perf-allocs`; W2.5 status unchanged) — Added `FollowScratch` / `plan_follow_in` (`wiring-plan.md` §10): the boundary, flat affected-run buffers …
- **2026-12-06** (Wiring) W4.2 needs-human — created the HW2 manual scenario validation checklist, pre-flight guide, and results tabulation template in `docs/measurements/W4.2.md` covering all 41 expanded `MT: yes` scenarios …
- **2026-12-06** (Wiring) W4.3 done — recorded W2.4's deterministic `bench follow --refusals` (`seed = 42`, `moves = 1000`, non-reference Apple M1 Max macOS diagnostics in `docs/measurements/W2.4.md` and …
- **2026-12-06** (Wiring) W2.4 done — started under the explicit `2026-12-05` owner waiver past `W2.3` (`needs-human`; `T5.4` is `done`). Implemented `bench follow` (`crates/omnia-bench/src/follow.rs`, `lib.rs`, `main.rs`) in …
- **2026-12-06** (Agent control) A4.1 needs-human — specified the Milestone A4 app-hosted architecture in `mcp-plan.md` section 11.6 (`11.6.1`–`11.6.6`), grounded against current `omnia-canvas`, `omnia-app`, `omnia-agent`, …

All entries: [Log](Log).
