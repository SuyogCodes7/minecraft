# ⛏️ HTMLCraft — AI Conversation Record

## Goal
Build a single-file Minecraft clone in HTML using Three.js with first-person controls, procedural terrain, block placing/breaking, and multiple block types.

## Structure
```
minecraft/
└── index.html    # Complete game — HTML + CSS + JS inline
```

## Features Built
- First-person controls (WASD + mouse-look via Pointer Lock API)
- 8 block types: grass, dirt, stone, wood, leaves, brick, gold, water
- Procedural terrain with 3-octave value noise (rolling hills, valleys)
- Water table at y ≤ 0 (semi-transparent blue, non-solid)
- Trees with wood trunks and green leaf canopies
- Decorative flowers (4 colors) and rocks (dodecahedron meshes)
- Left-click place / right-click break blocks
- Hotbar UI (keys 1-8) for block selection
- Collision detection with sliding along walls
- Gravity + jumping (Space)
- FPS counter, position display, block count HUD
- Wireframe highlight on targeted block
- Responsive CSS for mobile

## Key Decisions
- Single HTML file — self-contained, no build step
- Three.js loaded as classic `<script>` from CDN (r128 via cdnjs) — widest browser compat
- `InstancedMesh` per block type (not individual meshes) — 10-100x faster rendering
- `rebuildWorld()` on block changes — fast enough for the world size (25×25)
- No external textures — all blocks use generated canvas textures

## Performance Optimizations
- Switched from importmap/ESM to classic script tag (avoided browser compat issues)
- Replaced 8000+ individual meshes with InstancedMesh (one draw call per block type)
- Reduced world radius from 20 → 12 (still ~6000 blocks, instant load)
- Used `Math.imul` for proper 32-bit integer hash (avoids float overflow)
- Raycaster checks InstancedMesh instances, resolves position via matrix decomposition

## Server
```bash
python -m http.server 3001
```
Serves at http://localhost:3001
