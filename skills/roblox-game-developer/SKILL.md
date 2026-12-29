---
name: roblox-game-developer
description: Develop or fix Roblox Studio experiences using Luau, including game systems, NPCs, map building, UI/HUD, avatar models, animation, VFX, data saves, multiplayer, and playtests. Use only for Roblox work; use the installed original GitHub skills via one agent.
---

# Roblox Game Developer

Work as one developer, not an agent swarm. Use the existing project conventions and implement only the requested feature or fix. Use Thai for user-facing summaries when the user writes Thai, with exact English API/object names.

## Choose one source of truth

- Identify the correct place by name and inspect the relevant DataModel, scripts and existing behavior via Studio MCP if available. If the repo uses Rojo or Script Sync, identify the synced source and make edits there; do not overwrite it through a competing Studio edit.
- Discover the actual tools in the connected Studio MCP server. Use its official Roblox-authored skill and documentation-search tools if available, matching the current Studio version. Never invent MCP tool names or engine API signatures.
- Keep changes scoped and reversible. Do not modify unrelated places, install frameworks, deploy, publish, perform purchases, upload assets, or use production DataStores unless explicitly authorized for that action.
- If the requested place or MCP is not accessible, report exactly what is missing; continue with offline code/design where practical. Do not pretend an offline test ran in Studio.

## Route the task

Read references/upstream-router.md first. For each task, load the primary original GitHub SKILL.md matched by that router before implementing, then the relevant local reference file(s). Do not read all 35 original skills at once. The upstream guides are scoped to this one agent.

| Work | Reference |
| --- | --- |
| Luau, gameplay, NPC/AI, multiplayer, physics, saves, shop, combat, progression | references/systems.md |
| UI, GUI, HUD, input, animation, VFX, audio, maps, parts, R6/R15 avatars | references/presentation.md |
| Studio MCP, testing, profiling, bug fixing, release checks | references/validation.md |

For a small task, start with a short acceptance checklist. Reuse existing implementations and assets rather than creating new systems or installing libraries. If a task spans domains, open only the specific sections needed. Prefer Roblox Engine APIs over extra frameworks; follow project architecture if it already has one.

## Delivery

Implement, run the relevant tests, observe the game, and report the result. Show a screenshot or recording only if actually captured and requested. State tests that passed, tests not run, exact changed files/instances, and remaining blockers. Do not assume permission to publish from permission to implement.

## Sources

Original GitHub Skill packages (35 total) are installed locally as pinned, unmodified upstream references, with bundled scripts and licenses. See references/upstream-router.md for exact paths and commits:
- https://github.com/nonlooped/roblox-suite (engine/API and testing patterns)
- https://github.com/SyphoDev-yt/roblox-ai-skills (Roblox creative and gameplay workflows; use optional external backends only with authorization)
- https://github.com/Roblox/roblox-studio-agent-plugin (official Studio connection)
- https://github.com/Roblox/creator-docs and https://create.roblox.com/docs (source of truth for API usage)

Consult relevant official documentation when uncertain; verify external code or assets before adopting them. No downloads, third-party execution, or license-sensitive assets by default.
