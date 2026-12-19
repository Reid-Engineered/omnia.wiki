# MCU support roadmap

Generated from [docs/plans/mcu-roadmap.md](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md). Task ids link to the
task in the roadmap file.

**13% done (2 of 15 tasks).** 2 done, 0 doing, 13 to do, 0 blocked, 0 needing a human.

## Milestone MC0 — Establish feasibility

100% done (2 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC0.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc01-write-the-mcu-proposal--done) | Write the MCU proposal | done | docs | none |
| [MC0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--done) | Compare AVR implementations and review the scope | done | research | [MC0.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc01-write-the-mcu-proposal--done) ✓ |

## Milestone MC1 — Place and connect the part

0% done (0 of 4 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC1.0](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc10-establish-shared-crate-contracts--todo) | Establish shared crate contracts | todo | runtime | [MC0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--done) ✓ |
| [MC1.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc11-add-the-dip-symbol-and-definition--todo) | Add the DIP symbol and definition | todo | parts | [MC0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--done) ✓, [P2.4](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/parts-roadmap.md#p24-omnia-parts-document-bridge-and-library-diff--done) ✓, [S1.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s11-v1-analog-symbol-set-and-symbol-class--done) ✓, [U4.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/ui-roadmap.md#u42-part-picker--done) ✓ |
| [MC1.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc12-validate-the-digital-topology--todo) | Validate the digital topology | todo | circuit | [MC1.0](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc10-establish-shared-crate-contracts--todo), [MC1.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc11-add-the-dip-symbol-and-definition--todo), [C1.9](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓, [S1.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s13-deterministic-erc-engine--done) ✓ |
| [MC1.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc13-prepare-independent-firmware-fixtures--todo) | Prepare independent firmware fixtures | todo | fixtures | [MC0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--done) ✓ |

## Milestone MC2 — Run and inspect firmware

0% done (0 of 5 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC2.0](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc20-validate-worker-messages--todo) | Validate worker messages | todo | protocol | [MC1.0](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc10-establish-shared-crate-contracts--todo) |
| [MC2.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc21-validate-firmware-images--todo) | Validate firmware images | todo | firmware | [MC1.0](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc10-establish-shared-crate-contracts--todo) |
| [MC2.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc22-implement-a-bounded-digital-runner--todo) | Implement a bounded digital runner | todo | runtime | [MC1.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc12-validate-the-digital-topology--todo), [MC1.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc13-prepare-independent-firmware-fixtures--todo), [MC2.0](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc20-validate-worker-messages--todo), [MC2.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc21-validate-firmware-images--todo) |
| [MC2.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc23-integrate-the-digital-workflow--todo) | Integrate the digital workflow | todo | app | [MC2.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc22-implement-a-bounded-digital-runner--todo), [S3.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s31-simcontroller-toolbar-run-controls-and-live-status-bar-erc--done) ✓, [S3.5](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s35-results-panel-bottom-dock--done) ✓ |
| [MC2.4](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc24-package-and-review-the-preview--todo--hf2) | Package and review the preview | todo → HF2 | release | [MC2.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc23-integrate-the-digital-workflow--todo) |

## Milestone MC3 — Extend device coverage

0% done (0 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC3.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc31-timer-compare-and-interrupts--todo) | Timer compare and interrupts | todo | runtime | [MC2.4](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc24-package-and-review-the-preview--todo--hf2) |
| [MC3.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc32-pwm-and-uart-transmit--todo) | PWM and UART transmit | todo | runtime | [MC3.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc31-timer-compare-and-interrupts--todo) |

## Milestone MC4 — Couple to analog simulation

0% done (0 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC4.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc41-replay-output-edges-into-a-passive-load--todo) | Replay output edges into a passive load | todo | simulation | [MC2.4](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc24-package-and-review-the-preview--todo--hf2), [S2.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s23-gate-milestone-s2-dual-engine-parity--orion-solver-bench--done) ✓ |
| [MC4.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc42-prove-or-reject-closed-loop-feasibility--todo--hf3) | Prove or reject closed-loop feasibility | todo → HF3 | research | [MC4.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/mcu-roadmap.md#mc41-replay-output-edges-into-a-passive-load--todo) |

## Human checkpoints

See [Human checkpoints](Human-checkpoints).

## Log (5 entries)

- **2026-12-18** MC0.2 done (HF1 signed) — Owner recorded HF1 decision: use `avr-emulator =0.1.2` (BSD-3-Clause, no dependencies) as the CPU with an Omnia-owned ATmega328P device layer in `omnia-mcu` inside the MCD3 worker (with the five MC0.2 conditions: exact version pin, gate unsupported AVRe+ instructions, reset SP to RAMEND, BSD fork contingency, keep GPL-3.0 `simavr` unbundled as reference only); keep `MCQ1`–`MCQ3` defaults (28-pin DIP at fixed 1 MHz, session-only HEX loading in MC2.1, digital preview first); and adopt the `MCK2` worker IPC caps (64 KiB request, 2 MiB binary trace reply). `mcu-plan.md`, `mcu-roadmap.md` and `docs/measurements/MC0.2.md` updated. Unlocks `MC1.0`, `MC1.1` and `MC1.3`.
- **2026-12-15** MC0.2 needs-human — Ran the same hand-assembled MCTC3, input-phase, reset and unsupported-operation probes on AVR8js 0.21.1, simavr 13d4ed3, litz-avr 0.17.0, avr8rs 0.1.1 and avr-emulator 0.1.2, outside the workspace (docs/measurements/MC0.2/). MCTC3 matches the hand count on simavr, litz-avr and avr-emulator; AVR8js and avr8rs charge CBI one cycle (period 5). No core models the input synchronizer and none traps every unsupported operation, so MCINV2 and the MCD3 traps belong to the adapter. litz-avr fails deny.toml. Diagnostic timing on a non-reference M1 Max, on battery under load, certifies nothing. Recommends avr-emulator plus an Omnia device layer; HF1 open.
- **2026-12-15** MC0.1 done — Added plain-language descriptions for all 15 tasks and three owner decisions, based on a draft by Gemini 4 Neon. Dependencies and approval requirements are unchanged.
- **2026-12-15** MC0.1 done — Moved MCU ids to MC, added the dispatch graph and split MC1.0, MC1.3 and MC2.0 from existing tasks. MC2.2 joins four inputs. HF1–HF3 remain open.
- **2026-12-15** MC0.1 done — Recorded the owner's ATmega328P selection, proposed MCD1–MCD5, MCTC1–MCTC7 and MCQ1–MCQ3. MCS1 is next. HF1 remains open.
