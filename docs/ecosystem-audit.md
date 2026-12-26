# Ecosystem storage, organization, and pain-point audit

Working notes for Phase 1. Before we settle on any design, we want to answer the same small set of questions for each major tool that stores per-world client data. Seeing where each one actually hurts players helps us find the simplest solution that fixes real problems without over-building.

## How we audit (and why)

To keep scans fast and cheap (especially when using AI agents on large repos), each repo is audited on its own in four steps:

1. Search the issue tracker first (`proxy`, `multiworld`, `seed`, `26.4`) to see real player complaints and config flags before opening source files.
2. Pull the file tree or use a shallow filterless clone so we only touch storage and folder-naming files and skip all rendering, meshing, and shader code.
3. Grep for exact anchor symbols (`dynamic-multi-world`, `serverFolderNameMode`, `fn summarize`, `CustomPayload`) and read small 60–120 line slices.
4. Read from an adversarial point of view — don't just ask "how does it work on a happy path?", ask "what breaks in real play?" (edited bases, flat/void hubs, lobby churn, creative copies sharing a seed, or assumptions about existing settings that turn out to be wrong).

## Questions to answer for every tool

1. How does it organize folders or databases per server and per world today, and does it make players pick folder-naming settings?
2. What signals does it use to tell two worlds behind the same proxy apart (hashed seed, spawn point, dimension name, server packet, or manual picking)?
3. What breaks today — both on 26.4 / ViaVersion proxies and on older versions (wiped caches, split waypoint lists you have to merge by hand, orphaned folders after renaming a server or turning on a server key)?
4. What real player complaints keep popping up in its issues, wiki, or Discord?
5. What chunk or world data does it already read (and on which thread), and can two local folders or databases be merged safely in the background?
6. What would the simplest improvement look like for this tool, and where do its needs differ from terrain caches (for example, losing or mixing user-made waypoints hurts more than mixing lobby terrain)?

## Completed audits

### Bobby (`Johni0702/bobby`, slice 2a)

Checked `FakeChunkManager.java`, `BobbyConfig.java`, `Worlds.java`, `ChunkSerializer.java`, `UpgradeCommand.java`, and issues `#475`, `#262`, and `#469`.

1. Folder layout: `.bobby/<server>/0/<namespace>/<path>/`. On 26.4, `FakeChunkManager` literally hardcodes `"0"` with the comment `used to be seed hash, but that's no longer sent to the client`. The `dynamic-multi-world` setting defaults to `false`; when turned on, `Worlds.java` stores `worlds.meta` and numbered sub-folders (`0/`, `1/`, `2/`, ...) inside that `0/<namespace>/<path>/` directory.
2. Signals used: none by default on 26.4 (everything lands in `0/`). With `dynamic-multi-world = true`, `ChunkSerializer.fingerprint` builds a 1-bit opaque/non-opaque mask across the whole chunk and hashes it with 64-bit FarmHash on background `Util.ioPool()` workers (`bobby-loading` reads, `bobby-saving` and `bobby-meta-saving` write). It includes a smart low-entropy guard: if every `16×16×1` horizontal slice in the chunk is either completely full or completely empty (flat worlds, void air), it returns `1` so those chunks are ignored as match evidence.
3. What breaks (adversarial findings):
   - Because `dynamic-multi-world` defaults to `false`, 26.4 proxies silently mix all backends into `/0/`.
   - Even with `dynamic-multi-world = true`, `Worlds` only scans inside `/0/<ns>/<path>/` and never checks sibling pre-26.4 `<old-seed-hash>/` folders, and `/bobby upgrade` only upgrades `/0/`, stranding months-old caches (`#475`).
   - Hashing the entire chunk as an exact bitset means placing or breaking a single block anywhere in a chunk turns it into a full chunk mismatch. In `Worlds.java`, mismatches carry a 2× penalty (`matching - mismatching * 2 > 10`), so returning to a heavily edited base can fail to match until you walk into unedited chunks.
   - Joining always starts a brand-new empty sub-world first, so you have to walk around before cached distant terrain merges back in and renders.
   - Region cleanup (`deleteUnusedRegionsAfterDays = -1`) is disabled by default, so hopping through lots of lobbies grows numbered folders without bound.
   - Two backends sharing the same seed (such as a creative test copy of a survival world, `#262`) merge into one folder because their unedited chunks produce identical hashes — which is why `#262` asked for `MapModCompanion` (`worldinfo:world_id`).
4. Notable issues: `#475` (26.4 `/0/` cache orphaning), `#262` (creative + survival proxy sharing a seed, requesting `worldinfo:world_id`), and `#469` (worker-thread crash inside `ChunkSerializer.fingerprint` on missing palette entries).
5. Threading and merging: Bobby already proves background world merging works cleanly — `Worlds.java` tracks `knownRegions`, runs a queued state machine (`BlockedByOtherMerge` → `Copying` → `Syncing` → `WriteTargetMeta` → `DeleteSourceStorage`), and never blocks the render thread.
6. Takeaways for our design: steal the low-entropy guard (skip uniform horizontal slices so flat/void chunks never count as evidence) and background merge queue, and avoid two traps Bobby hit: don't use fragile whole-chunk exact equality, and don't start an empty folder on every join before probing existing folders.

