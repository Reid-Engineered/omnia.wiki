# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/2b4cbf8d694d2fd40a6ae0d26f8a4aef52fb0e1f/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/2b4cbf8d694d2fd40a6ae0d26f8a4aef52fb0e1f/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 69% | 18 | 0 | 8 | 0 | 0 | Milestone A3: jobs |
| [Application UI](Application-UI-roadmap) | 51% | 23 | 0 | 21 | 0 | 1 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 34% | 8 | 0 | 13 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 92% | 13 | 0 | 1 | 0 | 0 | Milestone P3: verification and Orion gate |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 15 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **61%** | 141 | 0 | 83 | 0 | 6 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/2b4cbf8d694d2fd40a6ae0d26f8a4aef52fb0e1f/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/2b4cbf8d694d2fd40a6ae0d26f8a4aef52fb0e1f/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [U2.8](https://github.com/Reid-Engineered/omnia/blob/2b4cbf8d694d2fd40a6ae0d26f8a4aef52fb0e1f/ui-roadmap.md#u28-gate-milestone-u2--needs-human) Gate: milestone U2 · needs-human
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/2b4cbf8d694d2fd40a6ae0d26f8a4aef52fb0e1f/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/2b4cbf8d694d2fd40a6ae0d26f8a4aef52fb0e1f/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/2b4cbf8d694d2fd40a6ae0d26f8a4aef52fb0e1f/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (13)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-01** (Agent control) A2.5 done — owner accepted the Orion campaign at `4db5783`. AB1 median run p99 was 0.153051 ms (0.092508–0.223181 ms); AB2 was 4.301479 ms (3.193685–4.884109 ms), with 3,170,004 B peak extra heap …
- **2026-12-01** (Agent control) A2.5 needs-human — updated from main with the A3.1 log retained. The reviewed runner now verifies the reference CPU and DMI product before building, records tracked source hashes and build overrides, …
- **2026-12-01** (Agent control) A2.5 needs-human — prepared the frozen Orion repeat of A1.10 (`AB1`, `AB2`, `AINV1`–`AINV12`) in `docs/measurements/A2.5/`. On arm64 at `d52c34b`, the 1,280-case fork property, dependency check, 29 …
- **2026-12-01** (Agent control) A3.1 done — added the transport-neutral, async-free step-function job model in `crates/omnia-agent/src/jobs.rs` and re-exported its public API from `crates/omnia-agent/src/lib.rs` (`mcp-plan.md` …
- **2026-12-01** (Application UI) U2.8 needs-human — Milestone U2 gate harness and Orion section 2.1 campaign prepared (`UB2`, `UB4`, `UB6`, `UB9`, `UB10`, `UTC-idle`, `UINV5`–`UINV10`, `UINV13`, `UINV14`, `UQ16`). Per dated owner …
- **2026-12-01** (Application UI) U2.7 review fixes — Independent review (`claude-opus-5-5`, PR #210): resolved 1 major, 7 minor, and 5 nit findings. (1) M1 multi-instance locking: added `<id>.lock` (`std::fs::File::try_lock`, zero …
- **2026-12-01** (Application UI) U2.7 done — Autosave and recovery (`UD9`, `UD10`, `UD11`, `UD14`, `UK12`, `UQ5`, `UINV1`, `UINV2`, `UINV9`, `UINV10`, `UINV13`, `UINV14`, `UB10`, `UTC-recovery`). New …
- **2026-12-01** (Application UI) U2.5 done — Edit actions and enabled states (`UD3`, `UINV1`, `UINV5`, `UINV6`, `UINV14`, `UTC-disabled`). `actions.rs`: added `CanvasEdits::workspace()` enabling `undo: true` while keeping `delete`, …
- **2026-12-01** (Application UI) U2.4 done — Dialogs, modal layer, and toasts (`UD5`, `UD7`, `UD11`, `UK12`, `UINV1`, `UINV2`, `UINV7`, `UINV9`, `UINV13`, `UINV14`, `UQ14`, `UQ15`, `UTC-close-dirty`, `UTC-quit-dirty`, …
- **2026-12-01** (Application UI) U2.3 done — File actions (UD7, UD8, UG4, UG10, UINV1, UINV7, UINV14, PD8, PTC-unknown-symbol, UTC-open, UTC-open-twice, UTC-open-bad, UTC-open-drop, UTC-save-untitled, UTC-save-cancel, …

All entries: [Log](Log).
