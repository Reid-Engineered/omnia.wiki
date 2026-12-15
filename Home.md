# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/9ef461fb83e90e3db5fd9c7a06f708ef8ea5ba2d/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/9ef461fb83e90e3db5fd9c7a06f708ef8ea5ba2d/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Application UI](Application-UI-roadmap) | 97% | 44 | 0 | 0 | 0 | 1 | Milestone U5: integration and final report |
| [Simulation](Simulation-roadmap) | 100% | 23 | 0 | 0 | 0 | 0 | all done |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 52% | 13 | 0 | 12 | 0 | 0 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **87%** | 202 | 0 | 27 | 0 | 2 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U5.6](https://github.com/Reid-Engineered/omnia/blob/9ef461fb83e90e3db5fd9c7a06f708ef8ea5ba2d/ui-roadmap.md#u56-gate-final-ui-report--needs-human--uh4) Gate: final UI report · needs-human → UH4
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/9ef461fb83e90e3db5fd9c7a06f708ef8ea5ba2d/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (3)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-14** (Application UI) U5.6 needs-human — Prepared the final UI gate harness and one-command campaigns for `UB1`–`UB10`, `UINV1`–`UINV14`, `UTC-*` and `UB8`/`RC3` goldens (`task/U5.6-ui-report`, branched from `origin/main` …
- **2026-12-13** (Wiring) W5.2 done — #331 item 2. WD6 (amended), WD4, WINV4, WINV7, INV5, B10, INV11. The WD6 first leg is now a preference: preview and click share the `DrawWires` check, try the other L only when the …
- **2026-12-13** (Wiring) W5.1 done — #331 item 1. WD4, D2, T6.1, INV2 and WINV3. Checked canvas drawing rejects retraces and body penetration before union. Follow, segment drag, interactive placement and paste check …
- **2026-12-13** (Circuit context) C3.1 done — Implemented authoritative embedded pin roles and pin names (`CK3`, `PD5`, `XD5`), declared/heuristic net kinds preserving `C1.9` declared ground evidence (`CK4`, `CD13`), `PD6` effective …
- **2026-12-13** (Circuit context) C2.1 done — implemented the composite `context` operation (`CD9`, `CK10`–`CK15`, `mcp-plan.md` §9) in `crates/omnia-agent`: added `src/schema/context.rs` (`ContextArgs`, `ContextViewSpec`, …
- **2026-12-12** (Application UI) U1.10 done (`UB1`–`UB5`, `UD1`, `UD17`, `UQ15`, `UQ16`) — Fixed UB1 startup on `fix/u1-10-ub1-shell-share`: background prewarm of four chrome font faces and fullscreen bench decoration parity with …
- **2026-12-12** (Application UI) UQ17 amended (owner decision, no roadmap task; `UQ17`, `UD12`, `UK3`, `UK4`, `UB8`) — Owner reopened the 2026-12-11 visual freeze for the Test Run 1 fixes: PRs #325 (source inspector grouping), #326 …
- **2026-12-12** (Application UI) U1.10 needs-human — Orion §2.1 reference run (`main` at `b6ec171b`; same Orion hardware/session/binary `3db04982…786032d`; `docs/measurements/U1.10/orion-2026-12-12/`): **FAIL** solely on …
- **2026-12-12** (Application UI) U4.7 done — Orion §2.1 reference run (`main` at `b6ec171b`, including PR #321; same Orion hardware/session/binary `3db04982…786032d`; `docs/measurements/U4.7/orion-2026-12-12/`): **PASS** at both …
- **2026-12-12** (Application UI) U3.8 done — Orion §2.1 reference run (`main` at `b6ec171b`, including PR #320; same Orion hardware/session/binary `3db04982…786032d`; `docs/measurements/U3.8/orion-2026-12-12/`): **PASS** at both …

All entries: [Log](Log).
