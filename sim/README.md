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

## Real-client testing options

Once an idea looks good in the offline simulator, we'll also want to test it with real headless clients against a real proxy:

- `horizon-ctl --offscreen` for automating headless Horizon clients
- `Kxnar/mcdev` (https://github.com/Kxnar/mcdev) for headless Fabric Java Edition (supports 1.21.11 and 26.4.1 on Linux and Windows without editing a mod's Gradle files); by default it opens a local flat singleplayer test world, so we still need to verify whether `--quickPlayMultiplayer` or driving the multiplayer screen with `mcdev tree` / `mcdev click` cleanly connects it to a local proxy
- A simple free online test server (such as Aternos or a free cloud compute tier) as an optional shared multiplayer/proxy target for contributors
