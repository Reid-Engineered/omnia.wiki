# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/4174c36ccf39ae675e312c1db3382b721b9f788d/ROADMAP.md) for
product stages and the `docs/plans/*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/4174c36ccf39ae675e312c1db3382b721b9f788d/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 98% | 49 | 0 | 1 | 0 | 0 | Milestone 8: post-review canvas polish |
| [Wiring](Wiring-roadmap) | 100% | 27 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Application UI](Application-UI-roadmap) | 90% | 49 | 0 | 4 | 0 | 1 | Milestone U5: integration and final report |
| [Simulation](Simulation-roadmap) | 96% | 25 | 0 | 0 | 0 | 1 | Milestone S5: multimeter measurement modes & instrument UX |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 80% | 20 | 0 | 3 | 0 | 2 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| [MCU support](MCU-roadmap) | 6% | 1 | 0 | 13 | 0 | 1 | Milestone MC0 — Establish feasibility |
| **All** | **83%** | 219 | 0 | 36 | 0 | 6 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U6.5](https://github.com/Reid-Engineered/omnia/blob/4174c36ccf39ae675e312c1db3382b721b9f788d/docs/plans/ui-roadmap.md#u65-gpui-input-modality-invalidation--needs-human-canvas-10-oriongolden-upgrade-gate) GPUI input-modality invalidation · needs-human (canvas §10 Orion/golden upgrade gate)
- [S5.3](https://github.com/Reid-Engineered/omnia/blob/4174c36ccf39ae675e312c1db3382b721b9f788d/docs/plans/sim-roadmap.md#s53-figcraft-field-meter-controls--needs-human-windows-visual-review-pending) FigCraft field meter controls · needs-human (Windows visual review pending)
- [C3.3](https://github.com/Reid-Engineered/omnia/blob/4174c36ccf39ae675e312c1db3382b721b9f788d/docs/plans/context-roadmap.md#c33-gate-milestone-c3--needs-human--hc4) Gate: milestone C3 · needs-human → HC4
- [C5.2](https://github.com/Reid-Engineered/omnia/blob/4174c36ccf39ae675e312c1db3382b721b9f788d/docs/plans/context-roadmap.md#c52-connectivity-refinements--needs-human-optional) Connectivity refinements · needs-human (optional)
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/4174c36ccf39ae675e312c1db3382b721b9f788d/docs/plans/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human
- [MC0.2](https://github.com/Reid-Engineered/omnia/blob/4174c36ccf39ae675e312c1db3382b721b9f788d/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--needs-human--hf1) Compare AVR implementations and review the scope · needs-human → HF1

## In progress

None.

## Ready to start (4)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-17** (Canvas) T8.2 plan — Added T8.2 (layer visibility) for the Design Toolbox (`docs/design-toolbox-plan.md`, owner's direction A, 2026-12-17). canvas-plan.md D5 gains the layer-visibility rules, K9 and K14 say …
- **2026-12-17** (Canvas) U6.5 needs-human (cross-roadmap GPUI upgrade; INV13, G6, G17, UQ15) — Candidate GPUI pin is the minimal `window.rs` input-modality dependency patch `fcaf4f84a343c94057ec5d2322904f95cd96c39e` on the …
- **2026-12-17** (Application UI) plan (UD22, UK15, UINV15, UINV16, UQ22–UQ28, UH5) — Roadmap entries for the Design Toolbox, direction A · Three tabs (owner, 2026-12-17; `docs/design-toolbox-plan.md`, PR #373). ui-plan.md gains UD22 …
- **2026-12-17** (Application UI) U6.5 needs-human (canvas §10) — The owner approved merging PR #368 with the Orion performance comparison and the Windows visual validation deferred, conditional on green CI and an independent review. …
- **2026-12-17** (Application UI) U6.5 needs-human (UG17, UQ15, UB3, UINV2, G6, G17, INV13) — Implemented a minimal GPUI `window.rs` patch at `fcaf4f84a343c94057ec5d2322904f95cd96c39e` (dependency PR `Reid-Engineered/zed#1`), based …
- **2026-12-17** (Simulation) S5.3 review fix (SD4, UQ14, UINV12) — Independent review of PR #367 (Claude Sonnet 5.5, a different model from the author) found that the XMM1 arrow handler ran in the router's capture phase, so …
- **2026-12-17** (Simulation) S5.3 correction (UQ15, UG17, UB3, UINV2) — Corrected the prior keyboard-modality blocker: the owner's 2026-11-23 UQ15 answer already permits at most one GPUI modality paint per mouse/keyboard switch, …
- **2026-12-17** (Circuit context) C4.3 review follow-up — Addressed the independent review of #376 (`CD13`, `CINV3`, `CQ12`). Rail scratch arrays now cover the highest live row rather than live net count, which can be smaller after …
- **2026-12-17** (Circuit context) C4.3 done — Added `rails::PowerGraph` (`CD13`, `CD1`, `CINV3`, `CINV10`): declared/name/structure evidence precedence with a retained witness, regulator input/output edges, and all source parts per …
- **2026-12-17** (Circuit context) C5.2 needs-human — Implemented both `context-plan.md` §11.1 connectivity refinements (`CQ7`, `CB1`, `CB9`, `CD2`, `D2`, `INV10`, `CINV6`, `CINV12`, `HC2`) in `crates/omnia-doc/src/connectivity.rs`: …

All entries: [Log](Log).