### Horizon (`horizon-rust/horizon`, slice 2b)

Checked `crates/horizon-client-render/src/server_terrain.rs`, `crates/horizon-client/src/game/world/world_update.rs`, `crates/horizon-client-render/src/lod.rs` (`summarize`, `summarize_sections`, `state_kinds`), `crates/horizon-client-render/src/lod/bake.rs`, `crates/horizon-client/src/net.rs`, PR `#27674`, and `crates/horizon-mod-vocab/src/hooks/`.

1. Folder layout: `server-terrain/<address>/<hashed_seed>/<namespace>/<level>/` (`r.X.Z.mca` Anvil files), plus read-only fallback into `.bobby/<address>/<hashed_seed>/...`. On 26.4 or ViaVersion proxies (`biome_seed() == None`), every backend maps to `.../0/...` with `validate_cache = true`.
2. Signals and threading: chunks are summarized off the main thread (`lod.observe` → far-terrain worker `lod::summarize`). `ServerTerrain::store` runs `compare_columns` on background sampler workers using 4 overlapping chunks (64 columns, surface height ±4, top block state, biome; ≥3 mismatching chunks triggers `invalidate_cache()`). Inside `lod.rs`, `summarize_sections` keeps bedrock (`BlockStateId` distinct from deepslate) as its own bottom `Span`, so bedrock heights are already stored in `Column::spans` for free — no extra chunk scan needed, though flat/void/End chunks still need a low-entropy guard like Bobby's.
3. What breaks (adversarial findings):
   - When overlapping coordinates mismatch (hub and survival both visiting `0, 0`), `invalidate_cache()` calls `remove_dir_all`, deleting the previous world's entire folder and disabling caching for the visit. When coordinates never overlap, `validation_pending` stays stuck `true` and buffers chunks in memory without writing them to disk.
   - Same-dimension `Respawn` switches (`world_update.rs:232–241`) only reset `lod_cache_validated` when `r.level != *level`, missing Multiverse or proxy hops between two `minecraft:overworld` worlds.
   - Important correction from earlier notes: PR `#27674` (`lodDiskCacheMiB`, default 512 MiB) only limits `horizon_lod/` (`lod::bake::LodBake`, singleplayer and server generator bakes). `server-terrain/` currently has no disk-size cap or eviction at all, so keeping multiple world folders per server will need its own size/churn budget.
   - Integration points are already clean: `net.rs` (`2566–2640`) routes engine custom payloads (`minecraft:brand`, `lod_net`) in bundle-preserving packet order, so listening for `worldinfo:world_id` fits cleanly; `horizon-mod-vocab` already defines `client_level_load`, `client_level_unload`, `client_player_logging_in`, `client_player_clone`, and `waypoint_minimap_markers`.
4. Notable issues: `horizon-rust/horizon#28785` (this proposal), `#27444` (far-terrain tracker), `#18554` (non-Horizon server `HORIZON_FAR_PACK` spikes/bands).
5. Threading and merging: `ServerTerrain` already shares `Arc<Self>` behind a mutex on background sampler threads with an in-memory region presence array (`present: [bool; 1024]`), so checking multiple candidate folders for non-overlapping chunks is a few nanosecond bitmap lookups before touching disk.
6. Takeaways for our design: Horizon doesn't need to borrow Bobby's heavy full-chunk bitset — it already has column spans (including bedrock) on worker threads and fast region bitmaps. The two must-fixes are replacing `remove_dir_all` with separate folders + churn-safe eviction (since `#27674` doesn't cover `server-terrain/`) and re-arming checks on every `Respawn`.

## Still to audit

### Distant terrain and chunk caches

- Distant Horizons (slice 2c: `Distant_Horizons_server_data`, `serverFolderNameMode`, `serverKey`, SQLite merging/rebinding, `work_items/1385`)
- Voxy (slice 2d: local storage keying, background threading, open proxy/26.4 issues)

### Minimap, waypoint, schematic, and bridge tools (tracked in #10)

- Xaero's Minimap and World Map (multi-world sub-lists, spawn detection, server level ID, manual merging)
- JourneyMap (per-server folders, `worldinfo:world_id`, multi-world switching)
- VoxelMap (origin of `worldinfo:world_id` and fallback behavior when no plugin is installed)
- FTB Chunks (good contrast: relies on server-side sync rather than guessing client-side)
- Litematica and MiniHUD (how per-world schematic placements and configs are separated on multiplayer servers and proxies)
- MapModCompanion, WorldNamePacket, and XaeroMultiWorld (how widely they're used and where server admins still run into friction setting them up)
