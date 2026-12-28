# Protocol and proxy world-switch audit

Working notes for Phase 1 research. The goal is to document what servers and proxies already send today so we don't invent a new channel where an existing one already works.

## Channels to document

### `worldinfo:world_id` (VoxelMap, JourneyMap, MapModCompanion, WorldNamePacket)
* **Ecosystem role:** The closest thing to an open cross-mod standard (legacy pre-1.13 channel name: `world_id`). Supported by VoxelMap and JourneyMap on the client, and emitted by `MapModCompanion` (~16K total downloads), `WorldNamePacket` (Fabric/Spigot), and `Server Id Packet` (Velocity).
* **Request / response behavior:** Clients like VoxelMap and JourneyMap traditionally send a request on join, while modern proxy/Bukkit plugins proactively push the world ID because Velocity backend hops often do not trigger a new client request.
* **Wire layout & variants (verified from source):**
  * Checked `turikhay/MapModCompanion` (`Channels.java`, `PrefixedId.java`, `PrefixedIdRequest.java`, `LevelIdHandler.java`) and `kosmolot-mods/worldnamepacket` (`WorldNamePacket.java`).
  * Modern request (JourneyMap 1.16.5+, VoxelMap Forge 1.16.4+, VoxelMap Fabric 1.19.3+): `0x00 0x2A 0x00` (one zero padding byte, magic byte `42`, trailing `0x00`). Response: `0x00 0x2A <1-byte length> <UTF-8 string>` (`MapModCompanion` sends a decimal integer string; `WorldNamePacket` sends the world name string).
  * Legacy VoxelMap Fabric (1.14.4–1.19.x) and LiteLoader (1.8.9–1.12.2): request is `0x00 0x00 0x00 0x2A`; response omits the leading zero (`0x2A <1-byte length> <UTF-8 string>`). Side note: `WorldNamePacket.java` compares `requestBytes.equals(...)` instead of `Arrays.equals`, so it always emits the leading `0x00`.
  * Legacy VoxelMap Forge (1.12.2–1.16.3): response omits the `0x2A` magic byte (`0x00 <1-byte length> <UTF-8 string>`).
  * Push vs query: `MapModCompanion`'s `LevelIdHandler` only replies to client queries (and disables itself if the `JourneyMap` server plugin is present), whereas `WorldNamePacket` pushes or replies on join and world change.
* **What breaks in real play:**
  * Default `level-name=world` across multiple proxy backends causes instant ID collisions unless admins reconfigure every backend (`WorldNamePacket` warning).
  * Bukkit/Spigot lacks a clean event for when a client finishes `minecraft:register`, forcing plugins like `MapModCompanion` to repeatedly push packets during a post-join window.

### `xaeroworldmap:main` and `xaerominimap:main` (XaeroMultiWorld, MapModCompanion)
* **Ecosystem role:** Used natively when Xaero's mods are installed on a modded server, and mimicked on Paper/Spigot/Velocity by `MapModCompanion`, `XaeroMultiWorld` (hashes canonical world path + port), and `XaerosMapPlugin` (supports Velocity-only deployment).
* **Server level IDs (verified from source):**
  * Checked `turikhay/MapModCompanion` (`LevelMapProperties.java`) and `wqlfz/XaeroMultiWorld` (`XaeroMultiWorldPlugin.java`).
  * Both channels carry the same 5-byte payload: `0x00` (1-byte discriminator for `LevelMapProperties`) followed by a big-endian 32-bit signed integer (`serverLevelId`).
  * No handshake or reset packet is required. `XaeroMultiWorldPlugin` pushes proactively on `PlayerRegisterChannelEvent`, `PlayerChangedWorldEvent` (and Paper/Folia `EntityAddToWorldEvent`), and `PlayerJoinEvent` (immediately plus retries at +20 and +60 ticks to survive `minecraft:register` races).
  * Watch out for `XaeroMultiWorldPlugin`'s default ID: it hashes `(worldContainer canonical path, server port)`, so multiple Multiverse worlds inside one Paper server receive the exact same ID (unlike `MapModCompanion`, which tracks per-world IDs).
