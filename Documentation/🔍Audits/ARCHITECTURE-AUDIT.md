# 🔍 Architecture audit — DATABASE.UCS-Taxonomy (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A launcher manifest that points at the UCS v8.2.1 taxonomy — it owns no data. Tracked: `README.md`, `display.json` and the wiki (13 files). Sampled: all of it, plus the folder it points at (`Softapps/DATATYPE/DATATYPE.soundfx.UCS`) and the Scanalyzer symlink that points back here.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| WEB.OsApi `walk_project()` / `place_app()` | reads [display.json](../../display.json) | Conformist to the softapp manifest shape |
| `Softapps/DATATYPE/DATATYPE.soundfx.UCS` | prose pointer only (README); no link, import or entry | Customer of that repo's data (by description) |
| `SCANALYZER.Like.audio/02_DATABASES/DATABASE.UCS-Taxonomy` | filesystem symlink in the Scanalyzer repo → `../../../DATABASE/DATABASE.UCS-Taxonomy` | Supplier (consumer holds a raw path into this repo) |
| `APK.audio/Gui/Display/UCS_Taxonomy` | declared `topic` in `display.json`; nothing publishes or reads it | none (dead declaration) |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 2 | No code and no manifest; the Scanalyzer still symlinks into this pointer folder (its change; handoff filed). |
| Boundary Integrity | 3 | Nothing to wrap. |
| Duplication Control | 3 | One tile for the dataset, at the data (delivered). |
| Testing & Contracts | 3 | No restated fact left to test; the data repo's page and validator count from the data (delivered). |
| Change management | 3 | README says where everything went and that history keeps the old manifest (delivered). |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — data lives once.** README and [ARCHITECTURE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md) are explicit that the categories, validator and calibration live only in `DATATYPE.soundfx.UCS` and are compiled in by `PROCESSOR.SampleAnalyzer/build.rs`.
2. **Inbound symlink.** `SCANALYZER.Like.audio/02_DATABASES/DATABASE.UCS-Taxonomy` still lands on this pointer folder; retargeting it at `DATATYPE.soundfx.UCS` belongs to SCANALYZER.Like.audio (handoff filed).

Delivered items were removed from this page; see [🌍Publishing/DELIVERY.md](../%F0%9F%8C%8DPublishing/DELIVERY.md#delivered-from-the-2026-10-30-audit).
