# Architecture — DATABASE.UCS-Taxonomy

## What is here
`display.json` (id `UCS_Taxonomy`, group `Scanalyzer`, sub-group `Taxonomy`) and documentation. The Scanalyzer reaches this folder through `SCANALYZER.Like.audio/02_DATABASES/DATABASE.UCS-Taxonomy`.

## What it points at
`PODS/POD.THIN/Softapps/DATATYPE/DATATYPE.soundfx.UCS`:
- `categories/*.json` — UCS v8.2.1, one file per category, each subcategory with synonyms and an `acoustic_signature` (morphology, separability tier, gates, priors); `categories/validate_signatures.py` checks every signature against the spec.
- `fsd50k_calibrate.py` with `fsd50k_crosswalk.json`, `fsd50k_calibration.json`, `fsd50k_separability.json` — the measurement behind the priors; `music_calibrate.py`, `producer_synonyms.json`.
- The signature grammar and scoring math: `SCANALYZER.Like.audio/Documentation/Specs/ucs_signature_spec.md`.
- Consumed at compile time by `PROCESSOR.SampleAnalyzer/build.rs`.

## How the launcher reads it
`walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/server.py` honours `entry` only when it is a file in the folder; `UCS/README.md` is not, so the folder opens as itself.
