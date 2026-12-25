# UCS Category Taxonomy (`DATABASE.UCS-Taxonomy`) — a pointer

> **Type**: pointer — no manifest, no code, no data
> **The taxonomy and its launcher tile**: `Softapps/DATATYPE/DATATYPE.soundfx.UCS`
> **Remote**: `https://github.com/LikeDotAudio/APK.softapp.DATABASE.UCS-Taxonomy.git`

---

## Where it went (2026-10-30)

This folder used to carry a `display.json` ("UCS Category Taxonomy", Scanalyzer › Taxonomy)
that opened this folder, which held only docs — a second launcher tile for data that
`DATATYPE.soundfx.UCS` already described with its own manifest. The two tiles were collapsed
into one at the data (the HARDWARE.BareMetal precedent: the source generates its tile):

- **The tile** is now `Softapps/DATATYPE/DATATYPE.soundfx.UCS/display.json` — same id
  `UCS_Taxonomy`, same name and place (Scanalyzer › Taxonomy) — and it opens that repo's
  `index.html`, a read-only browser over `categories/*.json` that counts what it reads.
- **The data**: `categories/*.json` (UCS v8.2.1 + the 8.2.APK instrument extension), the
  vocabulary `signature_vocabulary.json`, the validator and calibrators — all in
  `DATATYPE.soundfx.UCS`, compiled into the sample analyzer by `PROCESSOR.SampleAnalyzer/build.rs`.
- **The spec**: `DATATYPE.soundfx.UCS/Documentation/🧩Manual and Artifacts/ucs_signature_spec.md`.

The last `display.json` is in this repository's history (the commit before the one that
removed it). The repository is kept, not deleted. The Scanalyzer's `02_DATABASES/DATABASE.UCS-Taxonomy` symlink
was removed on 2026-10-30 (SCANALYZER.Like.audio).

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## Manual, contracts, character, ideas

- [Manual](Documentation/🧩Manual%20and%20Artifacts/MANUAL.md) (Simplified Technical English)
- [Contracts](Documentation/🤝Standards%20and%20Protocols/CONTRACTS.md)
- [Character](Documentation/🏛Philosophy/CHARACTER.md)
- [Development ideas](Documentation/💡Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)
