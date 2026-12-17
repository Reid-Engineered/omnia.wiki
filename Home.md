# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/a3676c09c5582e1528a59778b0f55de1972c958f/ROADMAP.md) for
product stages and the `docs/plans/*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/a3676c09c5582e1528a59778b0f55de1972c958f/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 27 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Application UI](Application-UI-roadmap) | 100% | 49 | 0 | 0 | 0 | 0 | all done |
| [Simulation](Simulation-roadmap) | 100% | 24 | 0 | 0 | 0 | 0 | all done |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 72% | 18 | 0 | 6 | 0 | 1 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| [MCU support](MCU-roadmap) | 6% | 1 | 0 | 13 | 0 | 1 | Milestone MC0 — Establish feasibility |
| **All** | **85%** | 215 | 0 | 34 | 0 | 3 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [C3.3](https://github.com/Reid-Engineered/omnia/blob/a3676c09c5582e1528a59778b0f55de1972c958f/docs/plans/context-roadmap.md#c33-gate-milestone-c3--needs-human--hc4) Gate: milestone C3 · needs-human → HC4
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/a3676c09c5582e1528a59778b0f55de1972c958f/docs/plans/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human
- [MC0.2](https://github.com/Reid-Engineered/omnia/blob/a3676c09c5582e1528a59778b0f55de1972c958f/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--needs-human--hf1) Compare AVR implementations and review the scope · needs-human → HF1

## In progress

None.

## Ready to start (2)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-16** (Circuit context) C2.4 done — Implemented the deterministic circuit question set and CI proxy in `crates/omnia-circuit/tests/questions/` (`main.rs`, `sheets.rs`, `oracle.rs`, `proxy.rs`, `questions.rs`) and recorded …
- **2026-12-16** (Circuit context) C3.3 needs-human — Prepared the one-command Orion reference campaign for `HC4` (`bash docs/measurements/C3.3/run.sh`), archive validator/summarizer (`docs/measurements/C3.3/summarize.py`), and …
- **2026-12-16** (Circuit context) C4.1 done — Round-3 review follow-up to `#361` (1 medium, 9 low; every round-2 thread resolved). - **R3-M1.** `run_cb8.sh` cleans up exactly once, from its `EXIT` trap. It restores the manifest and …
- **2026-12-16** (Circuit context) C4.1 done — Round-2 review follow-up to `#361` (5 medium, 11 low). - **R2-M1 (bug).** A circuit rebuilt at the recognition's revision was accepted as `NoOp`, although its row layout differs. Fix: …
- **2026-12-15** (Application UI) U6.4 done — Follow-up to the independent review of `#345` by Gemini 4 Neon (UD5, UINV13). That review found three blockers at `18066175`; `69f58d4e` fixed the model browser panic, and this change …
- **2026-12-15** (Application UI) U6.4 done — Fixed desktop visual differences against `design/omnia-component-wizard.figcraft` across both Gray and Graphite themes (UK3, UD5, UINV1, UINV11, UINV12, UINV13, PQ3, PD5, UQ18–UQ21). The …
- **2026-12-15** (Application UI) U6.4 blocked (desktop visual differences) — Completed native macOS comparison of the 24 FigCraft reference frames (12 per theme) on implementation `e8d0378f` (UD5, UINV13, UQ18–UQ21). Exercised both …
- **2026-12-15** (Application UI) U6.4 blocked (desktop visual comparison outstanding) — Implemented the component wizard to the merged study (UK3, UD3, UD5, UD12, UD17, UINV12, UINV13, PD2, PD4, PD5, PK3, PK10, PD10, UQ18–UQ21). …
- **2026-12-15** (Circuit context) C4.1 done — Review follow-up to `#361` (independent review, request-changes: 5 medium, 5 low). - **M1 (bug).** `Recognition::update` rematches locally only for a real edit (`dirty` set). Before this, …
- **2026-12-15** (Circuit context) C4.1 done — Patterns and matcher (`CD12`, `CK6`, `CK11`, `CB8`, `CINV8`). *Superseded in part (annotated 2026-12-16): the CB8 numbers and the CB1 note below are replaced by the 2026-12-16 entry and …

All entries: [Log](Log).
