# Munch Meadow — Project State & Continuity Handoff

> **Purpose:** Give any new account, developer, or AI assistant everything required to continue developing **Munch Meadow** with zero lost context, zero regressions, and exact adherence to project rules.

---

## 1. Special Command Protocol: `"compile to github"`

**IMPORTANT INSTRUCTION FOR ANY AI ASSISTANT CONTINUING THIS PROJECT:**
Whenever the user says **`compile to github`** (or a close variant like *"compile for github"* / *"package for github"*), you MUST automatically perform all of the following steps in one response:
1. **Audit all current project files** and verify whether `index.html` and all studio HTML files are complete and free of placeholder comments (like `<!-- ... existing code ... -->`). Flag any incomplete file explicitly before/after packaging.
2. **Update `HANDOFF.md`** with the latest exact project state:
   * What is implemented and verified
   * What is partially implemented or broken (honest diff/audit status)
   * Pending features & next priorities
   * All active technical invariants & bug-fix rules
   * Exact user preferences & workflow rules
3. **Update `README.md`** to reflect any new controls, buildings, mechanics, or files.
4. **Ensure `.gitignore`** is up to date.
5. **Provide a copy-pasteable GitHub upload guide** (folder structure + exact `git init / add / commit / push` commands + GitHub Pages note).

---

## 2. User Preferences & Non-Negotiable Workflow Rules

1. **Single-File Architecture:** `index.html` MUST remain a single self-contained `.html` file (HTML + CSS + ES Module JS using Three.js r160 via CDN). Never split into separate `.css` or `.js` files.
2. **Targeted Edits Over Full Rebuilds:** Once `index.html` is whole and healthy, make **targeted edits** rather than rewriting the entire file from scratch—**HOWEVER**, NEVER leave literal `<!-- ... existing code ... -->` or `// ... existing code ...` placeholders in the saved file!
3. **True FPS Controls:**
   * Crosshair MUST stay **permanently centered** `(50%, 50%)`.
   * View MUST track mouse movement like an FPS game using native **Pointer Lock** (`requestPointerLock()` with async `.catch()` Promise handling so sandboxed preview iframes never throw `SecurityError`).
   * Inside sandboxed iframes where Pointer Lock is blocked, use direct mouse-look + a smooth **progressive edge-turning zone** (~16% outer horizontal / ~12% vertical) so players can still turn 360°.
   * The 3D ground harvest reticle and harvesting raycast MUST be **strictly capped to `tool.reach`**.
4. **Visual Standards:**
   * **Organic Dense Meadow Grass:** NEVER in grid rows. Use a true 2D avalanche hash (`hash2`) with multi-clump organic jitter and dense near-field layering.
   * **High-Detail Farmstead Buildings:** Keep the sculpted **Cozy Red Barn** (gambrel roof, cupola + weathervane, sliding doors + iron rollers, flower boxes, hay bales, milk churn, smoking chimney), **Farm Stand** (timber deck, knee braces, breeze-rippling scalloped canopy, produce crate, brass scale, coin jar, sprout-stamped burlap bags), and **enlarged Rotary Compost Processor** (~2.9m tall × 3.2m wide timber deck, crossed A-frames, ribbed sage-green drum with 4 iron hoops, overhead hopper funnel, copper steam stack, cast-iron flywheel, live brass pressure needle, discharge chute, bagging shelf).
5. **Performance Target:** Smooth 60 FPS on MacBook Neo / desktop and playable on mobile (~80–150 KB uncompressed HTML + Three.js CDN). Keep `InstancedMesh` batching and zero per-frame GC allocations.

---

## 3. Current File Manifest & Exact Health Status

