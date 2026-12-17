# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/adbb7df7c234724165617350cb4741959271cf47/ROADMAP.md) for
product stages and the `docs/plans/*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/adbb7df7c234724165617350cb4741959271cf47/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 27 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Application UI](Application-UI-roadmap) | 98% | 49 | 0 | 0 | 0 | 1 | Milestone U5: integration and final report |
| [Simulation](Simulation-roadmap) | 96% | 24 | 0 | 0 | 0 | 1 | Milestone S5: multimeter measurement modes & instrument UX |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 76% | 19 | 0 | 5 | 0 | 1 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| [MCU support](MCU-roadmap) | 6% | 1 | 0 | 13 | 0 | 1 | Milestone MC0 — Establish feasibility |
| **All** | **85%** | 216 | 0 | 33 | 0 | 5 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U6.5](https://github.com/Reid-Engineered/omnia/blob/adbb7df7c234724165617350cb4741959271cf47/docs/plans/ui-roadmap.md#u65-gpui-input-modality-invalidation--needs-human-canvas-10-oriongolden-upgrade-gate) GPUI input-modality invalidation · needs-human (canvas §10 Orion/golden upgrade gate)
- [S5.3](https://github.com/Reid-Engineered/omnia/blob/adbb7df7c234724165617350cb4741959271cf47/docs/plans/sim-roadmap.md#s53-figcraft-field-meter-controls--needs-human-windows-visual-review-pending) FigCraft field meter controls · needs-human (Windows visual review pending)
- [C3.3](https://github.com/Reid-Engineered/omnia/blob/adbb7df7c234724165617350cb4741959271cf47/docs/plans/context-roadmap.md#c33-gate-milestone-c3--needs-human--hc4) Gate: milestone C3 · needs-human → HC4
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/adbb7df7c234724165617350cb4741959271cf47/docs/plans/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human
- [MC0.2](https://github.com/Reid-Engineered/omnia/blob/adbb7df7c234724165617350cb4741959271cf47/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--needs-human--hf1) Compare AVR implementations and review the scope · needs-human → HF1

## In progress

None.

## Ready to start (2)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-17** (Canvas) U6.5 needs-human (cross-roadmap GPUI upgrade; INV13, G6, G17, UQ15) — Candidate GPUI pin is the minimal `window.rs` input-modality dependency patch `fcaf4f84a343c94057ec5d2322904f95cd96c39e` on the …
- **2026-12-17** (Application UI) U6.5 needs-human (canvas §10) — The owner approved merging PR #368 with the Orion performance comparison and the Windows visual validation deferred, conditional on green CI and an independent review. …
- **2026-12-17** (Application UI) U6.5 needs-human (UG17, UQ15, UB3, UINV2, G6, G17, INV13) — Implemented a minimal GPUI `window.rs` patch at `fcaf4f84a343c94057ec5d2322904f95cd96c39e` (dependency PR `Reid-Engineered/zed#1`), based …
- **2026-12-17** (Simulation) S5.3 review fix (SD4, UQ14, UINV12) — Independent review of PR #367 (Claude Sonnet 5.5, a different model from the author) found that the XMM1 arrow handler ran in the router's capture phase, so …
- **2026-12-17** (Simulation) S5.3 correction (UQ15, UG17, UB3, UINV2) — Corrected the prior keyboard-modality blocker: the owner's 2026-11-23 UQ15 answer already permits at most one GPUI modality paint per mouse/keyboard switch, …
- **2026-12-16** (Simulation) S5.3 blocked (SD4, SD10, UK10, UQ14, UG16, UINV1, UINV11, UB3; GPUI keyboard-modality refresh, Windows visual review pending) — Implemented PR #322's floating XMM1 field meter in `multimeter.rs`: 160 …
- **2026-12-16** (Circuit context) C4.2 done — Review follow-up to #366 (`CD12`, `CTC-rec-02`, `CINV3`; independent review by Claude Opus 5.5, four important findings and three nits, all addressed). The versioned channel hash now uses …
- **2026-12-16** (Circuit context) C4.2 done — Repeated channels (`CD12`, `CTC-rec-02`, `CINV3`). Added *Superseded in part (annotated 2026-12-16): the hash mixing, net labels, value comparison and `Channels::build` signature below …
- **2026-12-16** (Circuit context) C2.4 done — Implemented the deterministic circuit question set and CI proxy in `crates/omnia-circuit/tests/questions/` (`main.rs`, `sheets.rs`, `oracle.rs`, `proxy.rs`, `questions.rs`) and recorded …
- **2026-12-16** (Circuit context) C3.3 needs-human — Prepared the one-command Orion reference campaign for `HC4` (`bash docs/measurements/C3.3/run.sh`), archive validator/summarizer (`docs/measurements/C3.3/summarize.py`), and …

All entries: [Log](Log).
