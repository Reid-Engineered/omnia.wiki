# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/a4f130b5bc606f51ae57c5d9e521feec40e85f9b/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/a4f130b5bc606f51ae57c5d9e521feec40e85f9b/AGENTS.md)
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
| [Parts](Parts-roadmap) | 92% | 13 | 0 | 1 | 0 | 0 | Milestone P3: verification and Orion gate |
| [Circuit context](Circuit-context-roadmap) | 16% | 4 | 0 | 21 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 16% | 4 | 0 | 20 | 0 | 0 | Milestone E0: plan, decisions and spikes |
| **All** | **48%** | 111 | 0 | 113 | 0 | 6 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/a4f130b5bc606f51ae57c5d9e521feec40e85f9b/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/a4f130b5bc606f51ae57c5d9e521feec40e85f9b/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [A1.10](https://github.com/Reid-Engineered/omnia/blob/a4f130b5bc606f51ae57c5d9e521feec40e85f9b/mcp-roadmap.md#a110-gate-milestone-a1--needs-human--ha2) Gate: milestone A1 · needs-human → HA2
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/a4f130b5bc606f51ae57c5d9e521feec40e85f9b/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/a4f130b5bc606f51ae57c5d9e521feec40e85f9b/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/a4f130b5bc606f51ae57c5d9e521feec40e85f9b/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human

## In progress

None.

## Ready to start (4)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-29** (Agent control) A1.10 needs-human — executed the frozen Orion campaign (`bash docs/measurements/A1.10/run.sh --with-invariants`) on `orion-laptop` (`i5-7300U`, 2 cores / 4 threads, `HD Graphics 620` [unused, …
- **2026-11-29** (Simulation) S1.1 done (review fixes) — Addressed all three findings from independent review of `7e1caf0`: (1) P1 — replaced both NPN and PNP cards in `library/models/transistors/bjt-gp.lib` with independently …
- **2026-11-29** (Simulation) S1.1 done — Added `SymbolClass` (`Component`, `Ground`, `PowerRail`, `Instrument`, `Probe`) to `omnia-symbols` (`SD10`, `XD5`, kept separate from `PD5` per-pin roles) and updated …
- **2026-11-29** (Parts) P2.5 done (review fixes) — Addressed all findings from independent review of `643be5f`–`7f6bb02`: (1) hardened `docs/measurements/P2.5/run.ps1` `INV7` JSON validation (`Assert-NumericField`) so …
- **2026-11-29** (Parts) P2.5 done (`PB4`, `PB5`, `PD3`, `PD6`, `PD8`, `PD11`, `PINV4`, `UB10`, `B9`, `INV7`) — Added `StressSheet::Embedded10k` (`EMBEDDED_10K_DEF_COUNT = 50`, `Embedded10kPair`, …
- **2026-11-29** (Circuit context) C1.9 review fixes — addressed pass-1 (`f3de32c7`) and pass-2 (`383d078f`) independent review findings: extended CD18 (`context-plan.md`) and `PinSortKey::cmp_cd18` …
- **2026-11-29** (Circuit context) C1.9 done — added `DocLineage` (`u64` from process-wide atomic counter) and `Doc::lineage()` in `crates/omnia-doc/src/doc.rs` (re-exported in `lib.rs`, hand-written `Default`, fresh per …
- **2026-11-29** (Plugins) E0.3 review fixes (pass 3) — Gated `VerifiedEntry.path` with `#[cfg(windows)]` in `docs/measurements/E0.3/spike/src/lib.rs` (clearing the sole blocking Linux `dead_code` clippy warning from pass-3 …
- **2026-11-29** (Plugins) E0.3 review fixes (pass 2) — Addressed all 6 findings from pass-2 independent review of `e4eab00`: (1) upgraded cache authentication to RFC 2104 HMAC-SHA-256 keyed by the campaign CSPRNG …
- **2026-11-29** (Plugins) E0.3 review fixes — Addressed all 6 findings from independent review of `d64dc8d`: (1) `run.ps1` and `run.sh` now strictly refuse any existing output directory (even with `-OutDir` / explicit path …

All entries: [Log](Log).
