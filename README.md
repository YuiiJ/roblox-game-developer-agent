# Roblox Game Developer Agent

One personal Codex agent and one direct-invocation skill for Roblox Studio and Luau. The controller chooses only the relevant original upstream skill for each request, rather than launching several agents or loading all instructions at once.

## Installation / restore on another computer

1. Close or start a fresh Codex chat after installing.
2. Copy the files and folders into your Codex home (`$env:CODEX_HOME` if set; otherwise `$HOME/.codex`):
   - `agents/roblox-game-developer.toml`
   - `skills/roblox-game-developer/`
   - `roblox-game-developer-upstream/`
3. Preserve existing files. If these names already exist, back them up and compare them before replacing.
4. In a local Codex chat, invoke `$roblox-game-developer` or request `Use the roblox_game_developer agent`.
5. Connect Roblox Studio using its official MCP workflow if not already connected. This backup does not install software, credentials, MCP servers, additional dependencies or plugins.

## Original skills

- [Roblox Suite](https://github.com/nonlooped/roblox-suite): 17 skills pinned at `7c32357fc1e3957599d5959d5c8da88616e5ae8d`.
- [Roblox AI Skills](https://github.com/SyphoDev-yt/roblox-ai-skills): 17 Roblox-specific skills pinned at `cf6891a952c9dff7c6d102fc4fcedac8947bb90c`. Credit: [SyphoDev on YouTube](https://www.youtube.com/@SyphoDev).
- [Official Roblox Studio Agent Plugin](https://github.com/Roblox/roblox-studio-agent-plugin): 1 official setup skill pinned at `57d72048b1d36da3621628dc280baa86e0c6b125`.

All original skill files and bundled resources are retained unmodified. Their original licenses and third-party notices apply to their respective folders; the customization here does not relicense those assets. No Blender Agent Studio plugin is included. Some Roblox AI Skills require additional tooling; review and authorize requirements before running them. This repository is shared for free as a personal integration, not a claim of authorship. The SyphoDev skills may not be sold or placed in a paid bundle; retain their attribution and link to the original creator when sharing.

## Scope

No project files, API keys, account information, Codex configuration, or personal LOCAL.md files are included.