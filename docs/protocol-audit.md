# Protocol and proxy world-switch audit

Working notes for Phase 1 research. The goal is to document what servers and proxies already send today so we don't invent a new channel where an existing one already works.

## Channels to document

### `worldinfo:world_id` (VoxelMap, JourneyMap, MapModCompanion, WorldNamePacket)
* **Ecosystem role:** The closest thing to an open cross-mod standard (legacy pre-1.13 channel name: `world_id`). Supported by VoxelMap and JourneyMap on the client, and emitted by `MapModCompanion` (~16K total downloads), `WorldNamePacket` (Fabric/Spigot), and `Server Id Packet` (Velocity).
* **Request / response behavior:** Clients like VoxelMap and JourneyMap traditionally send a request on join, while modern proxy/Bukkit plugins proactively push the world ID because Velocity backend hops often do not trigger a new client request.
* **Wire layout & variants *(to verify in Phase 1 packet capture)*:**
  * Document exact client-to-server request bytes vs. server-to-client response framing (leading packet-ID / length byte + UTF-8 string vs. binary UUID variants used by JourneyMap vs. VoxelMap).
* **What breaks in real play:**
  * Default `level-name=world` across multiple proxy backends causes instant ID collisions unless admins reconfigure every backend (`WorldNamePacket` warning).
  * Bukkit/Spigot lacks a clean event for when a client finishes `minecraft:register`, forcing plugins like `MapModCompanion` to repeatedly push packets during a post-join window.

### `xaeroworldmap:main` and `xaerominimap:main` (XaeroMultiWorld, MapModCompanion)
* **Ecosystem role:** Used natively when Xaero's mods are installed on a modded server, and mimicked on Paper/Spigot/Velocity by `MapModCompanion`, `XaeroMultiWorld` (hashes canonical world path + port), and `XaerosMapPlugin` (supports Velocity-only deployment).
* **Server level IDs *(to verify in Phase 1 packet capture)*:**
  * Document the exact packet discriminator and integer/level-ID payload sent on `xaeroworldmap:main` and `xaerominimap:main`.
* **What breaks in real play:**
  * Third-party Paper/Velocity plugins have very small install bases (<200 downloads for standalone Xaero plugins).
  * Installing a server-side Xaero ID plugin on an already-active server splits existing players' maps until they manually re-link the new ID in the World Map UI.

### `distant_horizons:world_control`
* **Ecosystem role:** Used by Distant Horizons dedicated server support (and DH server-support plugins) to send `serverKey`, `levelKeyPrefix`, and an auto-generated `serverId` (which prevents two unrelated servers that both pick `serverKey = "smp"` from colliding).
* **Wire layout *(to verify in Phase 1 packet capture)*:**
  * Document how `serverKey`, `levelKeyPrefix`, and `serverId` are framed inside `distant_horizons:world_control` (and whether they arrive during Configuration or Play phase).
* **What breaks in real play:**
  * Limited to servers explicitly running DH server support; unavailable on vanilla or standard Paper/Velocity networks.
  * Enabling `serverKey` later on an established server orphans existing client-side SQLite caches unless the client migrates them.

### `horizon:lod`
* **Ecosystem role:** Dedicated server channel for Horizon LOD syncing.
* **Offer packet *(to fill in from existing Horizon audit / capture)*:**
  * Document what Horizon dedicated servers currently send in the offer packet and whether it includes a stable world/level identifier suitable for cache separation.

---

## World-switch packet sequences to map

### Velocity (modern and legacy forwarding) and BungeeCord backend hops
* **Observed behavior:** Switching between two backend servers that share the same dimension ID (e.g., Lobby `minecraft:overworld` → Survival `minecraft:overworld`) leaves the vanilla dimension registry ID unchanged.
* **What breaks in real play:**
  * On Velocity, `minecraft:register` handshakes often only complete cleanly on the initial server join. As documented in `TeamJM/journeymap#783`, same-dimension backend hops can leave the client unaware of the switch, so client-initiated `worldinfo:world_id` queries never fire unless the server pushes the ID.
  * Modded clients registering many plugin channels routinely get kicked by Spigot/Paper backends with `Invalid payload REGISTER!`, requiring `-Dpaper.disableChannelLimit=true`.
  * Plugins like `MapModCompanion` require double-installation and separate configs (`config.yml` vs. `config.toml`) on both the proxy and every backend.
* **To map:** Exact Configuration-phase vs. Play-phase packet order on Velocity modern forwarding, Velocity legacy forwarding, and BungeeCord.

### Paper, Purpur, and Folia with Multiverse (same-dimension switches)
* **Observed behavior:** Teleporting between two Overworld-type Multiverse worlds (`world` → `resource_world`) happens inside a single backend server over a single `Respawn` packet with the same `minecraft:overworld` dimension name and no proxy reconnect.
* **What breaks in real play:**
  * Without the pre-26.4 hashed seed in `PlayerSpawnInfo`, the client receives zero vanilla signal that the world changed.
  * Folia introduces extra plugin dependencies (e.g., PacketEvents) for world-ID companion plugins.
* **To map:** Exact `Respawn` packet fields (dimension, `keepData` flags, spawn position) sent by Paper/Purpur/Folia during a same-dimension Multiverse teleport.

### Server-side ViaVersion fronting 1.21.x or 26.3 backends for a 26.4 client
* **Observed behavior:** Minecraft 26.4 removed the 64-bit hashed biome seed from `PlayerSpawnInfo` (login and respawn packets). Server-side ViaVersion strips the hashed seed when translating 1.21.x–26.3 backends for 26.4 clients.
* **What breaks in real play:**
  * Third-party plugin channels can silently drop or desync across mixed client/server versions (pre-1.13 `world_id` vs. 1.13+ `worldinfo:world_id`, or 1.20.2+ Configuration-phase handshakes).
* **To map:** Whether ViaVersion forwards `worldinfo:world_id`, `xaeroworldmap:main`, and `distant_horizons:world_control` untouched in both Play and Configuration phases.

### Server-initiated transfers (`ClientboundTransferPacket`)
* **Observed behavior:** Minecraft 26.4 introduced handshake Connection Properties (`play.example.com?key=value` and server-transfer properties), but those flow *client-to-server* so backends know where a player transferred from—they do not give the client a server-generated world ID.
* **To map:** Whether `ClientboundTransferPacket` changes the effective `host:port` cache key (e.g., transferring to a different port or subdomain) and how cookies/connection properties behave across transfers.

---

## Open discoveries

* **The "wiped maps" adoption barrier:** Almost every world-ID plugin (`MapModCompanion`, `XaerosMapPlugin`, JourneyMap docs) warns admins to install only on a fresh server because enabling a world ID on an established server makes existing players' maps appear wiped. Any new client-side solution must adopt late-enabled server IDs without orphaning existing caches.
* **No emerging 26.4 cross-loader standard:** As of late December 2026, there is no shared RFC across Fabric, NeoForge, Paper, or Velocity to replace the removed hashed seed. Standardizing client listeners on `worldinfo:world_id` (plus a tiny Jar-in-Jar terrain-fingerprinting fallback) is the fastest path to universal compatibility.
* *(Add live proxy/server capture surprises here as Phase 1 testing progresses.)*
