# Ready to start

`todo` tasks sorted by their **Depends** line. This reads the Depends line only:
also check the roadmap's rules, human checkpoints and owned files before starting,
as AGENTS.md says.

## Ready

The Depends line names only tasks that are `done` (a `needs-human` dependency is not done), or says there are none.

| Task | Roadmap | Title | Depends |
| --- | --- | --- | --- |
| [U5.2](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/ui-roadmap.md#u52-placement--todo) | [Application UI](Application-UI-roadmap) | Placement | [T5.3](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/canvas-roadmap.md#t53-place-move-rotate-mirror-delete--done) ✓, [U4.2](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/ui-roadmap.md#u42-part-picker--done) ✓, parts [P2.4](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/parts-roadmap.md#p24-omnia-parts-document-bridge-and-library-diff--done) ✓ |
| [S1.2](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/sim-roadmap.md#s12-omnia-sim-core-bindings-circuitir-netlist-emitter--todo) | [Simulation](Simulation-roadmap) | `omnia-sim` core: bindings, `CircuitIr`, netlist emitter | [S1.1](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/sim-roadmap.md#s11-v1-analog-symbol-set-and-symbol-class--done) ✓, context [C1.9](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓ (`Circuit::bindings`: state-matched pin-to-net bindings and declared ground evidence, `XD4`) |
| [C1.3](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/context-roadmap.md#c13-incremental-update--todo) | [Circuit context](Circuit-context-roadmap) | Incremental update | [C1.1](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/context-roadmap.md#c11-net-delta-in-change--done) ✓, [C1.2](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/context-roadmap.md#c12-crate-and-circuit-graph--done) ✓, [C1.9](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓ |
| [E2.1](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/plugin-roadmap.md#e21-omnia-doc-namespaced-docext-commandpluginpatch-and-ron-version-4--todo) | [Plugins](Plugin-roadmap) | `omnia-doc` namespaced `DocExt`, `Command::PluginPatch` and RON `version: 4` | [E0.2](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/plugin-roadmap.md#e02-owner-sign-off-and-repository-registration--done--he0-signed-2026-11-29) ✓, [P2.3](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/parts-roadmap.md#p23-ron-version-3-v2-migration-and-file-host-behaviour--done) ✓, [C1.9](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓, [C1.1](https://github.com/Reid-Engineered/omnia/blob/4d5765026e4a771db2f874922ba6e05e771d23dc/context-roadmap.md#c11-net-delta-in-change--done) ✓ |

## Check by hand

The Depends line has wording a script should not judge ("or", a milestone, a condition), or names something that is not a task, and nothing in it is known to be unmet. Read the Depends line before starting.

None.
