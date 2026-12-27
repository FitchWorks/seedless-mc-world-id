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

---

## Completed audits

### Bobby (`Johni0702/bobby`, slice 2a)

Checked `FakeChunkManager.java`, `BobbyConfig.java`, `Worlds.java`, `ChunkSerializer.java`, `UpgradeCommand.java`, and issues `#475`, `#262`, and `#469`.

1. **Folder layout:** `.bobby/<server>/0/<namespace>/<path>/`. On 26.4, `FakeChunkManager` literally hardcodes `"0"` with the comment `used to be seed hash, but that's no longer sent to the client`. The `dynamic-multi-world` setting defaults to `false`; when turned on, `Worlds.java` stores `worlds.meta` and numbered sub-folders (`0/`, `1/`, `2/`, ...) inside that `0/<namespace>/<path>/` directory.
2. **Signals used:** None by default on 26.4 (everything lands in `0/`). With `dynamic-multi-world = true`, `ChunkSerializer.fingerprint` builds a 1-bit opaque/non-opaque mask across the whole chunk and hashes it with 64-bit FarmHash on background `Util.ioPool()` workers (`bobby-loading` reads, `bobby-saving` and `bobby-meta-saving` write). It includes a smart low-entropy guard: if every `16×16×1` horizontal slice in the chunk is either completely full or completely empty (flat worlds, void air), it returns `1` so those chunks are ignored as match evidence.
3. **What breaks (adversarial findings):**
   * Because `dynamic-multi-world` defaults to `false`, 26.4 proxies silently mix all backends into `/0/`.
   * Even with `dynamic-multi-world = true`, `Worlds` only scans inside `/0/<ns>/<path>/` and never checks sibling pre-26.4 `<old-seed-hash>/` folders, and `/bobby upgrade` only upgrades `/0/`, stranding months-old caches (`#475`).
   * Hashing the entire chunk as an exact bitset means placing or breaking a single block anywhere in a chunk turns it into a full chunk mismatch. In `Worlds.java`, mismatches carry a 2× penalty (`matching - mismatching * 2 > 10`), so returning to a heavily edited base can fail to match until you walk into unedited chunks.
   * Joining always starts a brand-new empty sub-world first, so you have to walk around before cached distant terrain merges back in and renders.
   * Region cleanup (`deleteUnusedRegionsAfterDays = -1`) is disabled by default, so hopping through lots of lobbies grows numbered folders without bound.
   * Two backends sharing the same seed (such as a creative test copy of a survival world, `#262`) merge into one folder because their unedited chunks produce identical hashes — which is why `#262` asked for `MapModCompanion` (`worldinfo:world_id`).
4. **Notable issues:** `#475` (26.4 `/0/` cache orphaning), `#262` (creative + survival proxy sharing a seed, requesting `worldinfo:world_id`), and `#469` (worker-thread crash inside `ChunkSerializer.fingerprint` on missing palette entries).
5. **Threading and merging:** Bobby already proves background world merging works cleanly — `Worlds.java` tracks `knownRegions`, runs a queued state machine (`BlockedByOtherMerge` → `Copying` → `Syncing` → `WriteTargetMeta` → `DeleteSourceStorage`), and never blocks the render thread.
6. **Takeaways for our design:** Steal the low-entropy guard (skip uniform horizontal slices so flat/void chunks never count as evidence) and background merge queue, and avoid two traps Bobby hit: don't use fragile whole-chunk exact equality, and don't start an empty folder on every join before probing existing folders.

### Horizon (`horizon-rust/horizon`, slice 2b)

Checked `crates/horizon-client-render/src/server_terrain.rs`, `crates/horizon-client/src/game/world/world_update.rs`, `crates/horizon-client-render/src/lod.rs` (`summarize`, `summarize_sections`, `state_kinds`), `crates/horizon-client-render/src/lod/bake.rs`, `crates/horizon-client/src/net.rs`, PR `#27674`, and `crates/horizon-mod-vocab/src/hooks/`.

