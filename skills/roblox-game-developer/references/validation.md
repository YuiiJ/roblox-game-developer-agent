# Studio MCP, QA and release

## Connect safely
- Check the existing Roblox Studio MCP connection from the session tool list. Verify place name and edit/play state before changing anything. If disconnected, use official setup documentation: https://github.com/Roblox/roblox-studio-agent-plugin
- When Studio exposes a skill tool, discover the available version-specific skills for API lookup, debugging, tests, profiling, scene analysis and device simulation. Prefer official tools to guesswork. Do not request additional permissions unless needed for the user's authorized task; no production uploads, publishing or external access by default.
- Use Studio edit mode for durable changes and Play for runtime testing. Do not mistake Play-mode-only edits for saved project edits. Stop tests when done unless the user asks otherwise.

## Test with observable evidence
- Reproduce the issue before patching where practical. Read output/log errors and correlate to the responsible source. Change the smallest component that resolves it, then repeat the original failing steps.
- Run the existing lint/type/build/test commands if this is a repo; avoid installing missing tools automatically. Studio-only project: check Output and execute a bounded actual Play test. Do not claim tests passed that were not run.
- For a feature, exercise normal success, one valid rejection, rapid repetition, respawn/disconnect and multiplayer when relevant. For purchases or reward logic, verify no double payout or unauthorized reward. For NPC pathfinding, test several spawn/park locations and a blocked route. For UI, test different viewport sizes and real input.
- Use profiler/scene analysis only where needed. Measure frame time, render/instance/connection counts and memory; do not promise optimization from visual inspection alone.
- Capture a screenshot or video of actual live Studio gameplay when requested (not generated concept art or a substitute). If recording is unavailable, explain and provide verified screenshots/logs as available.

## Finish
- Summarize changed files/instances, exactly what you tested and the evidence, known limits, and how to reproduce. Keep development/test output separate from production. No publishing, Git push, purchase, external upload, or modifying unrelated assets unless explicitly authorized.
