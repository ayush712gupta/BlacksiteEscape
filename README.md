# Blacksite Escape

![Blacksite Escape Cover](https://i.postimg.cc/dtV7cHNy/cover-landscape-1920x1080.png)

**Blacksite Escape** is a single-file, zero-dependency WebGL 3D tactical stealth-extraction roguelite FPS. Infiltrate three procedurally generated sub-zero black-sites, disable security relays quietly or loudly, breach the Blackbox Core, and sprint to extraction before Lockdown overwhelms you.

> Built in pure HTML5, WebGL, Canvas 2D, and synthesized Web Audio—no external textures, 3D models, audio files, or build steps required.

---

## Play Locally

1. Open `index.html` directly in Chrome, Edge, or any modern browser (or serve the folder over a local HTTP server for full Pointer Lock support).
2. Choose your primary firearm in **Armory** and difficulty (`Recon`, `Operative`, `Vanguard`).
3. Click **Deploy Run**.

---

## Core 3-Phase Loop

1. **Infiltrate:** Start at the South Extraction Pad with your selected primary and the suppressed **Wraith-9** sidearm. Stand near **Security Relays** to hack them silently (hold `E` to boost hack speed) or shoot their cores loudly to disable them fast. Open **Supply Safes** for Armor, Health, and Cryo-EMP charges.
2. **Breach the Core:** Once all sector relays (`1` / `2` / `3`) are offline, the **Blackbox Core** unlocks in the North Vault.
3. **Lockdown Escape:** Grabbing the Core triggers facility-wide **Lockdown** (`52s` / `48s` / `44s` timer), shifts the atmosphere into red alert, and unleashes pursuing squads from perimeter airlocks. Dash, freeze threats, and reach the South Extraction Pad before time runs out.
4. **Cyber-Augment Draft:** After extracting Sector 01 and Sector 02, pick **1 of 3 tactical augments** before advancing.

---

## Arsenal & Gadgets

| Weapon / Tool | Role | Notes |
| :--- | :--- | :--- |
| **VX-9** | Tactical Carbine | 30-round balanced rifle |
| **KESTREL-S** | Compact SMG | 42-round high fire-rate CQB |
| **RAIL-7** | Marksman Railgun | 12-round high-power beam, 65% Riot Shield pierce |
| **BREACHER-12** | Combat Shotgun | 8-round 7-pellet spread, 25% Riot Shield pierce |
| **WRAITH-9** | Suppressed Pistol | Always carried in Slot 2 (`3.5m` noise radius, 3.2× stealth headshot bonus) |
| **Cryo-EMP (`G`)** | Tactical Grenade | Freezes enemies solid (`2.8s`+) & disables Riot Shields |
| **Kinetic Dash (`Shift`)** | Mobility | Burst dodge & directional dash on cooldown |
| **Sonar Pulse (`V`)** | Recon | Scans enemies and Supply Safes through walls on the 2D HUD |

---

## Enemy Archetypes

- **Trooper:** Patrols lanes, investigates nearby gunshots/explosions, and flanks via BFS flow-field.
- **Shield Breacher:** Heavy ballistic shield blocks frontal body hits; counter by flanking, aiming over the shield rim, piercing, or freezing with Cryo-EMP.
- **Hunter Drone:** Hovering aerial unit that ignores low cover and flanks vertically.
- **Overwatch Sniper:** Locks on from long range with a visible red 2D targeting laser before firing.

---

## Sector Augments

- **Subsonic Baffles** — Suppresses your primary weapon (`3.5m` noise radius).
- **Cryo Overcharge** — +45% Cryo-EMP blast radius and +1.5s freeze duration.
- **Kinetic Capacitor** — Halves Dash cooldown and reloads 50% of active magazine on dash.
- **Depleted Slugs** — +30% headshot damage and 55% Riot Shield penetration.
- **Reactive Plating** — +45 Armor immediately and +12 Armor per elimination.
- **Servo Overclock** — +22% fire rate and +16% movement speed.
- **Deep-Scan Pulse** — Halves Sonar cooldown, extends scan to 5.5s, and adds +20% damage to scanned foes.

---

## Controls

### Desktop (Keyboard & Mouse)
- **Move:** `W` `A` `S` `D`
- **Look / Aim:** `Mouse` (or `Arrow Keys`)
- **Fire:** `Left Click` (or `F`)
- **Aim Down Sights:** `Right Click` or `Q`
- **Jump / Crouch:** `Space` / `C` (or `Left Ctrl`)
- **Kinetic Dash:** `Shift`
- **Sonar Pulse:** `V`
- **Boost Hack / Capture:** `E` *(proximity auto-progresses when nearby)*
- **Switch Primary / Pistol:** `1` / `2` / `Tab` / `Mouse Wheel`
- **Reload / Cryo-EMP:** `R` / `G`
- **Pause / Mute Audio:** `P` or `Esc` / `M`

### Mobile (Touch)
- **Move:** Left virtual stick
- **Look:** Drag right side of screen
- **Actions:** On-screen **Fire**, **Aim**, **Reload**, **EMP**, **Dash**, **Sonar**, and **1/2 Swap** buttons

---

## Technical Architecture

- **Single-File Delivery:** Complete game UI, shaders, procedural models, textures, and audio live inside `index.html` (~160 KB).
- **WebGL + Software Fallback:** Interleaved `[x, y, z, r, g, b, u, v]` static/dynamic buffers with vertex-baked directional lighting, distance fog, separate depth-cleared weapon viewmodel pass, and an automatic 2D software depth-buffer rasterizer fallback.
- **Procedural 2048×2048 Atlas (`bakeMaterials`):** Generates corrugated metal, hazard stripes, sector signage, ground snow, and pre-baked contact/cast shadows for every procedural layout.
- **Simulation & AI:** Fixed `1/90s` physics sub-stepping (consistent across 60Hz–165Hz displays), 3D ramp/platform elevation (`floorAt` / `hitRamp`), shared ray-AABB `hitBox` collision, and a single reverse-BFS `Int16Array` flow-field (`routes`) for squad navigation.
- **Synthesized Web Audio:** Generates gunshots, suppressed pops, shield ricochets, cryo blasts, sonar pings, hack ticks, footsteps, wind, and lockdown klaxons in real time from a single white-noise `AudioBuffer` and oscillators.
- **Portal Integration:** Includes non-blocking CrazyGames SDK v3 lifecycle hooks (`init`, `loadingStart`/`Stop`, `gameplayStart`/`Stop`, `happytime`) with graceful offline fallback.

---

## Repository Notes

- **`index.html`**: Main playable build (also the file to zip and upload for web portals like CrazyGames).
- **`BreachZero.html`**: Development source copy.
- Do **not** include `README.md` or promotional media folders inside your CrazyGames game `.zip`—upload only `index.html` at the `.zip` root.
