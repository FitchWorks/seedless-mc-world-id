# Working specification

This file stays intentionally short until Phase 1 research is in and Phase 2 decisions are settled.

## Goals

- Switching between worlds behind a 26.4 or ViaVersion proxy preserves each world's cache with zero setup from the player.
- Joining a world far from anywhere you've visited before still saves chunks and links up automatically once you cross familiar terrain, rather than leaving a pile of manual merges behind.
- Passing through temporary minigame or lobby worlds cannot push out a large, established survival world cache.
- Existing pre-26.4 caches and caches on servers that later turn on a world key carry over without losing data.
- Keep the default behavior simple enough that players don't have to guess between five folder-naming settings.
- Keep the compute cost off the main thread and effectively zero once the current world is identified.

## Decision log

Links to open decision issues will be recorded here as they settle.