1. **Folder layout:** `server-terrain/<address>/<hashed_seed>/<namespace>/<level>/` (`r.X.Z.mca` Anvil files), plus read-only fallback into `.bobby/<address>/<hashed_seed>/...`. On 26.4 or ViaVersion proxies (`biome_seed() == None`), every backend maps to `.../0/...` with `validate_cache = true`.
2. **Signals and threading:** Chunks are summarized off the main thread (`lod.observe` → far-terrain worker `lod::summarize`). `ServerTerrain::store` runs `compare_columns` on background sampler workers using 4 overlapping chunks (64 columns, surface height ±4, top block state, biome; ≥3 mismatching chunks triggers `invalidate_cache()`). Inside `lod.rs`, `summarize_sections` keeps bedrock (`BlockStateId` distinct from deepslate) as its own bottom `Span`, so bedrock heights are already stored in `Column::spans` for free — no extra chunk scan needed, though flat/void/End chunks still need a low-entropy guard like Bobby's.
3. **What breaks (adversarial findings):**
   * When overlapping coordinates mismatch (hub and survival both visiting `0, 0`), `invalidate_cache()` calls `remove_dir_all`, deleting the previous world's entire folder and disabling caching for the visit. When coordinates never overlap, `validation_pending` stays stuck `true` and buffers chunks in memory without writing them to disk.
   * Same-dimension `Respawn` switches (`world_update.rs:232–241`) only reset `lod_cache_validated` when `r.level != *level`, missing Multiverse or proxy hops between two `minecraft:overworld` worlds.
   * Important correction from earlier notes: PR `#27674` (`lodDiskCacheMiB`, default 512 MiB) only limits `horizon_lod/` (`lod::bake::LodBake`, singleplayer and server generator bakes). `server-terrain/` currently has no disk-size cap or eviction at all, so keeping multiple world folders per server will need its own size/churn budget.
   * Integration points are already clean: `net.rs` (`2566–2640`) routes engine custom payloads (`minecraft:brand`, `lod_net`) in bundle-preserving packet order, so listening for `worldinfo:world_id` fits cleanly; `horizon-mod-vocab` already defines `client_level_load`, `client_level_unload`, `client_player_logging_in`, `client_player_clone`, and `waypoint_minimap_markers`.
