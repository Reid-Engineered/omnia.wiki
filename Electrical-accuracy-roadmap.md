# Electrical accuracy roadmap

Generated from [docs/plans/accuracy-roadmap.md](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md). Task ids link to the
task in the roadmap file.

**4% done (1 of 21 tasks).** 1 done, 0 doing, 20 to do, 0 blocked, 0 needing a human.

## Milestone EA0 — Define and replay cases

33% done (1 of 3 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [EA0.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea01-write-the-verification-contract--done) | Write the verification contract | done | docs | none |
| [EA0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea02-freeze-the-case-format-and-error-budgets--todo) | Freeze the case format and error budgets | todo | core | [EA0.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea01-write-the-verification-contract--done) ✓, [S2.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s21-full-dual-engine-differential-parity-suite-omnia-sim-tests--done) ✓, [S2.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s22-wien-bridge-oscillator-reference-verification-stc-wien-01--done) ✓ |
| [EA0.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea03-run-both-profiles-and-replay-evidence--todo) | Run both profiles and replay evidence | todo | core | [EA0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea02-freeze-the-case-format-and-error-budgets--todo) |

## Milestone EA1 — Establish independent references

0% done (0 of 3 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [EA1.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea11-build-independent-linear-references--todo) | Build independent linear references | todo | math | [EA0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea02-freeze-the-case-format-and-error-budgets--todo) |
| [EA1.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea12-calculate-ac-and-time-responses--todo) | Calculate AC and time responses | todo | math | [EA0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea02-freeze-the-case-format-and-error-budgets--todo) |
| [EA1.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea13-audit-models-and-terminal-mapping--todo) | Audit models and terminal mapping | todo | models | [EA0.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea03-run-both-profiles-and-replay-evidence--todo) |

## Milestone EA2 — Enforce physical laws

0% done (0 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [EA2.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea21-check-currents-voltages-and-energy--todo) | Check currents, voltages and energy | todo | physics | [EA0.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea03-run-both-profiles-and-replay-evidence--todo), [EA1.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea11-build-independent-linear-references--todo), [EA1.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea12-calculate-ac-and-time-responses--todo) |
| [EA2.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea22-prove-the-suite-catches-shared-faults--todo) | Prove the suite catches shared faults | todo | sensitivity | [EA2.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea21-check-currents-voltages-and-energy--todo) |

## Milestone EA3 — Generate equivalent circuits

0% done (0 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [EA3.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea31-generate-and-shrink-seeded-circuits--todo) | Generate and shrink seeded circuits | todo | generation | [EA0.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea03-run-both-profiles-and-replay-evidence--todo), [EA1.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea11-build-independent-linear-references--todo) |
| [EA3.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea32-test-equivalent-circuits-and-edits--todo) | Test equivalent circuits and edits | todo | generation | [EA3.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea31-generate-and-shrink-seeded-circuits--todo), [EA2.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea21-check-currents-voltages-and-energy--todo) |

## Milestone EA4 — Find numerical limits

0% done (0 of 1 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [EA4.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea41-stress-the-numerical-limits--todo) | Stress the numerical limits | todo | numerics | [EA1.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea13-audit-models-and-terminal-mapping--todo), [EA2.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea21-check-currents-voltages-and-energy--todo) |

## Milestone EA5 — Verify user-visible values

0% done (0 of 2 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [EA5.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea51-verify-the-readings-users-see--todo) | Verify the readings users see | todo | instruments | [EA0.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea03-run-both-profiles-and-replay-evidence--todo), [EA1.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea12-calculate-ac-and-time-responses--todo), [S3.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s32-on-sheet-probes-supply-rails-and-instrument-blocks-xsc1-xmm1-xbp1--done) ✓, [S3.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s33-floating-oscilloscope-xsc1--done-windows-golden-capture-waived-2026-12-08) ✓, [S3.4](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s34-floating-multimeter-xmm1-and-bode-plotter-xbp1--done-windows-golden-capture-waived-2026-12-08) ✓, [S3.5](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s35-results-panel-bottom-dock--done) ✓, [S3.6](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s36-gate-milestone-s3-live-wien-oscillator--instruments-check--done-hs3-signed-2026-12-08) ✓ |
| [EA5.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea52-compare-exported-and-agent-results--todo) | Compare exported and agent results | todo | interfaces | [EA5.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea51-verify-the-readings-users-see--todo), [S4.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/sim-roadmap.md#s41-agent--mcp-simulation-tools-omnia-agent--done) ✓ |

## Milestone EA6 — Validate models against published references

0% done (0 of 5 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [EA6.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea61-review-sources-and-redistribution-rights--todo) | Review sources and redistribution rights | todo | evidence | [EA0.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea02-freeze-the-case-format-and-error-budgets--todo) |
| [EA6.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea62-extract-and-normalize-reference-curves--todo) | Extract and normalize reference curves | todo | evidence | [EA6.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea61-review-sources-and-redistribution-rights--todo) |
| [EA6.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea63-automate-component-characterization--todo) | Automate component characterization | todo | models | [EA6.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea62-extract-and-normalize-reference-curves--todo), [EA1.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea13-audit-models-and-terminal-mapping--todo) |
| [EA6.4](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea64-replay-published-circuit-experiments--todo) | Replay published circuit experiments | todo | circuits | [EA6.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea62-extract-and-normalize-reference-curves--todo), [EA1.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea12-calculate-ac-and-time-responses--todo), [EA0.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea03-run-both-profiles-and-replay-evidence--todo) |
| [EA6.5](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea65-publish-model-accuracy-and-validated-ranges--todo) | Publish model accuracy and validated ranges | todo | evidence | [EA6.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea63-automate-component-characterization--todo), [EA6.4](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea64-replay-published-circuit-experiments--todo) |

## Milestone EA7 — Qualify and enforce the suite

0% done (0 of 3 tasks).

| Task | Title | Status | Lane | Depends |
| --- | --- | --- | --- | --- |
| [EA7.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea71-complete-fault-coverage-and-regressions--todo) | Complete fault coverage and regressions | todo | sensitivity | [EA2.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea22-prove-the-suite-catches-shared-faults--todo), [EA3.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea32-test-equivalent-circuits-and-edits--todo), [EA4.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea41-stress-the-numerical-limits--todo), [EA5.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea52-compare-exported-and-agent-results--todo) |
| [EA7.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea72-measure-campaign-cost-and-coverage--todo) | Measure campaign cost and coverage | todo | bench | [EA7.1](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea71-complete-fault-coverage-and-regressions--todo) |
| [EA7.3](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea73-enforce-approved-correctness-checks--todo) | Enforce approved correctness checks | todo | release | [EA7.2](https://github.com/Reid-Engineered/omnia/blob/aa85e29e5610524f36f1fb174065b6360b2999b7/docs/plans/accuracy-roadmap.md#ea72-measure-campaign-cost-and-coverage--todo) |

## Human checkpoints

See [Human checkpoints](Human-checkpoints).

## Log (4 entries)

- **2026-12-19** EA0.1 follow-up — Assigned window test registration to EA5.1, named EA0.2 placeholders and specified where later tasks freeze budgets under EAK1.
- **2026-12-19** EA0.1 done — Addressed independent review of EAD2–6 and EAK1. Pinned mutation controls, separated adaptive refinement and window coverage, and scoped EA6 claims to available evidence. HX1–3 remain open.
- **2026-12-19** EA0.1 revised — Updated EAD6, EATC8 and EAQ3 to use published evidence. EA6.1–5 replace the capture workflow. HX1 reviews sources and HX2 reviews the combined report. No laboratory work is required.
- **2026-12-19** EA0.1 initial — Defined EAD1–6, EAK1, EAINV1–4, EATC1–8 and EAQ1–3. EA0.2 starts implementation. HX1–3 remain open.
