# 🌿 Munch Meadow

A cozy, 100% procedural 3D first-person meadow-grazing and homesteading game built in a single self-contained HTML5 + Three.js file—zero external 3D models, image textures, or audio files required.

## ✨ Highlights
* **100% Procedural 3D World:** Every animal, building, landmark, foliage clump, canvas texture, and WebAudio sound effect is generated in code.
* **10-Species Herd:** Adopt and manage Guinea Pigs, Rabbits, Sheep, Goats, Tapirs, Cows, Deer, Horses, Rhinos, and Elephants with Diurnal, Crepuscular, and Nocturnal schedules.
* **Core Cozy Loop:** Harvest meadow grass (`Hand Pick` → `Garden Shears` → `Meadow Scythe`), scoop manure, brew fertilizer in the **Rotary Compost Processor**, sell bags at the **Farm Stand**, and grow your herd to clear **100.00 Acres** and unlock the **Harvest Festival**.
* **Companions & Vehicles:** Adopt **Shep** (border collie with customizable bandanas & herding commands), the **Dung Beetle** (auto-composter), and a drivable **Farm Cart / ATV** (with Gold Cart upgrade).
* **6 Explorable Landmarks:** Meadow Windmill, The Grand Oak, Moon Pond, walkable Meadow Lookout Tower, Trail Signs & Crossroads, and the Harvest Festival Green.
* **4 Standalone 3D Asset Studios:** Included in `/studios` (or repo root) for inspecting every sculpted PBR model, lighting preset, and animation in isolation.

## 🕹 Controls (Desktop & Mobile)
| Action | Control |
|---|---|
| Move / Sprint / Jump | `WASD` / `Arrows`, `Shift`, `Space` |
| Look Around (FPS) | Mouse (automatic native **Pointer Lock** in standalone browsers) |
| Harvest / Cut Grass | Left-Click (hold to mow) |
| Interact (Scoop / Compost / Sell / Pet) | `E` |
| Switch Tools | `1` / `2` / `3` |
| Wrist-Pad Shop / Journal | `Tab` or `B` / `J` |
| Send Shep to Herd | `G` |
| Drive / Exit Farm Cart | `F` |
| Photo Mode / Mute Audio | `C` / `M` |
| QA & Telemetry Drawer | `` ` `` or `F9` |

## 📁 Repository Structure
```text
munch-meadow/
├── index.html                                  # Main playable 3D game (single-file HTML5 + Three.js)
├── README.md                                   # Project overview & GitHub Pages setup
├── HANDOFF.md                                  # Full technical state & AI continuity guide
├── .gitignore                                  # Ignored OS & editor files
└── studios/                                    # Standalone 3D PBR Asset Studios (optional subfolder or root)
    ├── munch-meadow-animal-studio.html         # 10 sculpted PBR animal models
    ├── munch-meadow-hero-props-studio.html     # Shep, Dung Beetle, tools, Compost Drum, Farm Cart, Wheelbarrow
    ├── munch-meadow-farmstead-flora-studio.html# Barn, Farm Stand, fences, props, grass, thistles, trees
    └── munch-meadow-landmarks-studio.html      # 6 Phase 2 landmarks & 100-Acre Harvest Festival Green
```

## 🚀 Deploy Free on GitHub Pages
1. Upload all files to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Your live game will be playable at `https://<your-username>.github.io/<repo-name>/` with full native 360° FPS Pointer Lock.