# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/1bdff959e9dd51a82d2bd865c29c54f7d476ac14/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/1bdff959e9dd51a82d2bd865c29c54f7d476ac14/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 69% | 18 | 0 | 8 | 0 | 0 | Milestone A3: jobs |
| [Application UI](Application-UI-roadmap) | 57% | 26 | 0 | 19 | 0 | 0 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 47% | 11 | 0 | 12 | 0 | 0 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 15 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **64%** | 148 | 0 | 79 | 0 | 3 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/1bdff959e9dd51a82d2bd865c29c54f7d476ac14/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/1bdff959e9dd51a82d2bd865c29c54f7d476ac14/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/1bdff959e9dd51a82d2bd865c29c54f7d476ac14/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (14)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-02** (Application UI) U5.1 done — Routed Undo, Redo, Delete and Select All through `SheetCanvas` and subscribed to the active canvas via `subscribe_history` (UD3, UD6, UINV5, UINV6, UINV14, T5.2 C1–C4). The registry uses …
- **2026-12-02** (Application UI) U4.1 done — Implemented floating instrument frames (`UD5`, `UK10`, `UQ14`, `UQ15`, `UINV1`, `UINV2`, `UINV5`, `UTC-instrument`). New `crates/omnia-app/src/instruments/layer.rs` ( …
- **2026-12-02** (Application UI) U2.8 done — Orion reference campaign (`attempt-em5RKN6c`, `docs/measurements/U2.8/orion-2026-12-01-pass/`) passed every gated check at both `100%` (`1920x1080`) and `125%` (`1536x864`) on clean …
- **2026-12-02** (Simulation) S1.6 done — Implemented `crates/omnia-sim-ngspice/` (`NgspiceEngine: SimEngine`, `NgspiceConfig`, bounded binary framed stdio IPC `protocol`, `SD13` `SourceMap`-attributed error mapping, `SK2` …
- **2026-12-02** (Simulation) S0.4 done — Completed the Orion Linux (`i5-7300U`, Intel HD 620 / `Mesa 26.2.3-arch1.1`, Arch Linux `7.2.7-arch1-1`, Wayland fullscreen eDP-1 `1920x1080 @ 60.008 Hz`, AC `Mains=1`, `4x performance` …
- **2026-12-02** (Simulation) S0.3 done — Owner approved Option 1 in session on 2026-12-02 (recorded in PR #216) for `src/frontend/numparam` (LGPLv2+) in `docs/measurements/S0.3.md`: amended `SD12` and `SINV11` in `sim-plan.md` …
- **2026-12-02** (Parts) P3.1 done (`HP1` accepted) — PR #215 merged to `main` (`660d3a4`, zero Rust/plan diff vs `cbc08e0`), PR #179 passed independent review and all 5 CI checks (`a1f0cb8`), and the owner accepted `HP1` …
- **2026-12-02** (Parts) P3.1 needs-human (`HP1`) — All dependencies (`U2.8`, `A1.10`) are `done`. Ran the full Orion reference campaign (`docs/measurements/P3.1/run.sh`, section 2.1; remote start via …
- **2026-12-01** (Agent control) A2.5 done — owner accepted the Orion campaign at `4db5783`. AB1 median run p99 was 0.153051 ms (0.092508–0.223181 ms); AB2 was 4.301479 ms (3.193685–4.884109 ms), with 3,170,004 B peak extra heap …
- **2026-12-01** (Agent control) A2.5 needs-human — updated from main with the A3.1 log retained. The reviewed runner now verifies the reference CPU and DMI product before building, records tracked source hashes and build overrides, …

All entries: [Log](Log).
