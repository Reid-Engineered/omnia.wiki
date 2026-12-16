# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/801ad2897adf8c67acbfb8fa998c12d49ad34d37/ROADMAP.md) for
product stages and the `docs/plans/*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/801ad2897adf8c67acbfb8fa998c12d49ad34d37/AGENTS.md)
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
| [Circuit context](Circuit-context-roadmap) | 56% | 14 | 0 | 11 | 0 | 0 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| [MCU support](MCU-roadmap) | 6% | 1 | 0 | 13 | 0 | 1 | Milestone MC0 — Establish feasibility |
| **All** | **83%** | 211 | 0 | 39 | 0 | 2 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [E0.4](https://github.com/Reid-Engineered/omnia/blob/801ad2897adf8c67acbfb8fa998c12d49ad34d37/docs/plans/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human
- [MC0.2](https://github.com/Reid-Engineered/omnia/blob/801ad2897adf8c67acbfb8fa998c12d49ad34d37/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--needs-human--hf1) Compare AVR implementations and review the scope · needs-human → HF1

## In progress

None.

## Ready to start (3)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-15** (Application UI) U6.4 done — Follow-up to the independent review of `#345` by Gemini 4 Neon (UD5, UINV13). That review found three blockers at `18066175`; `69f58d4e` fixed the model browser panic, and this change …
- **2026-12-15** (Application UI) U6.4 done — Fixed desktop visual differences against `design/omnia-component-wizard.figcraft` across both Gray and Graphite themes (UK3, UD5, UINV1, UINV11, UINV12, UINV13, PQ3, PD5, UQ18–UQ21). The …
- **2026-12-15** (Application UI) U6.4 blocked (desktop visual differences) — Completed native macOS comparison of the 24 FigCraft reference frames (12 per theme) on implementation `e8d0378f` (UD5, UINV13, UQ18–UQ21). Exercised both …
- **2026-12-15** (Application UI) U6.4 blocked (desktop visual comparison outstanding) — Implemented the component wizard to the merged study (UK3, UD3, UD5, UD12, UD17, UINV12, UINV13, PD2, PD4, PD5, PK3, PK10, PD10, UQ18–UQ21). …
- **2026-12-15** (Circuit context) C2.2 done — Sixth review follow-up to `#355` by GPT-6.2 Sol (`CK10`, `CINV11`). `RenderBudget::BytesWithEnvelope` now refuses a reserve above `MAX_ENVELOPE_RESERVE` (256 bytes) with …
- **2026-12-15** (Circuit context) C2.2 done — Fifth review follow-up to `#355` by GPT-6.2 Sol (`CK10`, `CINV11`). The 4,096-byte request floor raised the agent's lowered render budget back up, so a minimum-budget request still …
- **2026-12-15** (Circuit context) C2.2 done — Fourth review follow-up to `#355` by GPT-6.2 Sol (`CK10`, `CINV11`). `budget_for_agent_envelope` now compares the complete empty agent response with the share loop's 96-byte envelope …
- **2026-12-15** (Circuit context) C2.2 done — Third review follow-up to `#355` by GPT-6.2 Sol (`CK10`, `CINV11`). The `omnia-circuit` share loop now reserves the separators between views before it computes shares, so a share is …
- **2026-12-15** (Circuit context) C2.2 done — Second review follow-up to `#355` by GPT-6.2 Sol (`CK10`, `CK15`, `CD14`, `CINV11`). Mixed requests now share one `CK10` allocation in request order: `omnia-circuit` gains …
- **2026-12-15** (Circuit context) C2.2 done — Review follow-up to the independent review of `#355` by Gemini 4 Neon (`CD14`, `CINV7`, `CINV11`, `AINV2`, `CK10`, `CK12`). `context` now enforces its effective budget on frozen pages: a …

All entries: [Log](Log).
