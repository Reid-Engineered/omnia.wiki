# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/2af6ed6a7c71c0f322b0d38b0d0de89d8ab8017b/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/2af6ed6a7c71c0f322b0d38b0d0de89d8ab8017b/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 25 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Application UI](Application-UI-roadmap) | 97% | 44 | 0 | 1 | 0 | 0 | Milestone U5: integration and final report |
| [Simulation](Simulation-roadmap) | 100% | 23 | 0 | 0 | 0 | 0 | all done |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 48% | 12 | 0 | 13 | 0 | 0 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **86%** | 200 | 0 | 29 | 0 | 1 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [E0.4](https://github.com/Reid-Engineered/omnia/blob/2af6ed6a7c71c0f322b0d38b0d0de89d8ab8017b/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (2)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-13** (Wiring) W5.1 done — #331 item 1. WD4, D2, T6.1, INV2 and WINV3. Checked canvas drawing rejects retraces and body penetration before union. Follow, segment drag, interactive placement and paste check …
- **2026-12-13** (Circuit context) C2.1 done — implemented the composite `context` operation (`CD9`, `CK10`–`CK15`, `mcp-plan.md` §9) in `crates/omnia-agent`: added `src/schema/context.rs` (`ContextArgs`, `ContextViewSpec`, …
- **2026-12-12** (Application UI) U1.10 done (`UB1`–`UB5`, `UD1`, `UD17`, `UQ15`, `UQ16`) — Fixed UB1 startup on `fix/u1-10-ub1-shell-share`: background prewarm of four chrome font faces and fullscreen bench decoration parity with …
- **2026-12-12** (Application UI) UQ17 amended (owner decision, no roadmap task; `UQ17`, `UD12`, `UK3`, `UK4`, `UB8`) — Owner reopened the 2026-12-11 visual freeze for the Test Run 1 fixes: PRs #325 (source inspector grouping), #326 …
- **2026-12-12** (Application UI) U1.10 needs-human — Orion §2.1 reference run (`main` at `b6ec171b`; same Orion hardware/session/binary `3db04982…786032d`; `docs/measurements/U1.10/orion-2026-12-12/`): **FAIL** solely on …
- **2026-12-12** (Application UI) U4.7 done — Orion §2.1 reference run (`main` at `b6ec171b`, including PR #321; same Orion hardware/session/binary `3db04982…786032d`; `docs/measurements/U4.7/orion-2026-12-12/`): **PASS** at both …
- **2026-12-12** (Application UI) U3.8 done — Orion §2.1 reference run (`main` at `b6ec171b`, including PR #320; same Orion hardware/session/binary `3db04982…786032d`; `docs/measurements/U3.8/orion-2026-12-12/`): **PASS** at both …
- **2026-12-12** (Application UI) U5.5 done — Orion §2.1 reference run (`main` at `b6ec171b`, Intel Core i5-7300U, Intel HD 620 / Mesa ANV Vulkan, Linux 7.2.7-arch1-1, KDE Plasma Wayland, eDP-1 1920x1080 @ 60 Hz, AC power, …
- **2026-12-12** (Application UI) U4.7 needs-human — Follow-up fix for Orion 2026-12-08 `UB2` `dialogs` gate failure, `popovers` investigation, and `docs/measurements/U4.7/run.sh` preflight parity on `fix/u4-7-dialogs-and-popovers` …
- **2026-12-12** (Application UI) U3.8 needs-human (`UB1`, `UB7`, `UTC-theme`, `UD13`, `UD15`, `UQ17`, `U4.6`, `UINV1`, `UINV11`) — Investigated and fixed the 2026-12-08 Orion gate failures on branch `fix/u3-8-home-startup-and-theme` …

All entries: [Log](Log).
