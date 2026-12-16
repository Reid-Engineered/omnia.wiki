# MCU support roadmap

Generated from [docs/plans/mcu-roadmap.md](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md). Task ids link to the
task in the roadmap file.

**6% done (1 of 15 tasks).** 1 done, 0 doing, 14 to do, 0 blocked, 0 needing a human.

## Milestone MC0 — Establish feasibility

50% done (1 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC0.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc01-write-the-mcu-proposal--done) | Write the MCU proposal | done | docs | none |
| [MC0.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--todo--hf1) | Compare AVR implementations and review the scope | todo → HF1 | research | [MC0.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc01-write-the-mcu-proposal--done) ✓ |

## Milestone MC1 — Place and connect the part

0% done (0 of 4 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC1.0](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc10-establish-shared-crate-contracts--todo) | Establish shared crate contracts | todo | runtime | [MC0.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--todo--hf1) |
| [MC1.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc11-add-the-dip-symbol-and-definition--todo) | Add the DIP symbol and definition | todo | parts | [MC0.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--todo--hf1), [P2.4](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/parts-roadmap.md#p24-omnia-parts-document-bridge-and-library-diff--done) ✓, [S1.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/sim-roadmap.md#s11-v1-analog-symbol-set-and-symbol-class--done) ✓, [U4.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/ui-roadmap.md#u42-part-picker--done) ✓ |
| [MC1.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc12-validate-the-digital-topology--todo) | Validate the digital topology | todo | circuit | [MC1.0](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc10-establish-shared-crate-contracts--todo), [MC1.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc11-add-the-dip-symbol-and-definition--todo), [C1.9](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓, [S1.3](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/sim-roadmap.md#s13-deterministic-erc-engine--done) ✓ |
| [MC1.3](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc13-prepare-independent-firmware-fixtures--todo) | Prepare independent firmware fixtures | todo | fixtures | [MC0.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc02-compare-avr-implementations-and-review-the-scope--todo--hf1) |

## Milestone MC2 — Run and inspect firmware

0% done (0 of 5 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC2.0](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc20-validate-worker-messages--todo) | Validate worker messages | todo | protocol | [MC1.0](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc10-establish-shared-crate-contracts--todo) |
| [MC2.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc21-validate-firmware-images--todo) | Validate firmware images | todo | firmware | [MC1.0](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc10-establish-shared-crate-contracts--todo) |
| [MC2.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc22-implement-a-bounded-digital-runner--todo) | Implement a bounded digital runner | todo | runtime | [MC1.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc12-validate-the-digital-topology--todo), [MC1.3](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc13-prepare-independent-firmware-fixtures--todo), [MC2.0](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc20-validate-worker-messages--todo), [MC2.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc21-validate-firmware-images--todo) |
| [MC2.3](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc23-integrate-the-digital-workflow--todo) | Integrate the digital workflow | todo | app | [MC2.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc22-implement-a-bounded-digital-runner--todo), [S3.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/sim-roadmap.md#s31-simcontroller-toolbar-run-controls-and-live-status-bar-erc--done) ✓, [S3.5](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/sim-roadmap.md#s35-results-panel-bottom-dock--done) ✓ |
| [MC2.4](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc24-package-and-review-the-preview--todo--hf2) | Package and review the preview | todo → HF2 | release | [MC2.3](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc23-integrate-the-digital-workflow--todo) |

## Milestone MC3 — Extend device coverage

0% done (0 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC3.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc31-timer-compare-and-interrupts--todo) | Timer compare and interrupts | todo | runtime | [MC2.4](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc24-package-and-review-the-preview--todo--hf2) |
| [MC3.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc32-pwm-and-uart-transmit--todo) | PWM and UART transmit | todo | runtime | [MC3.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc31-timer-compare-and-interrupts--todo) |

## Milestone MC4 — Couple to analog simulation

0% done (0 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [MC4.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc41-replay-output-edges-into-a-passive-load--todo) | Replay output edges into a passive load | todo | simulation | [MC2.4](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc24-package-and-review-the-preview--todo--hf2), [S2.3](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/sim-roadmap.md#s23-gate-milestone-s2-dual-engine-parity--orion-solver-bench--done) ✓ |
| [MC4.2](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc42-prove-or-reject-closed-loop-feasibility--todo--hf3) | Prove or reject closed-loop feasibility | todo → HF3 | research | [MC4.1](https://github.com/Reid-Engineered/omnia/blob/dad75843dd4305b1df2ed67834cdd9fa8d44b155/docs/plans/mcu-roadmap.md#mc41-replay-output-edges-into-a-passive-load--todo) |

## Human checkpoints

See [Human checkpoints](Human-checkpoints).

## Log (3 entries)

- **2026-12-15** MC0.1 done — Added plain-language descriptions for all 15 tasks and three owner decisions, based on a draft by Gemini 4 Neon. Dependencies and approval requirements are unchanged.
- **2026-12-15** MC0.1 done — Moved MCU ids to MC, added the dispatch graph and split MC1.0, MC1.3 and MC2.0 from existing tasks. MC2.2 joins four inputs. HF1–HF3 remain open.
- **2026-12-15** MC0.1 done — Recorded the owner's ATmega328P selection, proposed MCD1–MCD5, MCTC1–MCTC7 and MCQ1–MCQ3. MCS1 is next. HF1 remains open.
