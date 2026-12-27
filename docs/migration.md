# Keeping old caches alive (migration and adoption)

Notes on making sure players don't lose months of cached terrain or maps when:

- upgrading from pre-26.4 (where folders used a non-zero hashed seed) to 26.4
- a server owner later enables a server-side world key (like Distant Horizons `serverKey` or `worldinfo:world_id`) after players already built up client-only caches
- two legacy folders both partially overlap a new connection and we need a safe fallback without deleting either one

The main rule: never delete an existing cache just because a new server key arrived or a match is uncertain. Prefer aliasing or adopting the existing folder in place rather than copying gigabytes of SQLite or region files.

---

## Core pattern: Alias in place instead of renaming or copying

Most cache-loss bugs happen because mods use a live external identifier—a hashed seed, a server display name, or `worldinfo:world_id`—as the actual directory name on disk. Instead, decouple the on-disk storage path from the identifiers that point to it:

1. **Opaque storage paths:** Keep existing legacy folders exactly where they are, and create any brand-new caches under a random local UUID (for example, `worlds/7f3a9c.../`).
2. **Lightweight alias manifest (`index.json` or a small SQLite table):** Map all known identifiers for a server + dimension to the underlying storage path:
   ```json
   {
     "local_uuid": "7f3a9c12-...",
     "storage_path": "legacy/play.example.com/6084268112268630468/minecraft/overworld",
     "server_addresses": ["play.example.com:25565"],
     "dimension": "minecraft:overworld",
     "authoritative_ids": ["worldinfo:world_id=smp_main"],
     "legacy_hashed_seeds": [6084268112268630468],
     "tier": "protected",
     "fingerprint_index": "fingerprints/7f3a9c12.bin"
   }
   ```
3. **Never destructive on mismatch:** Replacing `remove_dir_all` (or silently overwriting a `/0/` folder) with a provisional staging slot guarantees that a bad guess or a proxy hiccup never wipes months of terrain or maps.

---

## Scenario 1: Upgrading from pre-26.4 to 26.4

In pre-26.4 versions, mods like Bobby, Horizon, Voxy, and Distant Horizons stored caches under `<server>/<hashed_seed>/...`. In 26.4 (and behind ViaVersion proxies), the hashed seed is gone, so naive clients fall back to `/0/` and strand the old folders.

### Zero-copy upgrade flow
1. **Passive discovery on first 26.4 launch:** Scan existing `<server>/<non-zero-hashed-seed>/<dimension>/` directories and register them in `index.json` as **unverified legacy candidates** for that normalized server address (`host:port`) and dimension. Do not move or copy any SQLite, RocksDB, or Anvil files.
2. **Probe before creating a new folder:** When the player joins that server on 26.4, wait for an initial batch of chunks (e.g., 16–32 non-empty, above-entropy-floor chunks) and compute a low-churn terrain signature:
   * Coarse 26.4 biome grid
   * Deep solid-vs-air rock geometry (collapsing stone, deepslate, tuff, and ores into one `"solid rock"` class so Paper Anti-Xray Mode 2 is invisible)
   * Natural heightmap contour (binned to ±2 blocks to tolerate light terraforming)
3. **Bind in place:** Compare incoming chunks against overlapping `(chunkX, chunkZ)` coordinates inside the legacy candidates. On a clear match, attach the new 26.4 fingerprint to the existing `storage_path` in `index.json` and resume reading and writing directly to that folder.

### What breaks in real play
* **Logging in at disjoint coordinates:** If a player upgrades to 26.4 while standing at `(12,000, -8,000)` and their pre-26.4 cache only covers `(0, 0)` to `(2,000, 2,000)`, zero chunks overlap. Do **not** permanently fork a new world on join—write incoming chunks to a **provisional staging buffer** and **transitively merge** it into the legacy cache as soon as the player travels, `/home`s, or portals back into overlapping territory.
* **Heavily edited bases:** Exact whole-chunk hashing (like Bobby's bitset) fails if the player renovated their base between 26.3 and 26.4. Weight biomes, deep rock/bedrock spans, and unmodified outer chunks in render distance, and tolerate ~25–35% chunk-level edits before rejecting a match.

---

## Scenario 2: A server later enables `serverKey` or `worldinfo:world_id`

Today, almost every world-ID plugin (`MapModCompanion`, `XaerosMapPlugin`, JourneyMap docs) warns server admins *not* to install it on an active server because clients will switch to a new folder name and appear to lose all existing maps and LODs.

### Zero-loss adoption flow
1. The client receives a previously unseen authoritative ID (e.g., `worldinfo:world_id=survival` or Distant Horizons' `serverKey=smp`) on a known `server_address` + `dimension`.
2. Before creating a blank cache, the client checks whether any existing **unlinked** cache for that `server_address` + `dimension` matches the incoming terrain.
3. **For distant-terrain / LOD caches (Horizon, Bobby, DH, Voxy):** Automatically append the new server key to that existing cache's `authoritative_ids` list in `index.json` and keep using the existing folder in place.
4. **For user-authored data (waypoints, minimaps, Litematica placements):** Never silently auto-merge. Show a one-time, non-destructive prompt: *"This server now sends a world ID (`survival`). Link it to your existing map for `play.example.com`, or start a new one?"*

### What breaks in real play
* **Default `level-name=world` collisions:** If an admin installs a plugin without changing `level-name` across proxy backends, two different worlds may both send `"world"`. Keep checking terrain sanity even when an authoritative ID is present; if a newly loaded area sharply contradicts the bound cache across many high-entropy chunks, surface a warning or fall back to a staging slot instead of overwriting the cache.

---

## Scenario 3: Two legacy folders both partially overlap a new connection

This happens in real play when:
* Two realms share the same pasted spawn schematic (e.g., `SMP-1` and `SMP-2` both use the same `(0, 0)` hub).
* A Creative test server and a Survival server share the same world seed.
* A player previously had a split cache (e.g., from a spawn change or server rename) so two folders both contain valid chunks from the same world.

### Safe fallback without deleting either folder
1. **Require a clear margin, not just a threshold:** Do not bind to a candidate just because it passes a minimum match score. If Candidate A and Candidate B both match within a narrow margin (or both match inside a shared spawn schematic), treat the match as **ambiguous**.
2. **Route writes to a provisional staging cache:** Leave both legacy folders untouched (read-only or unmounted) and buffer new chunks in a temporary staging slot.
3. **Resolve lazily as the player moves:**
   * **Shared spawn schematic:** As the player walks outside the spawn radius into natural terrain, one candidate will continue matching while the other diverges. Once the margin is clear, bind to the winner and merge the staging buffer into it.
   * **Same-seed Creative vs. Survival:** Use player gamemode (`Creative` vs. `Survival`) as a soft tie-breaker and watch for divergent built chunks; expose a 1-click **"Split into new world"** or **"Link to existing cache"** action in the UI so the player can resolve genuine ties without touching files on disk.
   * **Low-entropy / void hubs:** If every loaded chunk falls below the entropy floor (flat bedrock, void air, uniform biome), never use those chunks to merge or delete any legacy folder—keep them isolated in a tiny Probation-tier bucket that evicts harmlessly.
