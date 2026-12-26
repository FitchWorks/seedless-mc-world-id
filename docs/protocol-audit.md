# Protocol and proxy world-switch audit

Working notes for Phase 1 research. The goal is to document what servers and proxies already send today so we don't invent a new channel where an existing one already works.

## Channels to document

- `worldinfo:world_id` (VoxelMap, JourneyMap, MapModCompanion, WorldNamePacket) — exact request/response byte layout, string vs binary UUID variants
- `xaeroworldmap:main` and `xaerominimap:main` (XaeroMultiWorld, MapModCompanion) — how server level IDs are sent
- `distant_horizons:world_control` — how `serverKey` and `levelKeyPrefix` travel over the wire
- `horizon:lod` — what Horizon dedicated servers currently send in the offer packet

## World-switch packet sequences to map

- Velocity (modern and legacy forwarding) and BungeeCord backend hops
- Paper, Purpur, and Folia with Multiverse switching between two worlds that share the same dimension name (like two `minecraft:overworld` worlds over a single `Respawn` packet)
- Server-side ViaVersion fronting 1.21.x or 26.3 backends for a 26.4 client
- Server-initiated transfers (`ClientboundTransferPacket`)

## Open discoveries

Add anything surprising here as we test against real proxies and server software.
