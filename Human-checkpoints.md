# Human checkpoints

Agents stop at these (AGENTS.md hard rule 4). Status comes from the roadmap task
whose heading carries `→ <checkpoint>`, or failing that the tasks named in **When**.

## Canvas

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| H1 | After [T0.6](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/canvas-roadmap.md#t06-spike-results-and-rendering-decision--done--h1) ✓ | T0.6 done → H1 | Reads `docs/spike-results.md`. If the outcome is not Plan A, decides how to proceed before any milestone 1 or 2 rendering task starts. |
| H2 | During [T3.3](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/canvas-roadmap.md#t33-wien-oscillator-fixture--done--h2) ✓ | T3.3 done → H2 | Approves the first golden images against the mockup. |
| H3 | During [T0.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/canvas-roadmap.md#t05-spike-s7-real-input-log--done) ✓ | T0.5 done | Performs the touchpad and mouse gestures for S7 while the logger runs. |
| H4 | After [T7.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/canvas-roadmap.md#t75-gate-final-report--done--h4) ✓ | T7.5 done → H4 | Reads the final budget report (approved 2026-11-26). |

## Wiring

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| HW1 | [W0.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/wiring-roadmap.md#w02-owner-decisions--done--hw1) ✓ | W0.2 done → HW1 | Answers WQ1 (canvas Q6). Answers WQ2 to WQ8 or leaves their defaults. Milestone W2 does not start without a "yes" to WQ1. |
| HW2 | [W4.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/wiring-roadmap.md#w42-manual-scenario-validation--done--hw2) ✓ | W4.2 done → HW2 | Performs the `TC` scenarios marked "MT" manually and records the observed results. About an hour. |
| HW3 | [W4.3](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/wiring-roadmap.md#w43-router-decision--done--hw3) ✓ | W4.3 done → HW3 | Reads WB7's measured refusal rate and decides whether the router (W4.4) is built. |
| HW4 | After [W4.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/wiring-roadmap.md#w45-final-wiring-report--done-hw4-approved-2026-12-07) ✓ | W4.5 done (`HW4` approved 2026-12-07) | Reads the final wiring report. |

## Agent control

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| HA1 | [A0.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/mcp-roadmap.md#a02-owner-decisions--done--ha1) ✓ | A0.2 done → HA1 | Answers AQ1 to AQ14 or keeps their defaults; turns AD1 to AD14 from PROPOSED to DECIDED or amends them. Milestone A1 does not start before HA1. |
| HA2 | [A1.10](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/mcp-roadmap.md#a110-gate-milestone-a1--done--ha2) ✓ | A1.10 done → HA2 | Runs the mcp-plan.md section 13 loop from an MCP client of their choice on a throwaway sheet and records the transcript. About half an hour. |
| HA3 | Before any A5 work | — | Decides whether a network transport is built, and its exposure. |
| HA4 | [A4.1](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/mcp-roadmap.md#a41-app-host-design--done-ha4-approved-2026-12-07) ✓ | A4.1 done (HA4 approved 2026-12-07) | Approves the in-app approval dialog and the agent-preview ghosts. **Approved 2026-12-07** (all five §11.6.6 defaults accepted). |
| HA5 | [A4.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/mcp-roadmap.md#a45-gate-milestone-a4--done--ha5) ✓ | A4.5 done → HA5 | Runs the AB3 campaign on the reference machine (canvas plan section 2.1). **Certified 2026-12-08** on Orion (`pass`, all 40 runs). |

## Application UI

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| UH0 | [U0.1](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/ui-roadmap.md#u01-owner-review--done--uh0-signed-2026-11-23) ✓ | U0.1 done → UH0 (signed 2026-11-23) | Reads ui-plan.md. Answers UQ1 to UQ13 or leaves their defaults. Approves the section 14 changes, which U0.2 then applies. Nothing else waits for it. |
| UH1 | During [U0.3](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/ui-roadmap.md#u03-spike-us1-and-us5-chrome-and-goldens--done--uh1-signed-2026-11-29) ✓ | U0.3 done → UH1 (signed 2026-11-29) | At the Orion laptop, tries the spike window's drag, double-click, resize edges and buttons on KDE Wayland, and on the Windows machine its snap layouts. About fifteen minutes. |
| UH2 | During [U1.9](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/ui-roadmap.md#u19-golden-harness-and-workspace-goldens--done--uh2-signed-2026-12-05-windows-goldens-waived-2026-12-08) ✓ | U1.9 done → UH2 (signed 2026-12-05; Windows goldens waived 2026-12-08) | Approves the first workspace goldens against `workspace-graphite.png` and `workspace-gray.png`, including every UQ1 substitution. **Signed 2026-12-05**; remaining Windows golden capture waived 2026-12-08 by owner. |
| UH3 | During [U3.7](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/ui-roadmap.md#u37-home-and-first-boot-goldens--done--uh3-signed-2026-12-08-windows-goldens-waived) ✓ | U3.7 done → UH3 (signed 2026-12-08; Windows goldens waived) | Approves Home and First boot goldens against their mockups. **Signed 2026-12-08** by owner (remaining Windows golden capture waived 2026-12-08). |
| UH4 | After [U5.6](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/ui-roadmap.md#u56-gate-final-ui-report--done--uh4-signed-2026-12-14) ✓ | U5.6 done → UH4 (signed 2026-12-14) | Reads the final UI report. **Signed 2026-12-14** by owner (`docs/ui-report.md`, `UB1`–`UB10` / `UINV1`–`UINV14`, and Windows `UB8` goldens verified and approved). |
| UH5 | During [U7.4](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/ui-roadmap.md#u74-toolbox-goldens-and-visual-sign-off--todo--uh5) | U7.4 todo → UH5 | Approves the Windows Toolbox goldens (closed, and open on Inspector, Project and Visibility, both themes, 1.0, 1.25, 1.5) against the direction A boards, with the list of every visible difference. |

## Simulation

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| HS1 | [S0.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/sim-roadmap.md#s02-owner-sign-off-and-plan-alignment--done-hs1-signed-2026-11-23-owner-delegated) ✓ | S0.2 done (HS1 signed 2026-11-23, owner-delegated) | Reviews `sim-plan.md`, answers `SQ1`–`SQ10` (including `SQ4` on `RIS-C` repo visibility/`deny.toml`), and approves `SD6`–`SD14`. Milestone S1 starts after `HS1`. **Signed 2026-11-23** by the coordinating agent under the owner's delegation of that date (answers in `sim-plan.md` section 14). |
| HS2 | [S4.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/sim-roadmap.md#s42-bundled-ngspice-distribution-packaging--final-licence-audit--done--hs2-signed-2026-12-08) ✓ | S4.2 done → HS2 (signed 2026-12-08) | Verifies the `SD12` `ngspice` build recipe, binary licence audit (zero GPL, zero third-party GPL/LGPL dynamic libraries, replaceable `libngspice` for LGPLv2.1 §6 `numparam`), and `THIRD_PARTY.md` entry on Windows and Linux. **Signed 2026-12-08** by owner (Linux/Windows bundle execution and Rust-crate binary notices tracked for pre-release follow-up). |
| HS3 | [S3.6](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/sim-roadmap.md#s36-gate-milestone-s3-live-wien-oscillator--instruments-check--done-hs3-signed-2026-12-08) ✓ | S3.6 done (HS3 signed 2026-12-08) | Opens the Wien oscillator in Omnia, clicks Run on both `ngspice` and `RIS-C`, inspects `XSC1` live waveforms, `XMM1`, `XBP1`, and Results dock, and approves visual/functional feel. **Signed 2026-12-08** by owner (Windows golden baseline capture and `SD10` `V = 0` ammeter lowering for `XMM1` `DC I`/`AC I`/`R` tracked as pre-release/outside-`S3.6` follow-ups). |
| HS4 | [S4.4](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/sim-roadmap.md#s44-gate-milestone-s4--final-orion-certification--done-hs4-signed-2026-12-09) ✓ | S4.4 done (HS4 signed 2026-12-09) | Runs the final Orion certification campaign (`SB1`–`SB8` + `B3`/`B4`/`UB3`/`UB4` with live simulation). **Signed 2026-12-09** by owner (accepting the archived `0dd4970` Orion certification results and supplemental dev `sim_gate_s3` verification in `docs/measurements/S4.4/orion-2026-12-08/`, including the recorded unattended `--remote` caveats). |

## Parts

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| HP0 | [P0.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/parts-roadmap.md#p02-owner-decisions-and-cross-plan-alignment--done-hp0-accepted-2026-11-20-amended-2026-11-23) ✓ | P0.2 done (HP0 accepted 2026-11-20; amended 2026-11-23) | Reviews `PD4`–`PD11` (turning PROPOSED to DECIDED or amending them) and answers or keeps defaults for `PQ1`–`PQ8`. Milestone P1 and P2 do not start before `HP0`. Accepted 2026-11-20; the amendments of 2026-11-23 were made under the owner's delegation (see the log). |
| HP1 | [P3.1](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/parts-roadmap.md#p31-reference-machine-gate-pb1pb5--done-hp1-accepted-2026-12-02) ✓ | P3.1 done (`HP1` accepted 2026-12-02) | Runs the `PB1`–`PB5` measurement script on the Orion reference laptop (canvas plan section 2.1) and accepts or blocks the gate. |

## Circuit context

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| HC1 | [C0.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/context-roadmap.md#c02-owner-decisions--done--hc1-signed-2026-11-23-owner-delegated) ✓ | C0.2 done → HC1 (signed 2026-11-23, owner-delegated) | Answers CQ1 to CQ11 or keeps their defaults (CQ9 is already answered by XD4, and CQ2 and CQ10 are bounded by XD5 and XD7); turns CB, CK and CD entries from PROPOSED to DECIDED or amends them, without reopening section 6.1; confirms which open tasks hold `command.rs` and `connectivity.rs` (CQ10). |
| HC2 | [C1.8](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/context-roadmap.md#c18-gate-milestone-c1--done--hc2-certified-2026-12-08-on-orion-owner-approved-amendment) ✓ | C1.8 done → HC2 (certified 2026-12-08 on Orion; owner-approved amendment) | Runs the CB1 to CB6, CB9 and CB10 campaign on the reference machine (canvas plan section 2.1). |
| HC3 | [C2.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/context-roadmap.md#c25-gate-milestone-c2--needs-human--hc3) | C2.5 needs-human → HC3 | Runs the circuit question set through an MCP client and model of their choice, with and without `omnia_context`, and records accuracy, tokens and calls per family; checks which result channel the client forwards. About an hour. |
| HC4 | [C3.3](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/context-roadmap.md#c33-gate-milestone-c3--needs-human--hc4) | C3.3 needs-human → HC4 | Runs the CB1 and CB7 campaign on the reference machine with tier 1 and tier 2 findings on. |
| HC5 | [C4.4](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/context-roadmap.md#c44-gate-milestone-c4--needs-human--hc5) | C4.4 needs-human → HC5 | Runs the CB1 and CB8 campaign on the reference machine with recognition on. |

## Plugins

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| HE0 | [E0.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/plugin-roadmap.md#e02-owner-sign-off-and-repository-registration--done--he0-signed-2026-11-29) ✓ | E0.2 done → HE0 (signed 2026-11-29) | Reviews `plugin-plan.md` (`EB1`–`EB9`, `EK1`–`EK12`, `ED11`–`ED13`, `EQ1`–`EQ8`), confirms or amends proposed items, and signs off to start `ES1`/`ES2` and Milestone E1. Accepted 2026-11-29. |
| HE1 | [E0.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/plugin-roadmap.md#e05-spike-review-denytoml-approval-and-surface-decision--todo--he1) | E0.5 todo → HE1 | Reviews `ES1` (`wasmtime` licence/size/cold-start/RSS) and `ES2` (GPUI Wayland + Windows shared-memory ring vs native probe) measurements, approves any `deny.toml` entry for `wasmtime`, and selects the Level 2 surface path (answering `Q7` first if a patched GPUI fork is ever chosen) before Milestones E2 and E4 begin. |
| HE2 | [E3.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/plugin-roadmap.md#e35-milestone-e3-gate-and-interactive-ui-review--todo--he2) | E3.5 todo → HE2 | Interactively tests a Level 0 bundle, a Level 1 Wasm tool/ERC plugin, a declarative themed panel, a 2D workbench tab, consent prompts and dev hot-reload in `omnia-app`, and approves visual/UX feel. |
| HE3 | [E4.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/plugin-roadmap.md#e45-final-reference-machine-gate-on-orion-eb1eb9--todo--he3) | E4.5 todo → HE3 | Runs the final Orion reference-machine campaign (`EB1`–`EB9` plus `B1`/`B3`/`B4`/`B9`/`UB1`/`UB3`/`UB4`/`UB5`/`UB10` regressions) and verifies a Level 2 workbench (targeting `Reid-Engineered/Spectare`) end-to-end. |

## MCU support

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| HF1 | [MC0.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--done) ✓ | MC0.2 done | **Signed (owner, 2026-12-18):** accepted `avr-emulator =0.1.2` (BSD-3-Clause, no deps) + Omnia ATmega328P device layer inside the MCD3 worker (with the five MC0.2 conditions), confirmed `MCQ1`–`MCQ3` defaults, and approved `MCK2` IPC caps (64 KiB request, 2 MiB binary reply). Unlocks Milestone MC1 (`MC1.0`, `MC1.1`, `MC1.3`). |
| HF2 | [MC2.4](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/mcu-roadmap.md#mc24-package-and-review-the-preview--todo--hf2) | MC2.4 todo → HF2 | The owner tries the digital demo and reviews supported features, installation packages and performance measurements from Orion. They decide whether to release the preview and proceed with more chip features and analog simulation. |
| HF3 | [MC4.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/mcu-roadmap.md#mc42-prove-or-reject-closed-loop-feasibility--todo--hf3) | MC4.2 todo → HF3 | The owner reviews the timing results from both analog simulators and decides whether to start a separate plan for two-way feedback. If they decline, one-way playback remains the supported option. |

## Electrical accuracy

| Checkpoint | When | Task status | What the owner does |
| --- | --- | --- | --- |
| HX1 | [EA6.1](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/accuracy-roadmap.md#ea61-review-sources-and-redistribution-rights--todo) | EA6.1 todo | Review source independence, permitted reuse, attribution, proposed evidence tiers and documented gaps before extraction. |
| HX2 | [EA6.5](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/accuracy-roadmap.md#ea65-publish-model-accuracy-and-validated-ranges--todo) | EA6.5 todo | Record gaps and approve only the claims supported by each source, model revision and tested range. |
| HX3 | [EA7.2](https://github.com/Reid-Engineered/omnia/blob/b98aae6e0beb08730ed81b256748c5f0bc000ca1/docs/plans/accuracy-roadmap.md#ea72-measure-campaign-cost-and-coverage--todo) | EA7.2 todo | Approve measured schedules, storage and enforcement before enabling CI gates. |
