# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/e8dc8e7e48455f550232801f864154d81244dec9/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/e8dc8e7e48455f550232801f864154d81244dec9/AGENTS.md)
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
| [Parts](Parts-roadmap) | 78% | 11 | 0 | 3 | 0 | 0 | Milestone P2: `omnia-doc` embedding, commands and RON v3 |
| [Circuit context](Circuit-context-roadmap) | 12% | 3 | 0 | 22 | 0 | 0 | Milestone C1: the engine |
| **All** | **50%** | 103 | 0 | 97 | 0 | 6 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/e8dc8e7e48455f550232801f864154d81244dec9/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/e8dc8e7e48455f550232801f864154d81244dec9/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [A1.10](https://github.com/Reid-Engineered/omnia/blob/e8dc8e7e48455f550232801f864154d81244dec9/mcp-roadmap.md#a110-gate-milestone-a1--needs-human--ha2) Gate: milestone A1 · needs-human → HA2
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/e8dc8e7e48455f550232801f864154d81244dec9/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/e8dc8e7e48455f550232801f864154d81244dec9/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/e8dc8e7e48455f550232801f864154d81244dec9/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human

## In progress

None.

## Ready to start (1)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-28** (Wiring) W3.7 needs-human — prepared the Milestone W3 Orion reference campaign (`WB6` + `T2.7` table, canvas plan §2.1: 10 rotating interleaved repetitions at 100% and 125%, 140 invocations) in …
- **2026-11-28** (Agent control) A1.10 review fixes — addressed all 5 blocking findings and 2 non-blocking notes from PR #165 independent review: (1) split `benches/agent.rs` into an uninstrumented default latency binary (standard …
- **2026-11-28** (Agent control) A1.10 needs-human — prepared Milestone A1 gate (`AB1`, `AB2`, `AINV1`–`AINV12`, `HA2`). Added `crates/omnia-bench/benches/agent.rs` (`[[bench]]` entry and `omnia-agent` dev-dependency in …
- **2026-11-28** (Parts) P1.5 done (review of #164 addressed) — Fixed all four blocking findings and both non-blocking notes from the independent review of PR #164: (1) mounted directory stale-metadata drift — stored the …
- **2026-11-28** (Parts) P1.5 done (`PB1`–`PB3`, `PD2`, `PD9`, `PD10`, `PINV2`, `PINV8`–`PINV10`, `PTC-opart-roundtrip`, `PTC-hostile-opart`, `PTC-hash-provenance`) — Implemented `Catalog::mount_opart`, …
- **2026-11-28** (Parts) P2.3 done (review of #163 addressed) — Fixed all five blocking findings from independent review of PR #163: (1) preserved legacy RON struct names with `#[serde(rename = "Sheet")]` on …
- **2026-11-28** (Parts) P2.3 done (`PK9`, `PD3`, `PD8`, `PD10`, `XD1`, `PQ6`, `PINV4`, `PINV9`, `PINV12`, `PTC-offline-omnia`, `PTC-def-lifecycle`, `PTC-instance-refuse`, `PTC-no-lossy-save`, `PTC-hostile-embedded`, …
- **2026-11-26** (Canvas) H4 done — Owner approved the final canvas budget and invariant report (`docs/canvas-report.md`) as-is, closing the canvas roadmap (49/49 tasks). The `W2.3` `drag-part` `B10` miss (`45` allocs/frame …
- **2026-11-26** (Canvas) T7.5 done → H4 — Measured B1–B10 on the Orion reference machine (`Q4`, `B1`–`B10`, `INV1`–`INV13`, `Q5`; Core i5-7300U, HD Graphics 620 Mesa ANV, Linux 7.2.7-arch1-1, KDE Wayland, native `eDP-1` …
- **2026-11-26** (Canvas) T7.3 done — Certified T7.3 on the Orion reference machine (`Q4`, `B4`, `B5`, `B9`, `B10`; `INV11` stub-only zero-sheet-repaint proven by PR #152 tests; Core i5-7300U, HD Graphics 620 Mesa ANV, Linux …

All entries: [Log](Log).
