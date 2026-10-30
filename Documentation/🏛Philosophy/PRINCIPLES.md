# Principles — DATABASE.UCS-Taxonomy

A launcher manifest that points at the UCS taxonomy. Ecosystem rules: the APK.audio root's `Documentation/🏛Philosophy/`.

| Principle | Kept by |
|---|---|
| **One copy of the taxonomy.** The data lives once, in `Softapps/DATATYPE/DATATYPE.soundfx.UCS/categories/`, where the sample analyzer compiles it in; this folder only points. | `PROCESSOR.SampleAnalyzer/build.rs` reads `DATATYPE.soundfx.UCS` |
| **A soft app declares itself.** The folder exists to carry `display.json`. | `display.json` |

## Where it falls short
- `entry` names `UCS/README.md`, which is not in this folder, so `walk_project()` ignores it and opens the folder.
- `kind: "doc"` and `topic` are read by nothing; `subGroup: "Taxonomy"` has no stage digits, so the folder files at no pipeline stage.
