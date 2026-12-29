# Roblox presentation and Studio assets

## UI / GUI / HUD
- Inspect existing ScreenGuis, mobile/desktop layout, visual style, input bindings and hierarchy. Use Roblox-native GUI instances, layout constraints, padding, and appropriate scale/offset. Respect safe areas and text readability. Make important controls usable via touch, keyboard/mouse and gamepad as appropriate.
- Reuse a coherent style, spacing, typography and colors. Keep readable hierarchy and interaction states (normal, hover/selected, pressed, disabled). Use responsive layout, avoid coordinate-only pixel assumptions, and avoid accidental blocking overlays.
- Client renders UI; game/economy actions go through validated server requests. Disconnect callbacks on destroy/respawn. Test narrow and wide viewport, mobile input, and HUD updates with actual gameplay state.

## Model and map building (Studio only)
- Use native Parts, MeshParts already available to the project, Models, Attachments, constraints, materials, and appropriate collision. Use accurate Roblox part naming, pivots, scale, and explicit anchoring. Don't generate an external Blender workflow.
- R15 armor: preserve the 15 standard avatar body parts and their joints, proportion and movement clearance. Add armor as separate accessories or attached visual parts; do not replace or fuse the rig. Prefer low-poly block shapes for a classic Roblox look. Check front/left/back/right and in walking/turning poses; verify no serious clipping or weight/collision errors.
- Map: first check spawns and traversable route geometry, then add art. Test access, blocked paths, fall zones, sightlines where relevant, and mobile performance. Keep existing map layout unless the user's scope changes it. Verify NPC routes through the actual environment.

## Animations
- Detect R6/R15/custom rig, use Animator and the project's established animation controller. Match animation priority to movement or action; don't unintentionally disable locomotion with full-body tracks. Use marker-based gameplay timing and handle interruptions and respawns.
- Verify rig ownership, supported animation IDs, actual visible playback and blending. Do not invent asset IDs or upload/publish animations without user authorization. Provide editable Studio-native motion/pose data or local script fallback when appropriate.

## VFX, SFX and camera
- Use ParticleEmitter, Beam, Trail, TweenService, Highlight, lights and attachments where appropriate. Client-only cosmetic bursts should have bounded lifetime, emissions and concurrency; avoid persistent high particle counts. Keep telegraphs legible, maintain contrast, and provide reduced-effects settings if useful.
- Start with a small working effect, capture it in motion if requested, then refine. Separate visual presentation from server decisions.
- Use project-owned or licensed Roblox audio/visual assets only; don't invent asset IDs. Confirm audio playback and spatial behavior. Avoid copyrighted music recreation.
- Camera and cutscenes: preserve navigation and player control outside intended locked sequences; reset camera on completion, death or cancel. Test spawn view, wall obstruction and visibility.
