# Ecosystem storage and threading audit

Working notes on how each project currently stores per-world client data, what thread reads and writes it, and what breaks on 26.4 or ViaVersion proxies.

## Projects to map

- Horizon (`server-terrain`, `lod::summarize`, `world_update.rs`, disk cache limits, `horizon-mod-api` client hooks)
- Distant Horizons (`Distant_Horizons_server_data`, SQLite merging/rebinding, `serverFolderNameMode`, `serverKey`)
- Bobby (`.bobby/<address>/<seed>/<namespace>/<level>/` region layout)
- Voxy (local storage directory keying and threading)
- Map and waypoint mods (Xaero's, JourneyMap, VoxelMap — especially where waypoint merges need to be more conservative than terrain merges)

## Questions to answer for each

- Where do legacy pre-26.4 caches live on disk?
- What data is already available on background threads when a chunk arrives?
- Can two local folders or databases be merged in the background without blocking rendering?