4. **Notable issues:** `horizon-rust/horizon#28785` (this proposal), `#27444` (far-terrain tracker), `#18554` (non-Horizon server `HORIZON_FAR_PACK` spikes/bands).
5. **Threading and merging:** `ServerTerrain` already shares `Arc<Self>` behind a mutex on background sampler threads with an in-memory region presence array (`present: [bool; 1024]`), so checking multiple candidate folders for non-overlapping chunks is a few nanosecond bitmap lookups before touching disk.
6. **Takeaways for our design:** Horizon doesn't need to borrow Bobby's heavy full-chunk bitset — it already has column spans (including bedrock) on worker threads and fast region bitmaps. The two must-fixes are replacing `remove_dir_all` with separate folders + churn-safe eviction (since `#27674` doesn't cover `server-terrain/`) and re-arming checks on every `Respawn`.

### Distant Horizons (slice 2c — ecosystem research; source slice pending for `#1385`)

1. **Folder layout:** `Distant_Horizons_server_data/<serverFolder>/<dim>[@hashedSeed]/DistantHorizons.sqlite`. Yes, it exposes a `serverFolderNameMode` setting (`NAME_ONLY` by default, plus IP/port variants), which confuses players.
2. **Signals used:** `serverFolderNameMode` + pre-26.4 hashed seed, or an explicit server-sent `serverKey` / `levelKeyPrefix` (+ auto-generated `serverId` to prevent collisions between two servers picking `serverKey = "smp"`). DH previously shipped a client-side **Multiverse Similarity percent** terrain matcher, then removed it in DH 2.3.0 because similarity matching produced confusing false splits and merges.
3. **What breaks:**
   * `NAME_ONLY` default merges unrelated servers if the player leaves the default `"Minecraft Server"` display name, rendering distant mountains from Server A inside Server B (GitLab `#1202`).
   * Renaming a server entry in the multiplayer list (e.g., `"SMP 26.3"` → `"SMP 26.4"`) silently orphans gigabytes of SQLite LODs.
   * Turning on `serverKey` later on an established server strands existing client-side caches until players manually rename folders.
   * 26.4's removal of the hashed seed re-opens proxy/multiverse collisions on servers without DH server support.
4. **Notable issues:** GitLab `#1202` (cross-server LOD bleed under `NAME_ONLY`), `#1385` (pending direct repo/issue inspection).
5. **Threading and merging:** Uses per-world SQLite databases (`DistantHorizons.sqlite`). Rebinding an existing SQLite path via an alias manifest is far safer and faster than copying multi-gigabyte SQLite files on disk.
6. **Takeaways for our design:** Never default to player-editable server display names, and decouple SQLite database paths from external IDs so turning on `serverKey` or upgrading to 26.4 never orphans existing databases.

### Voxy (slice 2d — ecosystem research; source slice pending for threading internals)

1. **Folder layout:** `.voxy/saves/<server_address>/<world_hash>/storage/` (RocksDB databases). No manual folder-naming mode required, scoped by server address string.
2. **Signals used:** Server address + dimension + pre-26.4 hashed seed. In response to 26.4, community PR `#779` (`valkdzx:multiplayer-world-fingerprint`) introduces terrain fingerprinting.
3. **What breaks:**
   * Switching proxy backends without a server ID renders ghost LODs from the previous world (`MCRcortex/voxy#188`).
   * Temporary worlds (minigames, resource worlds, event lobbies) accumulate permanently in `.voxy/saves` with no in-game cleanup screen (`MCRcortex/voxy#331`).
   * Manual folder recovery is fragile: copying or merging RocksDB files (`MANIFEST` + `.sst`) by hand frequently causes freezes or corruption (`MCRcortex/voxy#324`), prompting standalone community recovery tools like `peakaru/give-my-map-back`.
4. **Notable issues:** `MCRcortex/voxy#188` (proxy ghost LODs), `#331` (unbounded lobby clutter / no cleanup UI), `#324` (RocksDB corruption on manual merge), PR `#779` (26.4 world fingerprinting).
5. **Threading and merging:** RocksDB storage is sensitive to manual file manipulation; background merging or alias-manifest rebinding must happen strictly through the DB engine or opaque UUID folders rather than raw file copies.
6. **Takeaways for our design:** Add two-tier SLRU eviction (Probation vs. Protected) so lobby churn never fills disk or evicts established survival worlds, and provide a simple cache-management UI with pinning.

---

## Minimap, waypoint, schematic, and bridge tools (tracked in #10)

### Xaero's Minimap and World Map

1. **Folder layout:** `xaero/world-map/Multiplayer_<address>/<dim>/mw$<id>/` and matching `xaero/minimap/...` folders. Players can toggle between Single, World Spawn, and Server Level ID modes.
2. **Signals used:** Defaults to **Single** mode (one map per address + dimension); optional **World Spawn** mode (`set_default_spawn_position` packet, disabled by default since 2021); or server-sent IDs on `xaeroworldmap:main` / `xaerominimap:main`.
3. **What breaks:** Whenever a server moves spawn, runs a lobby-spawn randomizer, or changes plugins, `World Spawn` mode generates a fresh `mw$` folder. Installing `MapModCompanion` or `XaerosMapPlugin` later also creates a new ID that splits the map until manually re-linked.
4. **Real player complaints:** "My map/waypoints vanished!" panic, forcing players to open the Waypoints menu (`U`), hunt through the top-right sub-world dropdown, click `Make sub-world auto`, or manually merge waypoint files and rename the largest `mw$` folder on disk.
5. **Threading and merging:** Waypoints are lightweight text/config files; map tiles are region-based. Merging is technically easy, but **auto-merging waypoints silently is dangerous** because false merges pollute the HUD and mix user edits.
6. **Takeaways for our design:** User-authored data needs conservative matching + a non-destructive 1-click prompt (*"Unrecognized world — link to 'Survival' or start a new set?"*) rather than silent auto-merging.

### JourneyMap

1. **Folder layout:** `.minecraft/journeymap/data/mp/<server_name_or_worldID>/<DIM>/`. Uses server display name unless a server ID is received.
2. **Signals used:** Server display name by default, or `worldinfo:world_id` when supported by the server/proxy.
3. **What breaks:** Enabling `World ID` on an active server effectively resets all clients' visible maps (JourneyMap's own docs warn admins about this). In modded servers, deleting/updating `config/JourneyMapServer` regenerates a random UUID and splits everyone's maps (`GTNewHorizons#4770`). Switching between two Velocity backends in the same dimension fails to trigger a fresh `worldinfo:world_id` request (`TeamJM/journeymap#783`).
4. **Real player complaints:** Orphaned maps after server config updates or proxy plugin installs; blank maps after same-dimension Velocity hops.
5. **Threading and merging:** Stores PNG tiles and JSON waypoints per world folder.
6. **Takeaways for our design:** Server plugins must proactively *push* `worldinfo:world_id` on every backend switch, and clients must offer a one-time adoption prompt when a server starts sending an ID for an already-cached address.

