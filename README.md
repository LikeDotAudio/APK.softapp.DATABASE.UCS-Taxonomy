# UCS Category Taxonomy (`DATABASE.UCS-Taxonomy`)

> **Type**: launcher manifest only — no source of its own
> **Points at**: `Softapps/DATATYPE/DATATYPE.soundfx.UCS`
> **Remote**: `https://github.com/LikeDotAudio/APK.softapp.DATABASE.UCS-Taxonomy.git`

---

## What it is

This repository is two files: this README and `display.json`. It puts **UCS Category
Taxonomy** on the launcher. The taxonomy is not here. It lives in
`Softapps/DATATYPE/DATATYPE.soundfx.UCS`:

- `categories/*.json` — UCS v8.2.1, 94 categories, 828 subcategories, each with synonyms and an
  `acoustic_signature` (morphology, separability tier, gates, priors);
- `validate_signatures.py` — checks every signature against the spec;
- `fsd50k_calibrate.py` and its crosswalk/calibration JSON — the measurement behind the priors.

The signature grammar and scoring math are in
`Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Documentation/Specs/ucs_signature_spec.md`.
The Scanalyzer reaches this folder through a symlink,
`SCANALYZER.Like.audio/02_DATABASES/DATABASE.UCS-Taxonomy -> ../../DATABASE.UCS-Taxonomy`.

## The manifest

`display.json` is read by `walk_project()` / `place_app()` in
`PODS/POD.THIN/WEB.OsApi/SRC/server.py`. Its `entry`, `UCS/README.md`, is not a file in this
folder, so the reader skips it and opens the folder itself. `kind: "doc"` and `topic` are not
read by that reader; nothing publishes on `APK.audio/Gui/Display/UCS_Taxonomy`.
`subGroup: "Taxonomy"` does not start with a digit, so it files the folder at no pipeline stage.

## Philosophy

- **One copy of the taxonomy.** The data lives once, in `DATATYPE.soundfx.UCS`, where the sample
  analyzer's `build.rs` compiles it in; this folder only points at it.
- **A soft app declares itself.** The folder exists to carry `display.json`.

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
