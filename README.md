# Seedless Minecraft world ID

A small, neutral workspace for figuring out a simple, shared way for Minecraft clients and mods to tell multiplayer worlds apart without relying on the world seed.

## Why this exists

Minecraft 26.4 dropped the hashed biome seed from player spawn packets. Because server-side ViaVersion also strips that field when translating older servers for 26.4 clients, switching between servers behind the same proxy (say, jumping from a hub to survival and back) breaks client-side caches right away. Depending on the mod, your cached distant terrain either gets wiped on every hop, stalls without saving, or piles everything into a single `0` folder.

Why did it go away? It probably wasn't an anti-seed-cracking change. Mojang added the hashed seed back in Minecraft 1.15 solely so the client could zoom coarse 4×4×4 biome cells down to individual blocks. In Minecraft 26.4 ([26.4 Snapshot 1](https://www.minecraft.net/en-us/article/minecraft-26-4-snapshot-1)), chunks send biomes already zoomed with single-block accuracy — a real improvement for the game, since `/fillbiome` now works down to a single block and tight underground or modded biomes (like 26.4's cave biomes or custom dimensions) get cleaner borders without 4-block bleed. Once the client didn't need to zoom biomes itself, the hashed seed became unused packet weight and got cleaned up alongside `isDebug`. Mods had just been borrowing it as a handy world ID.

This isn't just a 26.4 headache, either. Even on older versions, players have been dealing with awkward workarounds for years: minimap mods like Xaero's spinning up multiple waypoint lists you have to merge by hand, or Distant Horizons asking players to pick between five folder-naming settings that still don't separate proxy backends.

The goal here is to research what already exists, test the nasty edge cases in a small simulator, and land on something simple enough that Horizon, Distant Horizons, Bobby, Voxy, and map mods can all benefit without over-engineering it.

## Related upstream threads

- Horizon: https://github.com/horizon-rust/horizon/issues/28785
- Bobby: https://github.com/Johni0702/bobby/issues/475
- Distant Horizons: https://gitlab.com/distant-horizons-team/distant-horizons/-/work_items/1385

## The rough idea so far

Nothing here is set in stone — if there's an easier way or someone already solved part of this, we want to know. The starting hypothesis has two layers:

1. Use an explicit world ID from the server whenever one is available (such as the existing `worldinfo:world_id` channel that plugins like MapModCompanion already send on many proxies, or a mod/engine's own world key).
2. When no server ID is sent, keep a few separate world folders per server and dimension and pick the one whose chunks match, instead of wiping or overwriting the old one. If you join far from anywhere you've been before, save into a temporary folder and merge it automatically once you cross chunks that match an existing world.

## Repo layout

- `docs/protocol-audit.md` — notes on existing world-ID plugin channels and how proxies switch worlds
- `docs/ecosystem-audit.md` — how Horizon, Distant Horizons, Bobby, and Voxy currently store and thread their caches
- `docs/migration.md` — how to keep pre-26.4 caches (and caches on servers that later add a server key) from being orphaned
- `docs/spec.md` — working spec and open decision log
- `sim/` — small offline simulator for testing chunk matching and lobby churn before touching real mod code

## How work is organized

We're splitting work into three milestones in the Issues tab:

1. Phase 1: research and simulator — gather facts, check prior art, and test edge cases
2. Phase 2: spec and decisions — settle the few real design choices before anyone writes production code
3. Phase 3: prototypes and upstream RFCs — bring concrete, tested designs back to Horizon, Distant Horizons, Bobby, Voxy, and map mods

## Jumping in

Grab any issue labeled `help wanted` or `research`, drop a comment if you know of an existing plugin or mod doing something smart here, or open a new issue if we've missed a big edge case. Keeping things small, readable, and practical is the priority.
