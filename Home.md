# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/ab925c33b6614b68ab1df5462d1f829d381c31d5/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/ab925c33b6614b68ab1df5462d1f829d381c31d5/AGENTS.md)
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
| [Simulation](Simulation-roadmap) | 100% | 23 | 0 | 0 | 0 | 0 | all done |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 44% | 11 | 0 | 14 | 0 | 0 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **84%** | 194 | 0 | 30 | 0 | 5 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U1.10](https://github.com/Reid-Engineered/omnia/blob/ab925c33b6614b68ab1df5462d1f829d381c31d5/ui-roadmap.md#u110-gate-milestone-u1--needs-human) Gate: milestone U1 · needs-human
- [U3.8](https://github.com/Reid-Engineered/omnia/blob/ab925c33b6614b68ab1df5462d1f829d381c31d5/ui-roadmap.md#u38-gate-milestone-u3--needs-human-orion-2026-12-08-fail-ub1-at-125-and-utc-theme-at-10k) Gate: milestone U3 · needs-human (Orion 2026-12-08: FAIL, UB1 at 125% and UTC-theme at 10k)
- [U4.7](https://github.com/Reid-Engineered/omnia/blob/ab925c33b6614b68ab1df5462d1f829d381c31d5/ui-roadmap.md#u47-gate-milestone-u4--needs-human-orion-2026-12-08-fail-ub2-dialogs-at-100) Gate: milestone U4 · needs-human (Orion 2026-12-08: FAIL, UB2 dialogs at 100%)
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/ab925c33b6614b68ab1df5462d1f829d381c31d5/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/ab925c33b6614b68ab1df5462d1f829d381c31d5/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (1)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-12** (Application UI) U4.7 needs-human — Follow-up fix for Orion 2026-12-08 `UB2` `dialogs` gate failure, `popovers` investigation, and `docs/measurements/U4.7/run.sh` preflight parity on `fix/u4-7-dialogs-and-popovers` …
- **2026-12-12** (Application UI) U3.8 needs-human (`UB1`, `UB7`, `UTC-theme`, `UD13`, `UD15`, `UQ17`, `U4.6`, `UINV1`, `UINV11`) — Investigated and fixed the 2026-12-08 Orion gate failures on branch `fix/u3-8-home-startup-and-theme` …
- **2026-12-11** (Application UI) UQ17 answered (owner decision, no roadmap task; `UQ17`, `UD12`, `UK2`, `UK4`, `UK7`, `UK8`, `UK9`, `UD15`, `UB8`) — Owner froze `origin/main` (`38464ef7`, including `PartInspector` PR #314, the `0.1` …
- **2026-12-11** (Application UI) UK4 done (no roadmap task; `UK4`, `UD17`, `SD4`, `UINV1`) — Right strip limited to the three sheet instruments with dedicated SVGs (PR #318). Follow-up needed, not done here (macOS cannot render …
- **2026-12-09** (Application UI) U5.5 needs-human — Full-shell animated-instrument Orion gate harness (`T7.3` + `U4.1`, `UB3`, `UB4`, `B4`, `B5`, `B8`, `B9`, `B10`, `INV11`, `UINV2`, `UG19`, `UK10`, `Q5`). Added …
- **2026-12-09** (Application UI) U1.10 needs-human — Readiness audit and campaign preflight fixes on `main` (`UB2` menus/panels, `UB3` chrome-hover/resize, `UB4` idle `--shell`, `UB5` `run --shell pan|zoom`, `B10`, `Q5`, `U1.10.md` …
- **2026-12-09** (Simulation) S4.4 done — Owner signed off `HS4` (`S4.4`) on 2026-12-09, accepting the archived `0dd4970` Orion certification results (`docs/measurements/S4.4/orion-2026-12-08/`, `200/200` Phase A, `120/120` Phase …
- **2026-12-08** (Agent control) A4.5 done — Certified `AB3` (`HA5`) on the Orion reference machine (`orion-laptop`, Intel Core i5-7300U CPU @ 2.60 GHz, Intel HD Graphics 620 KBL GT2 hardware Vulkan / `Mesa 26.2.3-arch1.1`, Linux …
- **2026-12-08** (Agent control) A4.5 needs-human — Implemented the `--agent-load` option of `bench run` (`crates/omnia-bench/src/agent_load.rs`, wired in `lib.rs`, `harness.rs`, `main.rs`; moved in-workspace `omnia-agent` from …
- **2026-12-08** (Agent control) A4.3 done — Captured and committed the 12 Windows golden baseline PNGs under `tests/golden/shell/agent-approval-{,tier3-}{graphite,gray}-{100,125,150}.png` (`1440×900`, `1800×1125`, `2160×1350`) on a …

All entries: [Log](Log).
