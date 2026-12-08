# Omnia

A status view of the plans and roadmaps, generated from `main`. The files in the
repository are the source of truth: [ROADMAP.md](https://github.com/Reid-Engineered/omnia/blob/734b6eb3204a4f833c84a396b5838c79928e1392/ROADMAP.md) for
product stages and the `*-roadmap.md` files for tasks. See [AGENTS.md](https://github.com/Reid-Engineered/omnia/blob/734b6eb3204a4f833c84a396b5838c79928e1392/AGENTS.md)
for how work runs.

> **Do not edit this wiki.** Every page is rebuilt on each push to `main` and hand
> edits are overwritten. Change the roadmap or plan in a pull request instead.

## Roadmaps

| Roadmap | % done | Done | Doing | To do | Blocked | Needs human | Current milestone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Canvas](Canvas-roadmap) | 100% | 48 | 0 | 0 | 0 | 0 | all done |
| [Wiring](Wiring-roadmap) | 100% | 24 | 0 | 0 | 0 | 0 | all done |
| [Agent control](Agent-control-roadmap) | 100% | 26 | 0 | 0 | 0 | 0 | all done |
| [Application UI](Application-UI-roadmap) | 88% | 40 | 0 | 3 | 0 | 2 | Milestone U1: the workspace shell |
| [Simulation](Simulation-roadmap) | 73% | 17 | 0 | 4 | 0 | 2 | Milestone S3: live ERC, Run controls, and virtual instruments in `omnia-app` |
| [Parts](Parts-roadmap) | 100% | 14 | 0 | 0 | 0 | 0 | all done |
| [Circuit context](Circuit-context-roadmap) | 40% | 10 | 0 | 14 | 0 | 1 | Milestone C1: the engine |
| [Plugins](Plugin-roadmap) | 33% | 8 | 0 | 15 | 0 | 1 | Milestone E0: plan, decisions and spikes |
| **All** | **81%** | 187 | 0 | 36 | 0 | 6 | |

% done is done tasks over all tasks with a status, rounded down; replaced tasks are
left out.

## Blocked

None.

## Needs human

- [U1.10](https://github.com/Reid-Engineered/omnia/blob/734b6eb3204a4f833c84a396b5838c79928e1392/ui-roadmap.md#u110-gate-milestone-u1--needs-human) Gate: milestone U1 · needs-human
- [U5.5](https://github.com/Reid-Engineered/omnia/blob/734b6eb3204a4f833c84a396b5838c79928e1392/ui-roadmap.md#u55-instrument-content--needs-human) Instrument content · needs-human
- [S3.3](https://github.com/Reid-Engineered/omnia/blob/734b6eb3204a4f833c84a396b5838c79928e1392/sim-roadmap.md#s33-floating-oscilloscope-xsc1--needs-human-windows-golden-capture-pending) Floating Oscilloscope (`XSC1`) · needs-human (Windows golden capture pending)
- [S3.4](https://github.com/Reid-Engineered/omnia/blob/734b6eb3204a4f833c84a396b5838c79928e1392/sim-roadmap.md#s34-floating-multimeter-xmm1-and-bode-plotter-xbp1--needs-human) Floating Multimeter (`XMM1`) and Bode Plotter (`XBP1`) · needs-human
- [C1.8](https://github.com/Reid-Engineered/omnia/blob/734b6eb3204a4f833c84a396b5838c79928e1392/context-roadmap.md#c18-gate-milestone-c1--needs-human--hc2) Gate: milestone C1 · needs-human → HC2
- [E0.4](https://github.com/Reid-Engineered/omnia/blob/734b6eb3204a4f833c84a396b5838c79928e1392/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--needs-human) Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows · needs-human

## In progress

None.

## Ready to start (3)

See [Ready to start](Ready-to-start).

## Latest log entries

- **2026-12-08** (Agent control) A4.5 done — Certified `AB3` (`HA5`) on the Orion reference machine (`orion-laptop`, Intel Core i5-7300U CPU @ 2.60 GHz, Intel HD Graphics 620 KBL GT2 hardware Vulkan / `Mesa 26.2.3-arch1.1`, Linux …
- **2026-12-08** (Agent control) A4.5 needs-human — Implemented the `--agent-load` option of `bench run` (`crates/omnia-bench/src/agent_load.rs`, wired in `lib.rs`, `harness.rs`, `main.rs`; moved in-workspace `omnia-agent` from …
- **2026-12-08** (Agent control) A4.3 done — Captured and committed the 12 Windows golden baseline PNGs under `tests/golden/shell/agent-approval-{,tier3-}{graphite,gray}-{100,125,150}.png` (`1440×900`, `1800×1125`, `2160×1350`) on a …
- **2026-12-08** (Agent control) A4.4 done — Merged `origin/main` (PR #282 `A4.3`) and wired `A4.3` app-mode approval and preview ghosts with the `A4.4` local channel bridge ( …
- **2026-12-08** (Agent control) A4.3 needs-human — Addressed all 6 Major and 5 Minor findings from PR #282 independent review (`approval.rs`, `agent_host.rs`, `agent_approval_golden.rs`). (1) Major 1 (`AINV13`): Phase-1 entrypoints …
- **2026-12-08** (Agent control) A4.3 needs-human — Implemented agent preview ghosts (`crates/omnia-canvas/src/overlay/agent.rs`) and interactive in-app approval dialog and tier coordinator (`crates/omnia-app/src/approval.rs`) per …
- **2026-12-08** (Application UI) U4.6 done — Owner waived the remaining Windows desktop execution of `cargo test -p omnia-app --test home_preview_golden` (in-memory render/compare test; no baseline PNGs written) on 2026-12-08 …
- **2026-12-08** (Application UI) U4.4 done — Owner waived the remaining Windows desktop DirectX/DirectWrite execution of `cargo test -p omnia-app --test scale` on 2026-12-08 (keeping headless `scale` parity suites and diagnostic …
- **2026-12-08** (Application UI) U4.3 done — Owner waived the remaining Windows `960x600` golden baseline capture (`small_sizes_golden`) on 2026-12-08 (keeping headless `UTC-small` and diagnostic macOS checks recorded; Windows …
- **2026-12-08** (Application UI) U3.7 done — Owner signed off `UH3` and waived the remaining Windows 66-PNG baseline capture (`home_firstboot_golden`) on 2026-12-08; diagnostic macOS side-by-sides and Windows capture commands remain …

All entries: [Log](Log).
