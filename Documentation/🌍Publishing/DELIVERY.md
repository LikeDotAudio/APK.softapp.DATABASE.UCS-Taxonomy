# Delivery — DATABASE.UCS-Taxonomy

## Build and test
Nothing to build. The only check is `.apk.scripts/smoke.py` (HEAD on origin) — [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md). No CI workflow.

## Where it lands
- **The manifest** rides with the Softapps tree: into WEB.Frontend-Assets and Storage-Portal on a node (`up-stack.sh WEB.Frontend-Assets`, `up-stack.sh DATABASE.server.SQL` after an edit), and to `https://apk.audio/APK:Softapps/DATABASE/DATABASE.UCS-Taxonomy/` through the root repo's `ci.yml` FTPS deploy after a submodule bump.
- **The taxonomy it names** ships with `DATATYPE.soundfx.UCS` and is compiled into the sample analyzer by its `build.rs` — that repo's delivery, not this one's.

## Not automated
The submodule bump into the APK.audio root; node image rebuilds.

Repository: `https://github.com/LikeDotAudio/APK.softapp.DATABASE.UCS-Taxonomy.git`
