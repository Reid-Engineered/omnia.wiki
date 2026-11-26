# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/bea99fdf6b6d2380600b52d5519f5f246a6066a5/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/bea99fdf6b6d2380600b52d5519f5f246a6066a5/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 81% | 39 | 0 | 8 | 0 | 1 | Milestone 5: editing |
| [Wiring](Wiring-roadmap) | 52% | 13 | 0 | 12 | 0 | 0 | Milestone W2: wires follow moved parts |
| [Agent control](Agent-control-roadmap) | 42% | 11 | 0 | 15 | 0 | 0 | Milestone A1: headless read, preview, apply, undo |
| [Application UI](Application-UI-roadmap) | 26% | 12 | 0 | 32 | 0 | 1 | Milestone U0: decisions and spikes |
| [Simulation](Simulation-roadmap) | 8% | 2 | 0 | 20 | 0 | 1 | Milestone S0: plan, sign-off and spikes |
| [Parts](Parts-roadmap) | 28% | 4 | 0 | 10 | 0 | 0 | Milestone P1: `omnia-parts`, containers and built-in compiler |
| [Circuit context](Circuit-context-roadmap) | 12% | 3 | 0 | 22 | 0 | 0 | Milestone C1: the engine |
| **All** | **40%** | 84 | 0 | 119 | 0 | 3 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [T5.4](https://github.com/Reid-Engineered/omnia/blob/bea99fdf6b6d2380600b52d5519f5f246a6066a5/canvas-roadmap.md#t54-gate-milestone-5--needs-human) Gate: milestone 5 · needs-human
- [U0.3](https://github.com/Reid-Engineered/omnia/blob/bea99fdf6b6d2380600b52d5519f5f246a6066a5/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--needs-human--uh1) Spike US1 and US5: chrome and goldens · needs-human → UH1
- [S0.4](https://github.com/Reid-Engineered/omnia/blob/bea99fdf6b6d2380600b52d5519f5f246a6066a5/sim-roadmap.md#s04-spike-ss2-live-oscilloscope-ring-buffer-overhead--needs-human) Spike SS2: live oscilloscope ring-buffer overhead · needs-human

## In progress

None.

## Ready to start (5)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-11-25** (Canvas) T5.4  needs-human  Full Orion remote campaign on `a022e6a` (`owner-run.sh --remote`, owner-approved, `22:10:50–22:54:24Z`, binary SHA-256 `598170c1…`, 160/160 runs) exited `1` (`fail`) on a single …
- **2026-11-25** (Canvas) T5.4  needs-human  First Orion remote campaign on `343a331` (`owner-run.sh --remote`, owner-approved) aborted `incomplete` (gate exit 2) on `s100/1k-drag-part-1` ( …
- **2026-11-25** (Canvas) T5.4 needs-human — implemented `--script drag-part` (native and `--headless`) in `crates/omnia-bench/src/drag_part.rs` (wired in `driver.rs`, `harness.rs`, `lib.rs`, `main.rs`, `scripts.rs`; public …
- **2026-11-25** (Canvas) T5.3 done — implemented place, move, rotate, mirror, delete and overlay ghosts (D7, K2, INV4, INV5, INV6, INV7, INV11, B10, WD3, WD10, parts-plan §14, ui-plan §14). `tool/place.rs`: `PlaceRequest`, …
- **2026-11-25** (Wiring) W3.5 review fixes - done. Addressed independent review findings B1-B4 and N1-N2 under coordinator-widened ownership of `crates/omnia-canvas/src/overlay.rs` (`is_rubber_banding`, …
- **2026-11-25** (Wiring) W3.5 done - tool half of Delete with wires (WD10, WQ4 default No). T5.3 had already wired `ToolRequest::DeleteSelection` in `overlay.rs` to read `prefs().delete_wires_with_part` when it builds …
- **2026-11-25** (Agent control) A1.9 review fixes — addressed all PR #134 independent review findings (Opus 5.5): downgraded the 5 reserved/unreturned error codes (`unsupported_in_mode`, `protocol_version_unsupported`, …
- **2026-11-25** (Agent control) A1.9 done — wrote `docs/agent/omnia-agent.md`, `docs/agent/evidence.md`, and `docs/agent/CHANGES.md` (mcp-plan.md section 13, AK7, AINV11), plus automated drift-detection integration tests in …
- **2026-11-25** (Agent control) A1.8 review fixes — addressed all PR #129 independent review findings: validate opening stateless requests (`_meta` structure, non-handshake method, known stateless method) before locking …
- **2026-11-25** (Agent control) A1.8 done — new `crates/omnia-cli/src/mcp.rs` (wired into `crates/omnia-cli/src/main.rs` as `omnia mcp [--root DIR]...`) and 6 exact transcript fixture pairs under …

All entries: [Log](Log).
