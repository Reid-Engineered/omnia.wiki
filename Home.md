# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/AGENTS.md)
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
| [Simulation](Simulation-roadmap) | 21% | 5 | 0 | 16 | 0 | 2 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 92% | 13 | 0 | 1 | 0 | 0 | Milestone P3: verification and Orion gate |
| [Circuit context](Circuit-context-roadmap) | 20% | 5 | 0 | 20 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **50%** | 115 | 0 | 108 | 0 | 7 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [A1.10](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/mcp-roadmap.md#a110-gate-milestone-a1--needs-human--ha2) Gate: milestone A1 · needs-human → HA2
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/sim-roadmap.md#s03-spike-ss1-ngspice-worker-isolation--bsd-3-clause-build--needs-human) Spike SS1: `ngspice` worker isolation & BSD-3-Clause build · needs-human
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (5)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-30** (Simulation) S1.3 done — Self-check fixes (PR #180): the owner signed off on the widened `ERC009` predicate (recorded in the `SD8` heading); the `SD3` unmodelled-parts bullet and the context plan section 9.4 …
- **2026-11-30** (Simulation) S1.3 done — Review fixes (PR #180): `run_erc` now raises an Error wherever `CircuitIr::lower` would refuse the part: `ERC009` for a `PowerRail`-class part with binding `None` (connected or not), a …
- **2026-11-29** (Agent control) A1.10 needs-human — executed the frozen Orion campaign (`bash docs/measurements/A1.10/run.sh --with-invariants`) on `orion-laptop` (`i5-7300U`, 2 cores / 4 threads, `HD Graphics 620` [unused, …
- **2026-11-29** (Simulation) S1.3 done — Implemented deterministic ERC engine in `crates/omnia-sim/src/erc.rs` (re-exported from `crates/omnia-sim/src/lib.rs`): `run_erc(doc, bindings)` and …
- **2026-11-29** (Simulation) S1.2 done (pass-4 review fixes) — Addressed pass-4 independent review finding `B1-b` and nit `N1` on `5ca4ebb`: trimmed and split `.model`/`.subckt` names with `is_spice_head_delim`, refused empty …
- **2026-11-29** (Simulation) S1.2 done (pass-3 review fixes) — Addressed pass-3 independent review finding `B1-a` on `9442c13`: replaced the exact-word directive deny-list in `crates/omnia-sim/src/ir.rs` with an explicit …
- **2026-11-29** (Simulation) S1.2 done (pass-2 review fixes) — Addressed pass-2 independent review finding `B1` and nit `N1` on `dc668db`, and merged `origin/main` (`a82bdce`, preserving both `omnia-plugin` and `omnia-sim` in …
- **2026-11-29** (Simulation) S1.2 done (review fixes) — Addressed all pass-1 independent review findings on `acbd4e4`: (1) refused supply rails shorted to reference ground (`LowerError::RailShortedToGround`) and distinct rail …
- **2026-11-29** (Simulation) S1.2 done — Created GPUI-free crate `omnia-sim` (`crates/omnia-sim/Cargo.toml`, `crates/omnia-sim/src/{lib.rs,binding.rs,ir.rs,netlist.rs}`, `crates/omnia-sim/tests/{lowering.rs,properties.rs}`) with …
- **2026-11-29** (Simulation) S1.1 done (review fixes) — Addressed all three findings from independent review of `7e1caf0`: (1) P1 — replaced both NPN and PNP cards in `library/models/transistors/bjt-gp.lib` with independently …

All entries: [Log](Log).
