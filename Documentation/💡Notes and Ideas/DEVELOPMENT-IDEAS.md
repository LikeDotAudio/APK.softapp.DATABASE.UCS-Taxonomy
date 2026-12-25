# DATABASE.UCS-Taxonomy development ideas

Roadmap items live only in the APK.audio root `roadmap.htm`.

- **The data repository owns everything.** Categories, validator, calibrators and tile live in `DATATYPE.soundfx.UCS`.
- **One taxonomy, many consumers.** The analyzer compiles the categories in; the Scanalyzer groups samples by category and subcategory.
- **Local extensions stay labelled.** The data is UCS v8.2.1 plus an APK instrument extension, so the standard part and the added part can be told apart.
