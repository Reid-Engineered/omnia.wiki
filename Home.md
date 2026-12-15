# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/b04cc2297bc56d789b2f8c4f8aa86ff135b8f363/ROADMAP.md) for
product stages and the `docs/plans/*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/b04cc2297bc56d789b2f8c4f8aa86ff135b8f363/AGENTS.md)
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
| [Circuit context](Circuit-context-roadmap) | 52% | 13 | 0 | 12 | 0 | 0 | Milestone C2: agent surface |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **88%** | 209 | 0 | 27 | 0 | 1 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [E0.4](https://github.com/Reid-Engineered/omnia/blob/b04cc2297bc56d789b2f8c4f8aa86ff135b8f363/docs/plans/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (3)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-15** (Application UI) U6.4 done — Follow-up to the independent review of `#345` by Gemini 4 Neon (UD5, UINV13). That review found three blockers at `18066175`; `69f58d4e` fixed the model browser panic, and this change …
- **2026-12-15** (Application UI) U6.4 done — Fixed desktop visual differences against `design/omnia-component-wizard.figcraft` across both Gray and Graphite themes (UK3, UD5, UINV1, UINV11, UINV12, UINV13, PQ3, PD5, UQ18–UQ21). The …
- **2026-12-15** (Application UI) U6.4 blocked (desktop visual differences) — Completed native macOS comparison of the 24 FigCraft reference frames (12 per theme) on implementation `e8d0378f` (UD5, UINV13, UQ18–UQ21). Exercised both …
- **2026-12-15** (Application UI) U6.4 blocked (desktop visual comparison outstanding) — Implemented the component wizard to the merged study (UK3, UD3, UD5, UD12, UD17, UINV12, UINV13, PD2, PD4, PD5, PK3, PK10, PD10, UQ18–UQ21). …
- **2026-12-14** (Wiring) W5.3 done — Re-review fixes after the Claude Sonnet 5.5 re-review (WD6, §8, TC-corner-06, TC-chain-03). The §8 introduction now says that the W5.3 rows TC-corner-05/06 and TC-chain-01..03 are covered …
- **2026-12-14** (Wiring) W5.3 done — Review fixes after the independent review by Claude Sonnet 5.5 (WD6, M10, TC-corner-01..06, TC-chain-01..03). Windows CI ("Standard checks (windows-latest)") passed on the earlier head …
- **2026-12-14** (Wiring) W5.3 blocked (macOS workspace tests) — WD4, WD5, WD6, WINV4, INV5, B10. Omnia_5 terminal starts use transformed pin geometry. Shift-click connects and continues without implicit connections on hover. …
- **2026-12-14** (Application UI) U6.3 done — Review fixes after the independent review by Claude Sonnet 5.5 (UK3, UD14, UD17, UINV2). Opening or closing a dropdown now resets its list state: a fresh `ScrollHandle` (the old one kept …
- **2026-12-14** (Application UI) U6.3 done — Part dropdowns, concept E (`docs/omnia-5-review.md` item 7, UK3, UD14, UD17, UINV10). `SYMBOL_CATALOG` is now `CatalogPart` rows with a group and a short description, in display order …
- **2026-12-14** (Application UI) U6.2 done — ERC issues popover (`docs/omnia-5-review.md` item 3, UK6, UD12, UD18, UINV12). `ErcBar` is now a pill with its own `UINV12` stop (`tab_order::STATUS_ERC` = 80 100) that opens …

All entries: [Log](Log).
