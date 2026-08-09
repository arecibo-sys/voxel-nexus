# Voxel Nexus

**▶ Play now: https://arecibo-sys.github.io/voxel-nexus/**

A high-performance, browser-based 3D voxel game — one single HTML file, no installation.

## Core Vision
Humanity vanished centuries ago. Robot civilizations evolved without purpose. You awaken in a forgotten repair chamber — memory corrupted, identity unknown — and your architecture is fundamentally different. Explore an endless procedural machine world, harvest energy cores, upgrade your combat chassis, and survive the swarms of the Nexus. Every second should feel rewarding.

## Features
- **Procedural voxel world** — infinite chunk-streamed terrain and towering voxel megastructures, unique every run (seeded generation)
- **Evolving biomes** — Industrial Sector → Neon District → Molten Foundry → Quantum Zone, each with its own palette, fog and glow as you travel outward
- **Fast movement** — instant acceleration, double jump, energy dash; momentum is a skill
- **Combat drones** — enemies orbit, strafe and coordinate rather than beeline; threat level scales as you fight
- **Upgrade loop** — energy cores drop procedural upgrades: servos, plasma amplifiers, rapid cyclers, armor, nano-repair
- **Procedural acid-techno soundtrack** — 142 BPM kick / TB-303-style bass / hats generated live in WebAudio, intensity reacts to combat. No audio assets.
- **Runs everywhere** — desktop (WASD + mouse, pointer lock) and iPhone/iPad (dynamic touch stick, drag-look, auto-fire with subtle aim assist, tap-to-start)
- **Adaptive rendering** — instanced voxel meshes, chunk pruning, shadows and pixel-ratio tuned per device for smooth FPS

## Controls
| | Desktop | Touch |
|---|---|---|
| Move | WASD / arrows | left stick (appears under finger) |
| Look | mouse | drag right side |
| Fire | click / F | automatic |
| Jump ×2 | Space | JUMP button |
| Dash | Shift | — |

## Tech
Single `index.html` (~28 KB) + Three.js from CDN. No build step, no server, no tracking, no storage — open the file or the link and play.

## Safety
Audited: no `eval`, no network calls beyond the pinned Three.js CDN script, no cookies/localStorage, no data collection.