### VoxelMap

1. **Folder layout:** `voxelmap/cache/<server_address>/<world_name>/<dimension>/`.
2. **Signals used:** Originator of `worldinfo:world_id` (legacy `world_id`); falls back to a manual Multiworld UI prompt when no plugin responds.
3. **What breaks:** The **Multiworld naming trap** — players who play for weeks without naming a world and later name it (e.g., `"Survival"`) in the Multiworld menu find their entire cached map gone because VoxelMap switches from the default unnamed folder to the new named subfolder without migrating tiles.
4. **Real player complaints:** Losing weeks of map exploration simply by giving a world a name in the UI.
5. **Threading and merging:** Tile cache + waypoint list; renaming a world should update a display label in a manifest, never change the underlying storage directory.
6. **Takeaways for our design:** Decouple display names from storage paths.

### FTB Chunks (server-synced contrast)

1. **Folder layout:** `local/ftbchunks/data/<server_world_UUID>/`.
2. **Signals used:** Persistent world UUID synced directly from the server-side FTB Chunks mod.
3. **What breaks:** Almost nothing on modded servers where it is installed. Its sole limitation is structural: it cannot help pure client-side mods joining vanilla, Paper, or Velocity networks without server mods.
4. **Real player complaints:** Minimal regarding world separation — it is the reliability gold standard when server control is available.
5. **Threading and merging:** Not needed; server owns the authoritative UUID.
6. **Takeaways for our design:** Confirms that an authoritative server ID is always Tier 1 when available, and client-side terrain fingerprinting should act as a seamless Tier 2 fallback.

### Litematica and MiniHUD (MaLiLib)

1. **Folder layout:** `config/<mod>/<mod>_<server_address>_dim_<dimension>.json`.
2. **Signals used:** Server address + dimension ID only. Server companion `Servux` adds structure bounding boxes and pasting, not multi-world IDs (and hits Velocity plugin-message size limits, e.g., `maruohon/servux#20`).
3. **What breaks:** On any Velocity/BungeeCord proxy or Multiverse server with multiple Overworlds, schematic placements from Creative appear floating inside Survival and the Lobby.
4. **Real player complaints:** Cross-world schematic bleed; players resort to connecting via fake DNS aliases (`creative.example.com` vs. `survival.example.com`) just to force distinct config filenames.
5. **Threading and merging:** Small JSON config files loaded on world join; never auto-merge schematic placements across worlds.
6. **Takeaways for our design:** Even non-map client mods benefit immediately from a tiny shared Jar-in-Jar world-identity library that exposes `worldinfo:world_id` + terrain-fingerprint world IDs.

### Bridge plugins (`MapModCompanion`, `WorldNamePacket`, `XaeroMultiWorld`, `Server Id Packet`)

1. **Adoption:** Tiny compared to client-mod downloads (`MapModCompanion` ~16K total across Modrinth/Spigot/Hangar; `XaeroMultiWorld`, `XaerosMapPlugin`, and `Server Id Packet` are each in the ~100-download range).
2. **Signals sent:** Primarily `worldinfo:world_id` and/or `xaeroworldmap:main` + `xaerominimap:main`.
3. **What breaks / admin friction:**
   * **The "wiped maps" warning:** Plugins warn admins to install only on a fresh server so existing players don't lose visible maps, killing adoption on established servers.
   * **Proxy + backend double-install:** `MapModCompanion` requires installation and separate configs (`config.yml` vs. `config.toml`) on both proxy and every backend, plus PacketEvents on Folia.
   * **Channel limits & defaults:** Modded clients hit `Invalid payload REGISTER!` kicks without `-Dpaper.disableChannelLimit=true`; default `level-name=world` across backends causes collisions unless admins rename every world.
4. **Takeaways for our design:** Do **not** invent a brand-new competing server channel. Reuse `worldinfo:world_id` on the client so every existing bridge plugin works out of the box, and pair it with zero-loss client-side adoption + terrain fingerprinting so servers aren't forced to install plugins.
