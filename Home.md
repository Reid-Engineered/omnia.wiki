# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/c2c27f165d0c028abd415498d5882ae2513f1b30/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/c2c27f165d0c028abd415498d5882ae2513f1b30/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 64% | 16 | 0 | 7 | 0 | 2 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 76% | 20 | 0 | 6 | 0 | 0 | Milestone A3: jobs |
| [Application UI](Application-UI-roadmap) | 66% | 30 | 0 | 14 | 0 | 1 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 47% | 11 | 0 | 11 | 1 | 0 | Milestone S2: dual-engine differential parity, Wien oscillator, and solver gate |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 15 | 0 | 0 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 20% | 5 | 0 | 18 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **66%** | 154 | 0 | 71 | 1 | 4 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

- [S2.1](https://github.com/Reid-Engineered/omnia/blob/c2c27f165d0c028abd415498d5882ae2513f1b30/sim-roadmap.md#s21-full-dual-engine-differential-parity-suite-omnia-sim-tests--blocked-ris-c-noconvergence-names-no-net-or-part-on-the-non-convergent-stc-err-01-circuit-sd13-owner-kept-the-naming-requirement-on-2026-12-03) Full dual-engine differential parity suite (`omnia-sim-tests`) · blocked (`RIS-C` `NoConvergence` names no net or part on the non-convergent `STC-err-01` circuit (`SD13`); owner kept the naming requirement on 2026-12-03)

## Needs human

- [W2.3](https://github.com/Reid-Engineered/omnia/blob/c2c27f165d0c028abd415498d5882ae2513f1b30/wiring-roadmap.md#w23-move-tool-preview-modifier-refusal--needs-human) Move tool: preview, modifier, refusal · needs-human
- [W3.7](https://github.com/Reid-Engineered/omnia/blob/c2c27f165d0c028abd415498d5882ae2513f1b30/wiring-roadmap.md#w37-gate-milestone-w3--needs-human) Gate: milestone W3 · needs-human
- [U1.9](https://github.com/Reid-Engineered/omnia/blob/c2c27f165d0c028abd415498d5882ae2513f1b30/ui-roadmap.md#u19-golden-harness-and-workspace-goldens--needs-human--uh2) Golden harness and workspace goldens · needs-human → UH2
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/c2c27f165d0c028abd415498d5882ae2513f1b30/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (10)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-03** (Agent control) A3.3 final recheck follow-up — retained the reviewer attribution per the owner's 2026-12-03 rule-1 update (#232). Fixed the remaining cancellation-isolation finding: registry enqueues now create …
- **2026-12-03** (Agent control) A3.3 independent review follow-up — addressed Sonnet review of 9be59c7. Job starts now have a distinct document-scoped Output::JobStarted and JobStart schema definition, restoring mandatory …
- **2026-12-03** (Agent control) A3.3 done — added explicit `apply_job` / `omnia_apply_job` using unchanged AK2/AK3 limits and tier-1 policy (AD2, AD4, AD5, AD8, D8, AQ15). The job captures a fork and wiring preferences, prepares …
- **2026-12-03** (Application UI) U1.9 needs-human — Golden harness and workspace goldens (`UD21`, `T3.2`, `G12`, `UQ1`, `UH2`). New `crates/omnia-app/tests/golden_shell.rs` (`harness = false`, dev-dependency `omnia-golden` in …
- **2026-12-03** (Simulation) S2.1 follow-up blocked (STC-err-01, STC-nl-04, SD13) — Owner decision: keep STC-err-01 as written, including a typed SimError naming the offending net/part for non-convergence. RIS-C cannot yet …
- **2026-12-03** (Simulation) S2.1 blocker-fix review follow-up (SD3, SD13, PD9) — Added `Rq vcc vee 200k` to all three authored op-amp models, restoring their DC supply path and 120 µA idle current at a 24 V span. Documented …
- **2026-12-03** (Simulation) S2.1 blocker fixes (S1.1 model and S1.5 adapter lanes) — Reproduced PR #230's 10/13 parity result from `d2f3edd` with pinned Rust 1.98.1 and the local audited `libngspice.dylib`. Replaced the …
- **2026-12-03** (Simulation) S2.1 blocked — Added the `tests/sim` workspace member `omnia-sim-tests`: a GPUI-free harness (`src/lib.rs`: label-wired fixtures built through public commands and `Catalog`, ERC + probe validation …
- **2026-12-02** (Agent control) A3.2 review follow-up — corrected request cancellation, progress and idle job scheduling (sections 10.4 and 11.5, D8). The stdio reader routes cancellation to the in-flight tool call's token while …
- **2026-12-02** (Agent control) A3.2 done — wired the A3.1 job model over MCP (`mcp-plan.md` §10.4, §10.5, §11.5, §14, `AQ15`). In `crates/omnia-agent`: `catalog.rs` makes `job_status`/`job_cancel` available (all 20 operations now …

All entries: [Log](Log).
