# Architecture — DATABASE.UCS-Taxonomy

## What is here
`README.md` and this wiki. No manifest since 2026-10-30, so the OsApi Softapps walker (`walk_project()`) finds nothing to list and this folder puts no tile on the launcher. The Scanalyzer reaches it through `SCANALYZER.Like.audio/02_DATABASES/DATABASE.UCS-Taxonomy`.

## What it points at
`PODS/POD.THIN/Softapps/DATATYPE/DATATYPE.soundfx.UCS`:
- `display.json` + `index.html` — **the** UCS Category Taxonomy tile (id `UCS_Taxonomy`, Scanalyzer › Taxonomy), a read-only browser over the category files.
- `categories/*.json`, `signature_vocabulary.json`, `validate_signatures.py`, the calibrators and their data.
- The spec: `Documentation/🧩Manual and Artifacts/ucs_signature_spec.md` there.
- Consumed at compile time by `PROCESSOR.SampleAnalyzer/build.rs`.
