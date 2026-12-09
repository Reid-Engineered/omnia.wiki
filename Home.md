# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/ec18530dde674425c04d22cab8decbcc0f03dad0/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/ec18530dde674425c04d22cab8decbcc0f03dad0/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 24 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Application UI](Application-UI-roadmap) | 88% | 40 | 0 | 1 | 0 | 4 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 91% | 21 | 0 | 1 | 0 | 1 | Milestone S3: live ERC, Run controls, and virtual instruments in `omnia-app` |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 44% | 11 | 0 | 14 | 0 | 0 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **83%** | 192 | 0 | 31 | 0 | 6 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U1.10](https://github.com/Reid-Engineered/omnia/blob/ec18530dde674425c04d22cab8decbcc0f03dad0/ui-roadmap.md#u110-gate-milestone-u1--needs-human) Gate: milestone U1 · needs-human
- [U3.8](https://github.com/Reid-Engineered/omnia/blob/ec18530dde674425c04d22cab8decbcc0f03dad0/ui-roadmap.md#u38-gate-milestone-u3--needs-human-orion-2026-12-08-fail-ub1-at-125-and-utc-theme-at-10k) Gate: milestone U3 · needs-human (Orion 2026-12-08: FAIL, UB1 at 125% and UTC-theme at 10k)
- [U4.7](https://github.com/Reid-Engineered/omnia/blob/ec18530dde674425c04d22cab8decbcc0f03dad0/ui-roadmap.md#u47-gate-milestone-u4--needs-human-orion-2026-12-08-fail-ub2-dialogs-at-100) Gate: milestone U4 · needs-human (Orion 2026-12-08: FAIL, UB2 dialogs at 100%)
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/ec18530dde674425c04d22cab8decbcc0f03dad0/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [S3.6](https://github.com/Reid-Engineered/omnia/blob/ec18530dde674425c04d22cab8decbcc0f03dad0/sim-roadmap.md#s36-gate-milestone-s3-live-wien-oscillator--instruments-check--needs-human--hs3) Gate: Milestone S3 (live Wien oscillator & instruments check) · needs-human → HS3
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/ec18530dde674425c04d22cab8decbcc0f03dad0/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (1)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-08** (Agent control) A4.5 done — Certified `AB3` (`HA5`) on the Orion reference machine (`orion-laptop`, Intel Core i5-7300U CPU @ 2.60 GHz, Intel HD Graphics 620 KBL GT2 hardware Vulkan / `Mesa 26.2.3-arch1.1`, Linux …
- **2026-12-08** (Agent control) A4.5 needs-human — Implemented the `--agent-load` option of `bench run` (`crates/omnia-bench/src/agent_load.rs`, wired in `lib.rs`, `harness.rs`, `main.rs`; moved in-workspace `omnia-agent` from …
- **2026-12-08** (Agent control) A4.3 done — Captured and committed the 12 Windows golden baseline PNGs under `tests/golden/shell/agent-approval-{,tier3-}{graphite,gray}-{100,125,150}.png` (`1440×900`, `1800×1125`, `2160×1350`) on a …
- **2026-12-08** (Agent control) A4.4 done — Merged `origin/main` (PR #282 `A4.3`) and wired `A4.3` app-mode approval and preview ghosts with the `A4.4` local channel bridge ( …
- **2026-12-08** (Agent control) A4.3 needs-human — Addressed all 6 Major and 5 Minor findings from PR #282 independent review (`approval.rs`, `agent_host.rs`, `agent_approval_golden.rs`). (1) Major 1 (`AINV13`): Phase-1 entrypoints …
- **2026-12-08** (Agent control) A4.3 needs-human — Implemented agent preview ghosts (`crates/omnia-canvas/src/overlay/agent.rs`) and interactive in-app approval dialog and tier coordinator (`crates/omnia-app/src/approval.rs`) per …
- **2026-12-08** (Application UI) U4.7 needs-human — Orion reference runs of `docs/measurements/U4.7/run.sh` (KDE indexer suspended for each; evidence in `docs/measurements/U4.7/orion-2026-12-08/`). Attempt 1 (`main` at `19eca39`) …
- **2026-12-08** (Application UI) U3.8 needs-human — Orion reference run of `docs/measurements/U3.8/run.sh` (one attempt, `main` at `40b9c20`, binary hash unchanged; evidence in `docs/measurements/U3.8/orion-2026-12-08/`): gate FAIL. …
- **2026-12-08** (Application UI) U4.7 needs-human — Milestone U4 gate harness (`UB2`, `UB3`, `UB8`, `UINV12`, `UQ14`, `UQ15`, `UTC-instrument`, `UTC-small`, `UTC-scale`, `U4.1` to `U4.6`). `crates/omnia-bench/src/ui.rs` adds three …
- **2026-12-08** (Application UI) U3.8 needs-human — Milestone U3 gate harness (`UB1`, `UB7`, `UINV11`, `UINV1`, `UTC-theme`, `UD13`, `UD15`, `U3.2`, `U4.6`). `crates/omnia-bench/src/ui.rs` adds `bench start --home --recent N` …

All entries: [Log](Log).
