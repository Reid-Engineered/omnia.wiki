# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/f5ef044d5fb32f94f3b87236765676e169288de4/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/f5ef044d5fb32f94f3b87236765676e169288de4/AGENTS.md)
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
| [Simulation](Simulation-roadmap) | 13% | 3 | 0 | 18 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 85% | 12 | 0 | 2 | 0 | 0 | Milestone P2: `omnia-doc` embedding, commands and RON v3 |
| [Circuit context](Circuit-context-roadmap) | 12% | 3 | 0 | 22 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 8% | 2 | 0 | 22 | 0 | 0 | Milestone E0: plan, decisions and spikes |
| **All** | **46%** | 107 | 0 | 117 | 0 | 6 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/f5ef044d5fb32f94f3b87236765676e169288de4/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/f5ef044d5fb32f94f3b87236765676e169288de4/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [A1.10](https://github.com/Reid-Engineered/omnia/blob/f5ef044d5fb32f94f3b87236765676e169288de4/mcp-roadmap.md#a110-gate-milestone-a1--needs-human--ha2) Gate: milestone A1 · needs-human → HA2
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/f5ef044d5fb32f94f3b87236765676e169288de4/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/f5ef044d5fb32f94f3b87236765676e169288de4/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/f5ef044d5fb32f94f3b87236765676e169288de4/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human

## In progress

None.

## Ready to start (6)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-29** (Agent control) A1.10 needs-human — executed the frozen Orion campaign (`bash docs/measurements/A1.10/run.sh --with-invariants`) on `orion-laptop` (`i5-7300U`, 2 cores / 4 threads, `HD Graphics 620` [unused, …
- **2026-11-29** (Simulation) S1.1 done (review fixes) — Addressed all three findings from independent review of `7e1caf0`: (1) P1 — replaced both NPN and PNP cards in `library/models/transistors/bjt-gp.lib` with independently …
- **2026-11-29** (Simulation) S1.1 done — Added `SymbolClass` (`Component`, `Ground`, `PowerRail`, `Instrument`, `Probe`) to `omnia-symbols` (`SD10`, `XD5`, kept separate from `PD5` per-pin roles) and updated …
- **2026-11-29** (Plugins) E0.2 review fixes — Addressed all independent review findings on `3b1fe7a`–`7db2640`: (1) tightened `ED12` in …
- **2026-11-29** (Plugins) E0.2 done (`HE0`) — Recorded owner sign-off on `HE0` (2026-11-29), flipping `EB1`–`EB5`, `EB7`–`EB9`, `EK1`–`EK12` and `ED11`–`ED13` from `PROPOSED` to `DECIDED` (`EB6` remains `HYPOTHESIS` until …
- **2026-11-28** (Wiring) W3.7 needs-human — prepared the Milestone W3 Orion reference campaign (`WB6` + `T2.7` table, canvas plan §2.1: 10 rotating interleaved repetitions at 100% and 125%, 140 invocations) in …
- **2026-11-28** (Agent control) A1.10 review fixes — addressed all 5 blocking findings and 2 non-blocking notes from PR #165 independent review: (1) split `benches/agent.rs` into an uninstrumented default latency binary (standard …
- **2026-11-28** (Agent control) A1.10 needs-human — prepared Milestone A1 gate (`AB1`, `AB2`, `AINV1`–`AINV12`, `HA2`). Added `crates/omnia-bench/benches/agent.rs` (`[[bench]]` entry and `omnia-agent` dev-dependency in …
- **2026-11-28** (Parts) P2.4 done (review of #167 addressed) — Fixed all three blocking findings and the non-blocking note from the independent review of PR #167: (1) unified `PK5` hashing in …
- **2026-11-28** (Parts) P2.4 done (`PD6`, `PD8`, `PD9`, `PD10`, `PD11`, `XD3`, `PINV2`, `PINV4`, `PINV5`, `PINV7`, `PINV12`, `PTC-library-update`, `PTC-offline-omnia`, `PTC-unknown-symbol`) — Added …

All entries: [Log](Log).
