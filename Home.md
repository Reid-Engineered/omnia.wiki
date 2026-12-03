# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/6727976137fc79e6d0a11ccd882936f39d4c639c/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/6727976137fc79e6d0a11ccd882936f39d4c639c/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 76% | 20 | 0 | 6 | 0 | 0 | Milestone A3: jobs |
| [Application UI](Application-UI-roadmap) | 66% | 30 | 0 | 15 | 0 | 0 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 47% | 11 | 0 | 12 | 0 | 0 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 15 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **66%** | 154 | 0 | 73 | 0 | 3 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/6727976137fc79e6d0a11ccd882936f39d4c639c/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/6727976137fc79e6d0a11ccd882936f39d4c639c/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/6727976137fc79e6d0a11ccd882936f39d4c639c/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (12)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-03** (Agent control) A3.3 final recheck follow-up — retained the reviewer attribution per the owner's 2026-12-03 rule-1 update (#232). Fixed the remaining cancellation-isolation finding: registry enqueues now create …
- **2026-12-03** (Agent control) A3.3 independent review follow-up — addressed Sonnet review of 9be59c7. Job starts now have a distinct document-scoped Output::JobStarted and JobStart schema definition, restoring mandatory …
- **2026-12-03** (Agent control) A3.3 done — added explicit `apply_job` / `omnia_apply_job` using unchanged AK2/AK3 limits and tier-1 policy (AD2, AD4, AD5, AD8, D8, AQ15). The job captures a fork and wiring preferences, prepares …
- **2026-12-02** (Agent control) A3.2 review follow-up — corrected request cancellation, progress and idle job scheduling (sections 10.4 and 11.5, D8). The stdio reader routes cancellation to the in-flight tool call's token while …
- **2026-12-02** (Agent control) A3.2 done — wired the A3.1 job model over MCP (`mcp-plan.md` §10.4, §10.5, §11.5, §14, `AQ15`). In `crates/omnia-agent`: `catalog.rs` makes `job_status`/`job_cancel` available (all 20 operations now …
- **2026-12-02** (Application UI) U3.3 done — Preferences and Help dialogs (`UD5`, `UD10`, `UD14`, `UD16`, `WD12`, `WK10`, `UQ1`, `UQ5`, `UQ11`, `UQ12`, `UINV1`, `UINV5`, `UINV9`, `UINV12`, `UINV13`, `UTC-wiring-prefs`). Created …
- **2026-12-02** (Application UI) U5.3 done — Clipboard (`T7.1`, `UD3`, `UQ14`, `UQ15`, `UINV2`, `UINV5`, `UINV6`, `UINV14`, `INV4`, `INV11`). `actions.rs`: enabled `CanvasEdits::clipboard` in `CanvasEdits::workspace()` (all four …
- **2026-12-02** (Application UI) U5.2 done — Placement through toolbar part picker, `Place > Part`, and catalog provider (`UD2`, `UD3`, `UQ14`, `UQ15`, `UINV1`, `UINV2`, `UINV5`, `UINV14`, `PD11`, `XD3`, `T5.3`). `actions.rs`: …
- **2026-12-02** (Application UI) U3.4 done — Home screen (`UD15`, `UK8`, `UK13`, `UD12`, `UD3`, `UD9`, `UD7`, `UQ1`, `UQ3`, `UQ7`, `UINV1`, `UINV5`, `UINV14`). New `crates/omnia-app/src/home/{mod.rs,sidebar.rs,cards.rs}`: …
- **2026-12-02** (Application UI) U5.1 done — Routed Undo, Redo, Delete and Select All through `SheetCanvas` and subscribed to the active canvas via `subscribe_history` (UD3, UD6, UINV5, UINV6, UINV14, T5.2 C1–C4). The registry uses …

All entries: [Log](Log).
