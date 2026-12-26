# Ecosystem storage, organization, and pain-point audit

Working notes for Phase 1. Before we settle on any design, we want to answer the same small set of questions for each major tool that stores per-world client data. Seeing where each one actually hurts players helps us find the simplest solution that fixes real problems without over-building.

## Questions to answer for every tool

1. How does it organize folders or databases per server and per world today, and does it make players pick folder-naming settings?
2. What signals does it use to tell two worlds behind the same proxy apart (hashed seed, spawn point, dimension name, server packet, or manual picking)?
3. What breaks today — both on 26.4 / ViaVersion proxies and on older versions (wiped caches, split waypoint lists you have to merge by hand, orphaned folders after renaming a server or turning on a server key)?
4. What real player complaints keep popping up in its issues, wiki, or Discord?
5. What chunk or world data does it already read (and on which thread), and can two local folders or databases be merged safely in the background?
6. What would the simplest improvement look like for this tool, and where do its needs differ from terrain caches (for example, losing or mixing user-made waypoints hurts more than mixing lobby terrain)?

## Tools to cover

### Distant terrain and chunk caches

- Horizon (`server-terrain`, `lod::summarize`, `world_update.rs`, disk cache limits, `horizon-mod-api`)
- Distant Horizons (`Distant_Horizons_server_data`, `serverFolderNameMode`, `serverKey`, SQLite layout)
- Bobby (`.bobby/<address>/<seed>/<namespace>/<level>/` region files and its existing `dynamic-multi-world` option)
- Voxy (local storage keying and background threading)

### Minimap and world-map mods

- Xaero's Minimap and World Map (multi-world sub-lists, spawn detection, server level ID, manual merging)
- JourneyMap (per-server folders, `worldinfo:world_id`, multi-world switching)
- VoxelMap (origin of `worldinfo:world_id` and fallback behavior when no plugin is installed)
- FTB Chunks (good contrast: relies on server-side sync rather than guessing client-side)

### Client-side placement and helper mods

- Litematica and MiniHUD (how per-world schematic placements and configs are separated on multiplayer servers and proxies)

### Existing proxy and server bridges

- MapModCompanion, WorldNamePacket, and XaeroMultiWorld (how widely they're used and where server admins still run into friction setting them up)