| File | Status | Notes |
|---|---|---|
| `munch-meadow-animal-studio.html` | ✅ **Complete & Intact** | 10 sculpted PBR species (`Guinea Pig` → `Elephant`), PMREM HDRI, Solo / True Scale / 5×2 Sheet modes. |
| `munch-meadow-hero-props-studio.html` | ✅ **Complete & Intact** | Shep (+5 bandanas), Dung Beetle, Hand Pick, Shears, Scythe, Compost Drum, Farm Cart (+Gold toggle), Wheelbarrow Pack. |
| `munch-meadow-farmstead-flora-studio.html` | ✅ **Complete & Intact** | Barn, Farm Stand, Fence/Gate/Lantern, Barnyard Props, Meadow Grass (live Graze Height slider), Tough Thistles, Oak & Birch Trees, Nature Cluster. |
| `munch-meadow-landmarks-studio.html` | ✅ **Complete & Intact** | Meadow Windmill, Grand Oak, Moon Pond, Lookout Tower, Trail Signs & Crossroads, Harvest Festival Green (Hidden vs. 100-Acre Finale toggle). |
| `index.html` | ⚠️ **NEEDS FULL RECONSTRUCTION** | **CRITICAL:** The last diff-patch to `index.html` saved literal `<!-- ... existing code ... -->` fragments instead of merging into the full file. Only the upgraded building textures (`TEX_BARN_BUMP`, `TEX_SHINGLE_BUMP`, `TEX_BURLAP`), the 3 high-detail farmstead buildings (Barn, Farm Stand, enlarged Compost Processor), and the Compost interaction radius snippet remain in `index.html`. **First task for the next account:** Reconstruct the complete, self-contained `index.html` integrating all verified systems below + the 6 pending gameplay mechanics. |

---

## 4. Verified Systems to Include in `index.html`

### Core Engine & Controls
* **Three.js r160** via CDN importmap (`https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js`).
* Global `window.error` & `unhandledrejection` safety net (ignoring Pointer Lock `SecurityError` rejections) + `try/catch/finally { hideLoading(); }` so the loading screen can never hang.
* **Upright Camera Lock:** `syncCameraPose()` enforces `camera.up.set(0, 1, 0)` and `camera.rotation.order = 'YXZ'` on spawn, teleports, and modal close.
* **FPS Mouse-Look + Reach-Capped Harvest:** Always-centered crosshair, hidden OS cursor over canvas during play, Pointer Lock with iframe hover + edge-turning fallback, hold-to-mow Left-Click (desktop & mobile), and raycast strictly capped to `tool.reach`.
* **Mobile Touch Controls:** Only auto-enabled on true touch-only devices (`pointer: coarse` without `pointer: fine`) so touchscreen laptops / split-pane previews never lock mouse tracking.

### World, Flora & Atmosphere
* **640m × 640m Terrain** with `terrainHeight(x, z)`, 100-acre reachable calibration (`100.00 ac` = 94% of reachable meadow cells inside `±306m` outside the farmyard; player clamped to `±310m`, herd to `±304m`).
* **Dense Organic Grass:** `15,000` (High) / `6,000` (Low) `InstancedMesh` clumps (14 arched blades per clump) using `hash2` 2D avalanche jitter (zero grid rows), GPU wind gust wave shader (`uTime`), `1,800` wildflowers, and `450` Tough Thistles.
* **Atmosphere & Weather:** Dynamic Day/Night sky + nighttime cloud tinting + twinkling stars, soft morning valley mist, drifting sunlit dandelion pollen, gentle occasional passing rain showers, player-tracking `sunLight` + `sunLight.target` for crisp global shadows, and **Photo Mode (`C` / `📷`)**.
* **High-Detail Farmstead (Preserved in current `index.html` snippet):**
  * **Cozy Red Barn** at `(0, -14)` with bump-mapped planks/shingles, cupola + weathervane, sliding doors + iron rollers, flower boxes, hay bales, milk churn, smoking chimney.
  * **Farm Stand** at `(9.5, 4.5)` with timber deck, knee braces, breeze-rippling scalloped canopy, chalkboard, produce crate, brass scale, glass coin jar, burlap bags, swaying lantern.
  * **Enlarged Rotary Compost Processor** at `(-8.5, 3.5)` (~2.9m × 3.2m) with timber deck, A-frame cradles, ribbed sage-green drum, overhead hopper, copper steam stack, flywheel, live brass pressure needle, discharge chute, burlap bags, and hovering 3D progress ring.
* **6 Landmarks:** Windmill `(-95, -76)`, Grand Oak `(110, -8)`, Moon Pond `(-85, 78)`, walkable Lookout Tower `(92, 82)` (ground-safe `lookoutFloorY(playerPos.y)`), Trail Signs & grounded Crossroads bench, and Harvest Festival Green `(0, 140)`.
* **Soft Collisions:** Smooth push-out around Barn, Farm Stand, enlarged Compost Processor (`r = 2.05`), Windmill, Grand Oak, Moon Pond, and Lookout posts (applied to both player and herd).

