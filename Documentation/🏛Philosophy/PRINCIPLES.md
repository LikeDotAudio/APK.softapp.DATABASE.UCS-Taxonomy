# Principles — DATABASE.UCS-Taxonomy

A pointer to the UCS taxonomy in `Softapps/DATATYPE/DATATYPE.soundfx.UCS`. Ecosystem rules: the APK.audio root's `Documentation/🏛Philosophy/`.

| Principle | Kept by |
|---|---|
| **One copy of the taxonomy.** The data lives once, in `DATATYPE.soundfx.UCS/categories/`, where the sample analyzer compiles it in; this folder only points. | `PROCESSOR.SampleAnalyzer/build.rs` reads `DATATYPE.soundfx.UCS` |
| **One tile per dataset, at the data.** The launcher tile is the data repo's own `display.json`; a second manifest here described the same data and opened an empty folder, so it was removed (2026-10-30). | `DATATYPE.soundfx.UCS/display.json` → `index.html` |
| **Retire, never delete.** The repository and its history stay; this README says where everything went. | `README.md` |
