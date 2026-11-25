# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/0085248736a021581103bf3b772c41aa033d1480/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/0085248736a021581103bf3b772c41aa033d1480/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 81% | 39 | 0 | 8 | 0 | 1 | Milestone 5: editing |
| [Wiring](Wiring-roadmap) | 48% | 12 | 1 | 12 | 0 | 0 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 42% | 11 | 0 | 15 | 0 | 0 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 26% | 12 | 0 | 32 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 20 | 0 | 1 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 21% | 3 | 0 | 11 | 0 | 0 | Milestone P1: `omnia-parts`, containers and built-in compiler |
| [Circuit context](Circuit-context-roadmap) | 12% | 3 | 0 | 22 | 0 | 0 | Milestone C1: the engine |
| **All** | **39%** | 82 | 1 | 120 | 0 | 3 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [T5.4](https://github.com/Reid-Engineered/omnia/blob/0085248736a021581103bf3b772c41aa033d1480/canvas-roadmap.md#t54-gate-milestone-5--needs-human) Gate: milestone 5 · needs-human
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/0085248736a021581103bf3b772c41aa033d1480/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/0085248736a021581103bf3b772c41aa033d1480/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human

## In progress

- [W3.5](https://github.com/Reid-Engineered/omnia/blob/0085248736a021581103bf3b772c41aa033d1480/wiring-roadmap.md#w35-delete-with-wires--doing-doc-half-delete-with_wires-done-tool-half-waits-t53) Delete with wires · doing (doc half: Delete with_wires done; tool half waits T5.3)

## Ready to start (5)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-25** (Canvas) T5.4  needs-human  Full Orion remote campaign on `a022e6a` (`owner-run.sh --remote`, owner-approved, `22:10:50–22:54:24Z`, binary SHA-256 `598170c1…`, 160/160 runs) exited `1` (`fail`) on a single …
- **2026-11-25** (Canvas) T5.4  needs-human  First Orion remote campaign on `343a331` (`owner-run.sh --remote`, owner-approved) aborted `incomplete` (gate exit 2) on `s100/1k-drag-part-1` ( …
- **2026-11-25** (Canvas) T5.4 needs-human — implemented `--script drag-part` (native and `--headless`) in `crates/omnia-bench/src/drag_part.rs` (wired in `driver.rs`, `harness.rs`, `lib.rs`, `main.rs`, `scripts.rs`; public …
- **2026-11-25** (Canvas) T5.3 done — implemented place, move, rotate, mirror, delete and overlay ghosts (D7, K2, INV4, INV5, INV6, INV7, INV11, B10, WD3, WD10, parts-plan §14, ui-plan §14). `tool/place.rs`: `PlaceRequest`, …
- **2026-11-25** (Agent control) A1.9 review fixes — addressed all PR #134 independent review findings (Opus 5.5): downgraded the 5 reserved/unreturned error codes (`unsupported_in_mode`, `protocol_version_unsupported`, …
- **2026-11-25** (Agent control) A1.9 done — wrote `docs/agent/omnia-agent.md`, `docs/agent/evidence.md`, and `docs/agent/CHANGES.md` (mcp-plan.md section 13, AK7, AINV11), plus automated drift-detection integration tests in …
- **2026-11-25** (Agent control) A1.8 review fixes — addressed all PR #129 independent review findings: validate opening stateless requests (`_meta` structure, non-handshake method, known stateless method) before locking …
- **2026-11-25** (Agent control) A1.8 done — new `crates/omnia-cli/src/mcp.rs` (wired into `crates/omnia-cli/src/main.rs` as `omnia mcp [--root DIR]...`) and 6 exact transcript fixture pairs under …
- **2026-11-25** (Application UI) U0.2 done — Applied every row of [ui-plan.md](https://github.com/Reid-Engineered/omnia/blob/0085248736a021581103bf3b772c41aa033d1480/ui-plan.md) §14 (approved at UH0) across `canvas-plan.md` (§1 …
- **2026-11-25** (Simulation) S0.4 review polish — SS2 uses a shared pair ring (SK6 capacity, D8 per-channel wording) and frame-counted SK8 cadence. S3.3 should use per-channel rings or update the plans if it adopts the shared …

All entries: [Log](Log).
