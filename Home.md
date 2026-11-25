# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/343a3312ce8f01cb0e88142c091b9f700274f419/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/343a3312ce8f01cb0e88142c091b9f700274f419/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 82% | 39 | 0 | 7 | 0 | 1 | Milestone 5: editing |
| [Wiring](Wiring-roadmap) | 48% | 12 | 1 | 12 | 0 | 0 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 38% | 10 | 0 | 16 | 0 | 0 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 24% | 11 | 0 | 33 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 21 | 0 | 0 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 14% | 2 | 0 | 12 | 0 | 0 | Milestone P0: plan, decisions and spike |
| [Circuit context](Circuit-context-roadmap) | 12% | 3 | 0 | 22 | 0 | 0 | Milestone C1: the engine |
| **All** | **38%** | 79 | 1 | 123 | 0 | 2 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [T5.4](https://github.com/Reid-Engineered/omnia/blob/343a3312ce8f01cb0e88142c091b9f700274f419/canvas-roadmap.md#t54-gate-milestone-5--needs-human) Gate: milestone 5 · needs-human
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/343a3312ce8f01cb0e88142c091b9f700274f419/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1

## In progress

- [W3.5](https://github.com/Reid-Engineered/omnia/blob/343a3312ce8f01cb0e88142c091b9f700274f419/wiring-roadmap.md#w35-delete-with-wires--doing-doc-half-delete-with_wires-done-tool-half-waits-t53) Delete with wires · doing (doc half: Delete with_wires done; tool half waits T5.3)

## Ready to start (6)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-25** (Canvas) T5.4 needs-human — implemented `--script drag-part` (native and `--headless`) in `crates/omnia-bench/src/drag_part.rs` (wired in `driver.rs`, `harness.rs`, `lib.rs`, `main.rs`, `scripts.rs`; public …
- **2026-11-25** (Canvas) T5.3 done — implemented place, move, rotate, mirror, delete and overlay ghosts (D7, K2, INV4, INV5, INV6, INV7, INV11, B10, WD3, WD10, parts-plan §14, ui-plan §14). `tool/place.rs`: `PlaceRequest`, …
- **2026-11-25** (Agent control) A1.8 review fixes — addressed all PR #129 independent review findings: validate opening stateless requests (`_meta` structure, non-handshake method, known stateless method) before locking …
- **2026-11-25** (Agent control) A1.8 done — new `crates/omnia-cli/src/mcp.rs` (wired into `crates/omnia-cli/src/main.rs` as `omnia mcp [--root DIR]...`) and 6 exact transcript fixture pairs under …
- **2026-11-25** (Circuit context) C1.2 review fixes — addressed all PR #128 independent review findings: replaced internal `FxHashMap` fields with a non-iterable `LookupMap` (`rustc_hash::FxHasher`, no `IntoIterator` or iterator …
- **2026-11-25** (Circuit context) C1.2 done — added GPUI-free crate `crates/omnia-circuit/` (`Cargo.toml`, `clippy.toml`, `src/lib.rs`, `src/intern.rs`, `src/keys.rs`, `src/graph.rs`, `tests/graph.rs`, `tests/invariants.rs`) and …
- **2026-11-24** (Canvas) T5.5 done — added `Isometry::Transform { delta, pivot, by }` in `follow.rs` and `Command::Transform { items, delta, pivot, by, follow }` in `command.rs` (D2, INV4, INV10, WD3, WINV1-WINV4). …
- **2026-11-24** (Canvas) T5.2 done — `tool.rs`: a pure `ToolMachine` over `Tool { Select, Wire, Place, Label }` with the states idle, hovering, dragging, placing and wiring. In Select a left press on an item drags the …
- **2026-11-24** (Canvas) T4.6 done — Orion reference campaign `pass` (frozen `gate.py`, exit 0) at clean main `d39778b`, binary `4b2e3cf…` (unchanged before/after), 06:17–06:54 UTC. The owner confirmed the physical …
- **2026-11-24** (Canvas) T4.6 needs-human — made the owner-run campaign one command: `docs/measurements/T4.6/owner-run.sh` (`--check` for preflight only). It wraps the frozen `gate.py` unchanged. It refuses to start over SSH …

All entries: [Log](Log).
