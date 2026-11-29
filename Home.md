# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/064b49856ea0ec44eede8540547313ea0c8dee66/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/064b49856ea0ec44eede8540547313ea0c8dee66/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 42% | 11 | 0 | 14 | 0 | 1 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 26% | 12 | 0 | 32 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 19 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 71% | 10 | 0 | 4 | 0 | 0 | Milestone P1: `omnia-parts`, containers and built-in compiler |
| [Circuit context](Circuit-context-roadmap) | 12% | 3 | 0 | 22 | 0 | 0 | Milestone C1: the engine |
| **All** | **49%** | 102 | 0 | 98 | 0 | 6 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/064b49856ea0ec44eede8540547313ea0c8dee66/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/064b49856ea0ec44eede8540547313ea0c8dee66/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [A1.10](https://github.com/Reid-Engineered/omnia/blob/064b49856ea0ec44eede8540547313ea0c8dee66/mcp-roadmap.md#a110-gate-milestone-a1--needs-human--ha2) Gate: milestone A1 · needs-human → HA2
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/064b49856ea0ec44eede8540547313ea0c8dee66/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/064b49856ea0ec44eede8540547313ea0c8dee66/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/064b49856ea0ec44eede8540547313ea0c8dee66/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human

## In progress

None.

## Ready to start (1)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-28** (Wiring) W3.7 needs-human — prepared the Milestone W3 Orion reference campaign (`WB6` + `T2.7` table, canvas plan §2.1: 10 rotating interleaved repetitions at 100% and 125%, 140 invocations) in …
- **2026-11-28** (Agent control) A1.10 review fixes — addressed all 5 blocking findings and 2 non-blocking notes from PR #165 independent review: (1) split `benches/agent.rs` into an uninstrumented default latency binary (standard …
- **2026-11-28** (Agent control) A1.10 needs-human — prepared Milestone A1 gate (`AB1`, `AB2`, `AINV1`–`AINV12`, `HA2`). Added `crates/omnia-bench/benches/agent.rs` (`[[bench]]` entry and `omnia-agent` dev-dependency in …
- **2026-11-28** (Parts) P2.3 done (review of #163 addressed) — Fixed all five blocking findings from independent review of PR #163: (1) preserved legacy RON struct names with `#[serde(rename = "Sheet")]` on …
- **2026-11-28** (Parts) P2.3 done (`PK9`, `PD3`, `PD8`, `PD10`, `XD1`, `PQ6`, `PINV4`, `PINV9`, `PINV12`, `PTC-offline-omnia`, `PTC-def-lifecycle`, `PTC-instance-refuse`, `PTC-no-lossy-save`, `PTC-hostile-embedded`, …
- **2026-11-26** (Canvas) H4 done — Owner approved the final canvas budget and invariant report (`docs/canvas-report.md`) as-is, closing the canvas roadmap (49/49 tasks). The `W2.3` `drag-part` `B10` miss (`45` allocs/frame …
- **2026-11-26** (Canvas) T7.5 done → H4 — Measured B1–B10 on the Orion reference machine (`Q4`, `B1`–`B10`, `INV1`–`INV13`, `Q5`; Core i5-7300U, HD Graphics 620 Mesa ANV, Linux 7.2.7-arch1-1, KDE Wayland, native `eDP-1` …
- **2026-11-26** (Canvas) T7.3 done — Certified T7.3 on the Orion reference machine (`Q4`, `B4`, `B5`, `B9`, `B10`; `INV11` stub-only zero-sheet-repaint proven by PR #152 tests; Core i5-7300U, HD Graphics 620 Mesa ANV, Linux …
- **2026-11-26** (Canvas) T7.2 done — Implemented net-label placement, `WD9` wire-body splitting, and inline GPUI text editing across `omnia-doc` and `omnia-canvas` (`D2`, `INV2`, `INV4`, `INV5`, `INV6`, `INV10`, `INV11`, …
- **2026-11-26** (Canvas) T7.3 needs-human — Implemented the animated instrument stub content (`T7.3`, `G5`, `G6`, `G8`, `G16`, `D7`, `B8`, `B10`, `INV6`, `INV11`, `Q2`, `Q5`, `UD5`, `UK10`, `UQ6`). Added …

All entries: [Log](Log).
