# Ready to start

`todo` tasks sorted by their **Depends** line. This reads the Depends line only:
also check the roadmap's rules, human checkpoints and owned files before starting,
as AGENTS.md says.

## Ready

The Depends line names only tasks that are `done` (a `needs-human` dependency is not done), or says there are none.

| Task | Roadmap | Title | Depends |
| --- | --- | --- | --- |
| [U5.2](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/ui-roadmap.md#u52-placement--todo) | [Application UI](Application-UI-roadmap) | Placement | [T5.3](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/canvas-roadmap.md#t53-place-move-rotate-mirror-delete--done) ✓, [U4.2](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/ui-roadmap.md#u42-part-picker--done) ✓, parts [P2.4](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/parts-roadmap.md#p24-omnia-parts-document-bridge-and-library-diff--done) ✓ |
| [S1.2](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/sim-roadmap.md#s12-omnia-sim-core-bindings-circuitir-netlist-emitter--todo) | [Simulation](Simulation-roadmap) | `omnia-sim` core: bindings, `CircuitIr`, netlist emitter | [S1.1](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/sim-roadmap.md#s11-v1-analog-symbol-set-and-symbol-class--done) ✓, context [C1.9](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓ (`Circuit::bindings`: state-matched pin-to-net bindings and declared ground evidence, `XD4`) |
| [E0.3](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/plugin-roadmap.md#e03-spike-es1-wasmtime-component-model-licence-audit-and-startuprss-budget--todo) | [Plugins](Plugin-roadmap) | Spike ES1: `wasmtime` Component Model, licence audit and startup/RSS budget | [E0.2](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/plugin-roadmap.md#e02-owner-sign-off-and-repository-registration--done--he0-signed-2026-11-29) ✓ |
| [E0.4](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/plugin-roadmap.md#e04-spike-es2-gpui-level-2-shared-memory-ring-vs-native-probe-on-wayland-and-windows--todo) | [Plugins](Plugin-roadmap) | Spike ES2: GPUI Level 2 shared-memory ring vs native probe on Wayland and Windows | [E0.2](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/plugin-roadmap.md#e02-owner-sign-off-and-repository-registration--done--he0-signed-2026-11-29) ✓ |
| [E1.1](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/plugin-roadmap.md#e11-omnia-plugin-crate-manifest-schema-oplugin-archive-loader-and-packer--todo) | [Plugins](Plugin-roadmap) | `omnia-plugin` crate: manifest schema, `.oplugin` archive loader and packer | [E0.2](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/plugin-roadmap.md#e02-owner-sign-off-and-repository-registration--done--he0-signed-2026-11-29) ✓ |

## Check by hand

The Depends line has wording a script should not judge ("or", a milestone, a condition), or names something that is not a task, and nothing in it is known to be unmet. Read the Depends line before starting.

| Task | Roadmap | Title | Depends |
| --- | --- | --- | --- |
| [C1.1](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/context-roadmap.md#c11-net-delta-in-change--todo) | [Circuit context](Circuit-context-roadmap) | Net delta in `Change` | [C0.2](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/context-roadmap.md#c02-owner-decisions--done--hc1-signed-2026-11-23-owner-delegated) ✓; parts [P2.1](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/parts-roadmap.md#p21-definition-table-validator-and-stored-part-fields-in-omnia-doc--done) ✓, [P2.2](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/parts-roadmap.md#p22-placepart-definitions-setparam-updatepartdef-changemodified-and-value-sync--done) ✓ and [P2.3](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/parts-roadmap.md#p23-ron-version-3-v2-migration-and-file-host-behaviour--done) ✓; [C1.9](https://github.com/Reid-Engineered/omnia/blob/cb27408a6c19801136027ba5b01df68a11cd9f08/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--done) ✓ (which edits `doc.rs` first); CQ10 (XD7) |
