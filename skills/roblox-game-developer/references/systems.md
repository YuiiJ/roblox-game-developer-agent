# Roblox game systems

## Luau architecture
- Inspect current modules/services and the character lifecycle before adding code. Preserve ownership boundaries and conventions, use typed Luau where the project supports it, and centralize tunables.
- ServerScriptService owns authoritative gameplay; replicated shared modules contain only non-secret shared definitions. Client controllers handle presentation/input. Avoid busy loops, unbounded task spawning, global mutable state, duplicate services, and leaked event connections. Destroy temporary instances and disconnect on player departure, character respawn, and state changes.
- Keep pure calculations separate from engine side effects where practical. Make changes testable without requiring the entire live game.

## Remote validation, multiplayer, combat
- Treat all client requests as untrusted intentions; validate type, finite numeric values, state/ownership, distance, cooldowns, sequence and rate limits on the server. Never accept client-declared currency, prices, damage, rewards, target eligibility or inventory changes as authoritative.
- Server owns progression and hit/reward decisions; clients may predict local visual feedback. Ensure repeated, delayed, concurrent and replayed calls cannot duplicate rewards or unlocks.
- For fictional game combat: separate attack state, hit windows, cooldown, blocking/parry/dodge and effects. Use engine raycasts/overlap tests and animation markers; check eligible targets and prevent repeated damage within an attack. Validate on two clients if gameplay depends on networking.
- For economy: one transaction path, server-side item/price definitions, validate affordability and inventory, apply once, and make purchase receipts idempotent. Use Roblox-supported commerce APIs, never external real-money processing.

## Saves and progression
- Use official DataStoreService APIs (verify current limits); use UpdateAsync for concurrent updates where appropriate, bounded retries/backoff, versioned schema and safe defaults. Do not overwrite valid production data with defaults after an error.
- Save dirty state with budget-aware intervals and shutdown handling. Test in isolated keys/environment, not live data. Confirm a reconnect restores expected player currency and inventory; test rapid joins/leaves.
- No new persistence or dependency if the existing project already has a correct implementation. Protect against duplicate rewards.

## NPC and avatar behavior
- Define states such as wander, acquire target, approach, queue/interact, complete and exit. Use PathfindingService when needed, handle blocked paths, bounded retries, target deletion, timeouts and cleanup. Adjust spacing to avatar dimensions. Limit update frequency and NPC count; avoid repathing every frame.
- For avatar NPCs use Roblox-supported HumanoidDescription/avatar APIs; preserve R6/R15 compatibility. Verify current Connections/friend avatar API and permissions before calling. Fallback to a safe generic avatar if data is unavailable; do not expose private player details. Cache descriptions appropriately.
- Example vendor loop: move cart -> park -> eligible nearby NPC approaches and queues -> server creates one order -> validate correct item and serving state -> award once -> NPC exits. Unpark/respawn/disconnect must cancel or safely release stale orders and queue slots. Start with a small NPC count and test multiple locations.

## Physics and movement
- Use current Roblox constraints and assemblies, collision groups, and clear network ownership; avoid legacy movers and unnecessary rigid physics simulation. Ensure cart/door/vehicle interaction releases on death/disconnect and cannot be controlled by an unauthorized player.
- Validate collision, slope, spawn clearance, blocked paths and multiplayer ownership. Use spatial queries instead of scanning every descendant each frame. Scale by measured performance rather than unlimited NPCs.
