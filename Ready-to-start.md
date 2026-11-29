# Ready to start

`todo` tasks sorted by their **Depends** line. This reads the Depends line only:
also check the roadmap's rules, human checkpoints and owned files before starting,
as AGENTS.md says.

## Ready

The Depends line names only tasks that are `done` (a `needs-human` dependency is not done), or says there are none.

| Task | Roadmap | Title | Depends |
| --- | --- | --- | --- |
| [U5.2](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/ui-roadmap.md#u52-placement--todo) | [Application UI](Application-UI-roadmap) | Placement | [T5.3](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/canvas-roadmap.md#t53-place-move-rotate-mirror-delete--done) ✓, [U4.2](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/ui-roadmap.md#u42-part-picker--done) ✓, parts [P2.4](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/parts-roadmap.md#p24-omnia-parts-document-bridge-and-library-diff--done) ✓ |
| [P2.5](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/parts-roadmap.md#p25-document-benches-for-pb4-and-pb5-and-the-embedded-stress-sheet--todo) | [Parts](Parts-roadmap) | Document benches for `PB4` and `PB5` and the embedded stress sheet | [P1.5](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/parts-roadmap.md#p15-mounted-user-libraries-resolve-search-and-p1-benchmarks--done) ✓ (which adds the `omnia-parts` dependency to `crates/omnia-bench/Cargo.toml`), [P2.3](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/parts-roadmap.md#p23-ron-version-3-v2-migration-and-file-host-behaviour--done) ✓, [P2.4](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/parts-roadmap.md#p24-omnia-parts-document-bridge-and-library-diff--done) ✓ (catalog embedding) |
| [C1.9](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/context-roadmap.md#c19-bindings-and-ground-evidence-for-lowering--todo) | [Circuit context](Circuit-context-roadmap) | Bindings and ground evidence for lowering | [C1.2](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/context-roadmap.md#c12-crate-and-circuit-graph--done) ✓; sim [S1.1](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/sim-roadmap.md#s11-v1-analog-symbol-set-and-symbol-class--done) ✓ (symbol class); parts [P2.3](https://github.com/Reid-Engineered/omnia/blob/305cb2477e4fb4ff5eba073ef9e92f623ada59a1/parts-roadmap.md#p23-ron-version-3-v2-migration-and-file-host-behaviour--done) ✓ (releases `doc.rs`, XD7) |

## Check by hand

The Depends line has wording a script should not judge ("or", a milestone, a condition), or names something that is not a task, and nothing in it is known to be unmet. Read the Depends line before starting.

None.
