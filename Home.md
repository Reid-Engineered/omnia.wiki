# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/6e220773b345d4524a198f57e066caa64eb79ca7/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/6e220773b345d4524a198f57e066caa64eb79ca7/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 73% | 19 | 0 | 7 | 0 | 0 | Milestone A3: jobs |
| [Application UI](Application-UI-roadmap) | 66% | 30 | 0 | 15 | 0 | 0 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 47% | 11 | 0 | 12 | 0 | 0 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 15 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **66%** | 153 | 0 | 74 | 0 | 3 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/6e220773b345d4524a198f57e066caa64eb79ca7/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/6e220773b345d4524a198f57e066caa64eb79ca7/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/6e220773b345d4524a198f57e066caa64eb79ca7/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (12)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-02** (Agent control) A3.2 review follow-up — corrected request cancellation, progress and idle job scheduling (sections 10.4 and 11.5, D8). The stdio reader routes cancellation to the in-flight tool call's token while …
- **2026-12-02** (Agent control) A3.2 done — wired the A3.1 job model over MCP (`mcp-plan.md` §10.4, §10.5, §11.5, §14, `AQ15`). In `crates/omnia-agent`: `catalog.rs` makes `job_status`/`job_cancel` available (all 20 operations now …
- **2026-12-02** (Application UI) U3.3 done — Preferences and Help dialogs (`UD5`, `UD10`, `UD14`, `UD16`, `WD12`, `WK10`, `UQ1`, `UQ5`, `UQ11`, `UQ12`, `UINV1`, `UINV5`, `UINV9`, `UINV12`, `UINV13`, `UTC-wiring-prefs`). Created …
- **2026-12-02** (Application UI) U5.3 done — Clipboard (`T7.1`, `UD3`, `UQ14`, `UQ15`, `UINV2`, `UINV5`, `UINV6`, `UINV14`, `INV4`, `INV11`). `actions.rs`: enabled `CanvasEdits::clipboard` in `CanvasEdits::workspace()` (all four …
- **2026-12-02** (Application UI) U5.2 done — Placement through toolbar part picker, `Place > Part`, and catalog provider (`UD2`, `UD3`, `UQ14`, `UQ15`, `UINV1`, `UINV2`, `UINV5`, `UINV14`, `PD11`, `XD3`, `T5.3`). `actions.rs`: …
- **2026-12-02** (Application UI) U3.4 done — Home screen (`UD15`, `UK8`, `UK13`, `UD12`, `UD3`, `UD9`, `UD7`, `UQ1`, `UQ3`, `UQ7`, `UINV1`, `UINV5`, `UINV14`). New `crates/omnia-app/src/home/{mod.rs,sidebar.rs,cards.rs}`: …
- **2026-12-02** (Application UI) U5.1 done — Routed Undo, Redo, Delete and Select All through `SheetCanvas` and subscribed to the active canvas via `subscribe_history` (UD3, UD6, UINV5, UINV6, UINV14, T5.2 C1–C4). The registry uses …
- **2026-12-02** (Application UI) U4.1 done — Implemented floating instrument frames (`UD5`, `UK10`, `UQ14`, `UQ15`, `UINV1`, `UINV2`, `UINV5`, `UTC-instrument`). New `crates/omnia-app/src/instruments/layer.rs` ( …
- **2026-12-02** (Application UI) U2.8 done — Orion reference campaign (`attempt-em5RKN6c`, `docs/measurements/U2.8/orion-2026-12-01-pass/`) passed every gated check at both `100%` (`1920x1080`) and `125%` (`1536x864`) on clean …
- **2026-12-02** (Simulation) S1.6 done — Implemented `crates/omnia-sim-ngspice/` (`NgspiceEngine: SimEngine`, `NgspiceConfig`, bounded binary framed stdio IPC `protocol`, `SD13` `SourceMap`-attributed error mapping, `SK2` …

All entries: [Log](Log).
