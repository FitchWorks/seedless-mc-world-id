# Chunk matching and lobby churn simulator

Home for a small offline test harness to try out chunk-matching rules and eviction ideas before writing production mod or engine code.

## Scenarios we want to test

- Normal survival worlds with heavy player builds on the surface vs a totally different world at the same coordinates
- Low-variety worlds: flat bedrock, skyblock or void hubs, superflat, the End, and the Nether roof
- Anti-xray and biome-hiding server plugins
- Identical cloned lobby hubs vs separate realms that happen to reuse the same spawn schematic
- Joining far from spawn (like `/rtp` or logging in at a distant base), saving into a temporary folder, and auto-merging once the player flies back over cached chunks
- Hopping through 30 tiny temporary minigame or lobby worlds in one evening without evicting a 10,000-chunk survival cache

Pick whatever language is fastest to iterate in (Rust or Python both work fine here).
