# Ready to start

`todo` tasks sorted by their **Depends** line. This reads the Depends line only:
also check the roadmap's rules, human checkpoints and owned files before starting,
as AGENTS.md says.

## Ready

The Depends line names only tasks that are `done` (a `needs-human` dependency is not done), or says there are none.

| Task | Roadmap | Title | Depends |
| --- | --- | --- | --- |
| [S3.6](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/sim-roadmap.md#s36-gate-milestone-s3-live-wien-oscillator--instruments-check--todo--hs3) | [Simulation](Simulation-roadmap) | Gate: Milestone S3 (live Wien oscillator & instruments check) | [S3.2](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/sim-roadmap.md#s32-on-sheet-probes-supply-rails-and-instrument-blocks-xsc1-xmm1-xbp1--done) ✓, [S3.3](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/sim-roadmap.md#s33-floating-oscilloscope-xsc1--done-windows-golden-capture-waived-2026-12-08) ✓, [S3.4](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/sim-roadmap.md#s34-floating-multimeter-xmm1-and-bode-plotter-xbp1--done-windows-golden-capture-waived-2026-12-08) ✓, [S3.5](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/sim-roadmap.md#s35-results-panel-bottom-dock--done) ✓ |
| [C2.1](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c21-the-context-operation--todo) | [Circuit context](Circuit-context-roadmap) | The `context` operation | [C1.8](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c18-gate-milestone-c1--done--hc2-certified-2026-12-08-on-orion-owner-approved-amendment) ✓, [A1.8](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/mcp-roadmap.md#a18-mcp-over-stdio--done) ✓ |

## Check by hand

The Depends line has wording a script should not judge ("or", a milestone, a condition), or names something that is not a task, and nothing in it is known to be unmet. Read the Depends line before starting.

| Task | Roadmap | Title | Depends |
| --- | --- | --- | --- |
| [U4.7](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/ui-roadmap.md#u47-gate-milestone-u4--todo) | [Application UI](Application-UI-roadmap) | Gate: milestone U4 | [U4.1](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/ui-roadmap.md#u41-floating-instrument-frames--done) ✓ to [U4.6](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/ui-roadmap.md#u46-home-previews--done-windows-desktop-check-waived-2026-12-08) ✓ |
| [C3.1](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c31-roles-kinds-and-ground--todo) | [Circuit context](Circuit-context-roadmap) | Roles, kinds and ground | [C1.8](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c18-gate-milestone-c1--done--hc2-certified-2026-12-08-on-orion-owner-approved-amendment) ✓, parts P2 |
| [C5.1](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c51-snapshots--todo) | [Circuit context](Circuit-context-roadmap) | Snapshots | [C1.8](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c18-gate-milestone-c1--done--hc2-certified-2026-12-08-on-orion-owner-approved-amendment) ✓, and [A3.1](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/mcp-roadmap.md#a31-job-model--done) ✓ or [A4.1](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/mcp-roadmap.md#a41-app-host-design--done-ha4-approved-2026-12-07) ✓ |
| [C5.2](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c52-connectivity-refinements--todo-optional) | [Circuit context](Circuit-context-roadmap) | Connectivity refinements | [C1.8](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c18-gate-milestone-c1--done--hc2-certified-2026-12-08-on-orion-owner-approved-amendment) ✓ and split tails measured in [C1.1](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c11-net-delta-in-change--done) ✓ or [C1.8](https://github.com/Reid-Engineered/omnia/blob/70d55457736c0719a7c10ae94d5e7909ddf397e0/context-roadmap.md#c18-gate-milestone-c1--done--hc2-certified-2026-12-08-on-orion-owner-approved-amendment) ✓ (CQ7) |