* **What breaks in real play:**
  * Third-party Paper/Velocity plugins have very small install bases (<200 downloads for standalone Xaero plugins).
  * Installing a server-side Xaero ID plugin on an already-active server splits existing players' maps until they manually re-link the new ID in the World Map UI.

### `distant_horizons:msg` (replaces legacy `distant_horizons:world_control`)
* **Ecosystem role:** Used by Distant Horizons dedicated server support (and DH server-support plugins) to send `serverKey`, `levelKeyPrefix`, and an auto-generated `serverId` (which prevents two unrelated servers that both pick `serverKey = "smp"` from colliding).
* **Wire layout (verified from source):**
  * Checked `distant-horizons-core` (`ModInfo.java`, `MessageRegistry.java`, `LevelInitMessage.java`, `RequestLevelInitMessage.java`) and `distant-horizons` (`AbstractPluginPacketSender.java`).
  * Current DH (`3.5.1-dev`, `PROTOCOL_VERSION = 17`) uses channel `distant_horizons:msg` (kept ≤20 characters for 1.13 compatibility), not `distant_horizons:world_control`.
  * Envelope framing: `int16` big-endian `protocolVersion` (or 1 byte on Forge where Forge consumes the discriminator byte) followed by `uint16` big-endian `messageId` (`1 = CloseReasonMessage`, `2 = LevelInitMessage`, `3 = RequestLevelInitMessage`, `4 = SessionConfigMessage`).
  * `RequestLevelInitMessage` (ID 3, client → server): `String dimensionResourceLocation`.
  * `LevelInitMessage` (ID 2, server → client): `String dimensionResourceLocation`, `String serverKey` (`[a-zA-Z0-9-_]`, 1–150 chars), `String levelKey` (`([a-zA-Z0-9-_]+@)?[a-zA-Z0-9-_]+(:[a-zA-Z0-9-_]+)?`, 1–150 chars), `int64` big-endian `serverTime` (epoch ms).
  * DH rejects messages whose `protocolVersion != 17`, so third-party plugins speaking `distant_horizons:msg` break whenever DH bumps `PROTOCOL_VERSION`.
* **What breaks in real play:**
  * Limited to servers explicitly running DH server support; unavailable on vanilla or standard Paper/Velocity networks.
  * Enabling `serverKey` later on an established server orphans existing client-side SQLite caches unless the client migrates them.

### `horizon:lod`
* **Ecosystem role:** Dedicated server channel for Horizon LOD syncing.
* **Offer packet (verified from source):**
  * Checked `horizon-rust/horizon` (`crates/horizon-client/src/lod_net.rs`, lines 160–202).
  * Sent by a Horizon dedicated server during the Configuration phase, to Horizon clients only.
  * `Offer` wire layout: four `VarInt`s (`version = 1`, `distance` ≤1024, `in_flight` ≤64, `per_second`), strictly enforcing `r.remaining() == 0`.
  * Carries no server or world ID today; adding an optional world ID would require bumping `VERSION` to `2` or adding a separate optional payload.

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

---

## Ecosystem sweep (December 2026)

- Distant Horizons (`work_items/1385`, open): `ClientLevelWrapper.java` line 475 has `// TODO MC 26.4 removed the hashed seed from CommonPlayerSpawnInfo; return 0;`, collapsing all seedless 26.4 multiplayer caches into `0000000000000@minecraft@@overworld`.
- Voxy (`MCRcortex/voxy`): open 26.4 port (`#799`) falls back to `0` on multiplayer clients and leaves older server caches unmatched. Earlier PR `#779` (fingerprinting from `dimension + dimension_type + spawn + world_border`) was closed with `"ai wont be accepted"` due to a Claude Code footer, which is worth knowing before opening outreach or PRs there.
- Bobby (`Johni0702/bobby#475`, open) and Horizon (`horizon-rust/horizon#28785`, open, relabeled `multiplayer`): both currently fall back to `0` on seedless 26.4 connections.
- `Philiipp06/WorldBinder`: client-side Fabric world-capture/downloader tool, not a shared world-ID library.
- Upstream trackers (`FabricMC/fabric`, `neoforged/NeoForge`, `PaperMC/Paper`, `PaperMC/Velocity`, `ViaVersion/ViaVersion`): zero open issues or PRs proposing an optional post-26.4 world-ID signal.