### Gameplay, Economy, Companions & UI
* **10-Species Herd (`InstancedMesh`):** Grazing head Euler order MUST be `'YXZ'` so heads pitch down toward grass from every compass facing.
* **Animal Grazing Coins:** Animals award coins scaled by species `qual` whenever they graze/clear grass.
* **Shift Schedules & Herd Training:** Off-shift animals graze at `15% + 17% × Training Lv` (up to `100%` at Lv 5).
* **Weighted Manure Quality:** Scooping, loading the Compost Processor, and Dung Beetle delivery all compute weighted average quality (never overwrite high-value manure with low-value manure).
* **Companions & Vehicles:** Shep (grounded world-space limbs, 5 bandanas, herding pull `G` with pulsing waypoint ring, Herding Aura shop upgrade), Dung Beetle (targets nearest manure pile), drivable Farm Cart / ATV + Gold Cart (grounded spinning tires, free-look offset while driving, hides FPS tool while driving, blocked from Lookout stairs).
* **Phase 3 Polish:** Top Compass & Waypoints bar (dirty-checked), 3D-projected floating popups, celebratory milestone banners (`1 / 10 / 25 / 50 / 100 ac`), dismissible 6-step Starter Guide, `✨ Signatures` per-species upgrades (Lv 0–5), procedural WebAudio soundscape (tool-specific harvest sounds, breeze, birds/crickets), `visibilitychange`/`beforeunload` autosave, deep-merged save hydration + `resyncWorldFromState()` on Reset / Import / QA Restore, and Sandbox-protected `🛠 QA` drawer (`` ` `` / `F9`).

---

## 5. Pending Features Requested by User (Build Next!)

The user requested **all 6** of these gameplay mechanics to be added alongside the `index.html` restoration:
1. **Daily Farmstand Orders:** Chalkboard mini-goals at the Farm Stand (e.g., *"Deliver 4 high-quality bags"* or *"Clear 2 acres"*) granting **1.5×–2× bonus coins** and auto-refreshing on completion.
2. **Farm Cart Attachments:** Shop upgrades for the ATV:
   * **Manure Vacuum Scooper** (auto-scoops nearby piles while driving)
   * **Front Mower Deck** (mows wide strips of grass while driving)
   * **Towed Fertilizer Trailer** (`+25` carry capacity)
3. **Golden Clovers & Meadow Truffles ("Zoomies!"):** Spawn occasionally after rain or near composted ground; collecting them grants instant coin bursts or a temporary **2× herd grazing speed ("Zoomies!")** buff.
4. **Rare Coat Variants & Journal Collection:** ~6–8% chance on adoption to receive a rare coat variant (e.g., *Spotted Lop Rabbit*, *Golden-Fleece Sheep*, *Piebald Horse*, *Albino Stag*) with `+25%` fertilizer quality and dedicated Journal badges.
5. **Botanical Super-Bag Compost Blends:** Mixing manure from different shift types (Diurnal + Nocturnal) or loading cut Tough Thistles into the Compost Processor brews **Botanical Super-Bags** worth **2× coins** at the Farm Stand.
6. **Animal Petting & Bonding (`E` near animals):** Petting any animal spawns a floating `❤️`, plays a cozy chime, and gives a 60-second happiness buff (`+30%` grazing & manure output).

---

## 6. Hard-Won Bug-Fix Invariants (Do NOT Regress)

* Never chain `.rotateX/Z().translateX/Y/Z()` on child meshes (buries Shep's torso and stacks Cart tires in midair)—always use `.position.set()`.
* Always call `resyncWorldFromState()` on Save Reset, Import JSON, and `↩ Restore Pre-QA Save` so `meadow.heights`, `clearedCount`, ground texture, and piles match the restored state.
* Always pass `playerPos.y` into `lookoutFloorY()` so walking under the Lookout Tower never teleports the player onto the roof deck.
* Always add `sunLight.target` to `scene` and move it with `playerPos` so shadows work at all 6 landmarks.
* Always hoist reusable `THREE.Vector3`, `THREE.Object3D`, `THREE.Color`, and `THREE.Raycaster` objects outside `animate()` to prevent 60fps GC stutter.
* Always handle `canvas.requestPointerLock()` as a Promise with `.catch()` for sandboxed iframe compatibility.

---

## 7. Next Immediate Prompt for a New Account

Paste this into a new session along with `HANDOFF.md` and `index.html`:
> *"Read `HANDOFF.md` carefully. First, cleanly reconstruct the complete, self-contained `index.html` (preserving the 3 high-detail buildings already in `index.html` and all verified Phase 1–3, Full Polish, and FPS mouse-look systems with zero placeholders) and integrate all 6 pending gameplay mechanics from Section 5. Follow every rule in Sections 1, 2, and 6."*