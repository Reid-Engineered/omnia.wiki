# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/75c975fdfc4e67d74ac7beaf1e676c0088542607/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/75c975fdfc4e67d74ac7beaf1e676c0088542607/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 82% | 39 | 0 | 8 | 0 | 0 | Milestone 5: editing |
| [Wiring](Wiring-roadmap) | 48% | 12 | 1 | 12 | 0 | 0 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 34% | 9 | 0 | 17 | 0 | 0 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 24% | 11 | 0 | 33 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 21 | 0 | 0 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 14% | 2 | 0 | 12 | 0 | 0 | Milestone P0: plan, decisions and spike |
| [Circuit context](Circuit-context-roadmap) | 8% | 2 | 0 | 23 | 0 | 0 | Milestone C1: the engine |
| **All** | **37%** | 77 | 1 | 126 | 0 | 1 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U0.3](https://github.com/Reid-Engineered/omnia/blob/75c975fdfc4e67d74ac7beaf1e676c0088542607/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1

## In progress

- [W3.5](https://github.com/Reid-Engineered/omnia/blob/75c975fdfc4e67d74ac7beaf1e676c0088542607/wiring-roadmap.md#w35-delete-with-wires--doing-doc-half-delete-with_wires-done-tool-half-waits-t53) Delete with wires · doing (doc half: Delete with_wires done; tool half waits T5.3)

## Ready to start (8)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-25** (Canvas) T5.3 done — implemented place, move, rotate, mirror, delete and overlay ghosts (D7, K2, INV4, INV5, INV6, INV7, INV11, B10, WD3, WD10, parts-plan §14, ui-plan §14). `tool/place.rs`: `PlaceRequest`, …
- **2026-11-24** (Canvas) T5.5 done — added `Isometry::Transform { delta, pivot, by }` in `follow.rs` and `Command::Transform { items, delta, pivot, by, follow }` in `command.rs` (D2, INV4, INV10, WD3, WINV1-WINV4). …
- **2026-11-24** (Canvas) T5.2 done — `tool.rs`: a pure `ToolMachine` over `Tool { Select, Wire, Place, Label }` with the states idle, hovering, dragging, placing and wiring. In Select a left press on an item drags the …
- **2026-11-24** (Canvas) T4.6 done — Orion reference campaign `pass` (frozen `gate.py`, exit 0) at clean main `d39778b`, binary `4b2e3cf…` (unchanged before/after), 06:17–06:54 UTC. The owner confirmed the physical …
- **2026-11-24** (Canvas) T4.6 needs-human — made the owner-run campaign one command: `docs/measurements/T4.6/owner-run.sh` (`--check` for preflight only). It wraps the frozen `gate.py` unchanged. It refuses to start over SSH …
- **2026-11-24** (Canvas) T4.6 needs-human — prepared the next Orion campaign. T1.6's attribution rejected every hover trace because the hover driver (#120) draws three startup frames before its warm-up; `bench run` now …
- **2026-11-23** (Canvas) T4.6 needs-human — completed the 150-invocation post-fix Orion schedule from clean main `b6c7981`. Frozen script returned fail (exit 1). All 20 hover reports passed sampling and INV11 but their …
- **2026-11-23** (Canvas) T4.6 needs-human — Orion hover reports exposed an extra draw in the startup count. The hover driver now primes the window and starts its scripted warm-up from a profiler snapshot, so the harness …
- **2026-11-23** (Canvas) T4.6 needs-human — ran all 150 invocations on Orion at clean main `9abfe05` under §2.1 (AC, four performance governors, active 1920×1080 Wayland panel at 60 Hz, 100%/125%, Baloo suspended). Frozen …
- **2026-11-23** (Canvas) T4.6 needs-human — Milestone 4 gate prepared; awaiting Orion reference campaign (`docs/measurements/T4.6/gate.py`). Implemented `bench run --script hover` in `crates/omnia-bench/src/hover.rs` (wired …

All entries: [Log](Log).
