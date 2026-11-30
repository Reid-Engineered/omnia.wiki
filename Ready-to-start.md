# Ready to start

`todo` tasks sorted by their **Depends** line. This reads the Depends line only:
also check the roadmap's rules, human checkpoints and owned files before starting,
as AGENTS.md says.

## Ready

The Depends line names only tasks that are `done` (a `needs-human` dependency is not done), or says there are none.

| Task | Roadmap | Title | Depends |
| --- | --- | --- | --- |
| [U5.2](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/ui-roadmap.md#u52-placement--todo) | [Application UI](Application-UI-roadmap) | Placement | [T5.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/canvas-roadmap.md#t53-place-move-rotate-mirror-delete--done) ✓, [U4.2](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/ui-roadmap.md#u42-part-picker--done) ✓, parts [P2.4](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/parts-roadmap.md#p24-omnia-parts-document-bridge-and-library-diff--done) ✓ |
| [S1.4](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/sim-roadmap.md#s14-simengine-trait-lock-free-samplering-and-simresult--todo) | [Simulation](Simulation-roadmap) | `SimEngine` trait, lock-free `SampleRing`, and `SimResult` | [S1.2](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/sim-roadmap.md#s12-omnia-sim-core-bindings-circuitir-netlist-emitter--done) ✓ |
| [S3.2](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/sim-roadmap.md#s32-on-sheet-probes-supply-rails-and-instrument-blocks-xsc1-xmm1-xbp1--todo) | [Simulation](Simulation-roadmap) | On-sheet probes, supply rails, and instrument blocks (`XSC1`, `XMM1`, `XBP1`) | [S1.1](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/sim-roadmap.md#s11-v1-analog-symbol-set-and-symbol-class--done) ✓, [S1.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/sim-roadmap.md#s13-deterministic-erc-engine--done) ✓, [T4.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/canvas-roadmap.md#t43-overlay-hover-and-selection--done) ✓, [T5.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/canvas-roadmap.md#t53-place-move-rotate-mirror-delete--done) ✓ |
| [C1.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/context-roadmap.md#c13-incremental-update--todo) | [Circuit context](Circuit-context-roadmap) | Incremental update | [C1.1](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/context-roadmap.md#c11-net-delta-in-change--done) ✓, [C1.2](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/context-roadmap.md#c12-crate-and-circuit-graph--done) ✓, [C1.9](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓ |
| [E2.1](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/plugin-roadmap.md#e21-omnia-doc-namespaced-docext-commandpluginpatch-and-ron-version-4--todo) | [Plugins](Plugin-roadmap) | `omnia-doc` namespaced `DocExt`, `Command::PluginPatch` and RON `version: 4` | [E0.2](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/plugin-roadmap.md#e02-owner-sign-off-and-repository-registration--done--he0-signed-2026-11-29) ✓, [P2.3](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/parts-roadmap.md#p23-ron-version-3-v2-migration-and-file-host-behaviour--done) ✓, [C1.9](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓, [C1.1](https://github.com/Reid-Engineered/omnia/blob/67cce77816209a395df921707d69073d5bc8ad34/context-roadmap.md#c11-net-delta-in-change--done) ✓ |

## Check by hand

The Depends line has wording a script should not judge ("or", a milestone, a condition), or names something that is not a task, and nothing in it is known to be unmet. Read the Depends line before starting.

None.
