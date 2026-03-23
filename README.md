# MC2 Create Races

Blender addon for creating race files (`.rac`) for **Midnight Club 2**.

**Author:** TEK Vito · **Version:** 6.0 · **Blender:** 5.1+ (tested on 5.1.0)

Video tutorial: https://www.youtube.com/watch?v=u2yTJfhfJZE

---

## Requirements

- **Blender 5.1+** or newer (tested on 5.1.0)
- **[mc2-map-toolkit](https://github.com/jtxredline/mc2-map-toolkit/releases)** — loads the city mesh into Blender (required for surface detection and visual reference)

---

## Installation

1. Build the city in Blender first using **mc2-map-toolkit**
2. Download `MC2_Create_Races.zip` from [Releases](../../releases)
3. **Edit → Preferences → Add-ons → Install from Disk…** → select the zip
4. Enable **MC2 Create Races**
5. Open **3D Viewport → N panel → "Path Tool"** tab

---

## Surface Detection

All object placement uses the active surface detection mode. Choose in the **📥 Import** panel:

| Mode | Description | Notes |
|---|---|---|
| **Camera Ray** *(default)* | Ray from viewport camera through cursor — objects land on whatever surface you're looking at | Works in tunnels, under bridges, on slopes. Recommended for LA and Paris |
| **Vertical Ray** | Ray straight down from above — always the topmost surface below cursor | **Not recommended for Tokyo** — elevated roads will attract objects away from ground level |
| **No Raycast** | No surface detection — objects placed at manual height only | Use for aerial props, floating objects, or when city is not loaded |

During any placement, **Shift+Scroll** (or **Ctrl+Scroll** for some operators) adds a height offset on top of the detected surface.

---

## Workflow Overview

```
Import Waypoints → Create Race → Place Player → Add Checkpoints
→ Add Opponents & Routes → Shortcuts → Traffic → Peds → Props → Export
```

---

## Panels

### 📥 Import & Race Settings

**Waypoints**
- Select city (Los Angeles / Paris / Tokyo), choose surface detection mode
- **Import Waypoints** — loads intersection network; raycasts each waypoint to terrain on import
- Repeated imports work correctly even after clearing and switching city

**Race Setup**
- Race name, type (`cp_ordered`, `cp_unordered`, `follow`, etc.), number of laps
- Race start time, countdown length, finished screen length
- **DontShowCountdown** — set manually, or triggers automatically when any Starter ped has `State = Start`
- **ActualHookman** — custom hookman name
- Player density A/B, follow max dist, follow countdown
- Pre-race camera (see below)

**Player Start**
- Click **Place Player Start** → move mouse → Scroll=rotate, Shift+Scroll=height → LMB=place
- Move / rotate `Player_Marker` in viewport anytime — syncs to export automatically

**Pre-Race Camera**
- Enable **Use Pre-Race Camera** → Place camera marker (Scroll=rotate, Ctrl+Scroll=height)
- Choose built-in animation from dropdown, or enter a custom animation name
- Or create a Blender camera animation (see Camera Animation below)

**Race Project Files**
- **Save .mc2race** / **Load .mc2race** — full race state as JSON (opponents, routes, checkpoints, traffic, peds, props, triggers, road states, TL settings)

---

### 📍 Waypoints

Display settings for the imported waypoint network:
- Height, cylinder radius, text label size, billboard mode (labels always face camera)

---

### 🔵 Checkpoints

Three-phase interactive placement:
1. Move mouse → Scroll=inner Ø → Ctrl+Scroll=Z offset → **LMB** to place
2. Scroll=outer Ø → **LMB** confirm
3. Scroll=height (±10) / Ctrl+Scroll (±1) → **LMB** confirm

After placement — edit inner/outer diameter, height, time bonus, arrow type/height directly in the panel. Cylinders update live.

Reorder checkpoints with ↑↓ arrows. Last checkpoint is always the finish line (orange).

---

### 🏎️ Opponents

**Placement:** Add Opponent → Scroll=rotate, Shift+Scroll=height → LMB=place

**Settings per opponent:**
- Car type, rotation, disabled at start, initial speed, throttle limit
- Is Cop — switches car model, enables cop behaviour (Ram, Nudge, Block, Alongside, RespawnCop)
- NonCompetitorAi

**Route**
- Click **New Route** / **Edit Route** → click waypoints in viewport → ESC to finish
- When editing, continuation correctly extends from the route's last node (not the last in the list)
- Route edges: probability, shortcut assignment
- **Branch edges** — create split routes with `Add Branch`
- **Edge at Start / Edge at End** — add terminal edges (-1 to first WP, or last WP to -1). "Edge at End" finds the true sink node of the graph, not just the last item in the list
- Copy route from another opponent

**Rubber Band** — min/max dist, throttle, speed

**Personality** — AttackCops, AvoidSST, Block, Fishtail, Rams, Burnout, EarlyStart, Nitro, SST, TurnConst, Handbrake, MaxBrake, SteerScalar, CarFriction, Sliding

**Car AI** — RedoStartCutOnLap, NumOfLaps + per-lap override table

**Pre-Race Path** — path nodes before the race starts (Scroll=Ø, Ctrl+Scroll=height). Available even without a route.

**Nitro Triggers** — draw two-point line (Shift+Scroll=height). Available even without a route.

> **Ctrl+LMB** on any opponent marker in viewport → full settings popup

---

### 🔀 Shortcuts

- Place nodes: Scroll=Ø, Ctrl+Scroll=height, LMB=place, ESC=finish
- **Ctrl+LMB** on placed node → interactive edit (move + resize)
- **Shift+LMB** on placed node → settings popup
- Each route edge can reference a shortcut ID

---

### 🚁 Helicopters

- Place start position: Scroll=rotate, Shift+Scroll=height
- Add path nodes: Scroll=rotate, Ctrl+Scroll=height
- Path type: StartToEndPath / LoopPath / ToAndFroPath
- Per-node speed and height offset

---

### 🚗 Traffic (Controlled Ambients)

- Place vehicle: Scroll=rotate, Shift+Scroll=height
- Draw path nodes: Scroll=rotate, Shift+Scroll=height
- **Trigger line** — draw two-point activation line (Shift+Scroll=height)
  - Player-triggered or opponent-triggered (specific opponent or any)
  - One trigger can activate multiple vehicles

---

### 🚶 Peds (Controlled Pedestrians)

- 14 pedestrian models including 6 starter models
- **Is Starter** — auto-sets model to starter, State=Start, Loop=off
- States: Start, Celebrate, Standing, Walking, DrawGun, WaveOff (available states depend on model)
- Place: Scroll=rotate, Shift+Scroll=height
- Path nodes: Scroll=rotate, Shift+Scroll=height
  - Smart defaults: all non-last nodes → Walking/idle=0; last node → Standing/idle=120 (starters); all → Walking (non-starters)
- **Trigger Controlled** (Event 35):
  - **Line trigger** — draw two-point line; player-triggered or per-opponent
  - **Timer trigger** — activate at specific race time + delay

---

### 🏗️ Props (Bangers)

- Searchable browser with 2-column grid — finds props from city `.prop` collections
- Scroll=rotate, Shift+Scroll=height, LMB=place
- Move / rotate in viewport anytime — position syncs to export

---

### 🚦 Traffic Lights

- Load / clear TL controls from bundled `.aib` files
- Per-control line triggers (Event 19) and timer triggers
- Sequence editor per traffic light group

---

### 🛣️ Roads

- Load road network from city data
- Toggle roads open/closed
- Jump to any road in viewport
- Mass close roads by pattern

---

### ⚡ Triggers

Overview of all placed triggers across the race:
- Nitro triggers (per opponent)
- Traffic triggers (ambient activation)
- Ped line triggers and timer triggers (Event 35)
- Fly-to button to navigate viewport to any trigger
- **Ctrl+LMB** on any trigger line in viewport → settings popup

---

### 📤 Export

- **Save .rac** — writes to `{save_path}/tune/race/{city}/`
- **Export to Clipboard** — copy raw `.rac` text
- **Save .mc2race / Load .mc2race** — full project save/restore
- **Reset Race** — clears all objects and data

---

### 🔍 Visibility

Toggle visibility per group: Waypoints, Opponents, Checkpoints, Shortcuts, Helicopters, Traffic, Peds, Props, Traffic Lights, Roads, Triggers.  
**Show All / Hide All** buttons.

---

## Camera Animation

Create a custom pre-race camera animation and export it to the MC2 binary `.anim` format:

1. In the Import panel (after placing a camera marker), find **Create Camera Animation**
2. Click **① Create Camera** — a Blender Camera object `CPE_PreRaceCamera` is created
3. **② Animate** — go to frame 0, press **I → LocRot**, move/rotate, next frame, I again. Repeat.
4. **③ Set export options** — animation name, output folder, frame range
5. Click **④ Bake & Save .anim** — samples at 30fps, converts coordinates, writes binary file

The animation is automatically set as the race's camera animation on export.

**Format notes:**
- Header: 4 bytes pad + num_frames (i32) + 6 channels (i32) + 5 bytes unk = 17 bytes
- Each frame: 6 × float32 — (game_x, game_y, game_z, rot_x, rot_y, rot_z)
- Coords are relative to CameraNode PosDir; rotation correction: pitch−90°, roll−180°, reorder XZY

---

## Coordinate System

```
Blender  →  Game:   gx = −bx,   gy = bz,   gz = by
Game     →  Blender: bx = −gx,  by = gz,  bz = gy
```

All conversions are handled automatically by the addon.

---

## Controls Reference

| Action | Control |
|---|---|
| Place object | LMB |
| Rotate (most objects) | Scroll ↑↓ |
| Height offset above surface | Shift+Scroll |
| Height (camera, checkpoints, pre-race nodes, SC nodes) | Ctrl+Scroll |
| Cancel placement | ESC or RMB |
| Open settings popup | Ctrl+LMB on object |
| Node interactive edit | Ctrl+LMB on SC/pre-race node |
| Node settings popup | Shift+LMB on node |
| Fly viewport to waypoint | 🔍 button next to waypoint |
| Fly viewport to trigger | 🔍 button next to trigger |
| Select object → panel scrolls to it | Click object in 3D viewport |

---

## Export Format

The addon exports `.rac` (race) and `.rinf` (race info) files.

**Key sections in the `.rac`:**

| Section | Description |
|---|---|
| `RaceType` | Race type string |
| `PlayerPosDir` | Player start position and direction |
| `numCheckpoints` | Checkpoint array |
| `numOpponents` | Opponents with routes, edges, pre-race paths, rubber band, personality |
| `NumTriggers` | Nitro triggers (Event 15), ambient triggers (Event 10), TL triggers (Event 19), ped triggers (Event 35) |
| `NumTimerTriggers` | TL timer triggers + ped timer triggers |
| `numControlledAmbients` | Traffic vehicles with paths |
| `NumPreRaceCameras` | Camera node with animation name |
| `numControlledPeds` | Peds with path nodes |
| `numBangers` | Props with position, rotation |
| `DontShowCountdown` | Optional — auto-added when Starter ped has State=Start |
| `ActualHookman` | Optional custom hookman |

---

## File Structure

```
MC2_Create_Races/
├── __init__.py         Main: all operators, panels, depsgraph sync, register
├── properties.py       All PropertyGroup data structures
├── export_builder.py   .rac text generation, save/load operators
├── utils.py            Materials, geometry helpers, raycast (3 modes), coord conversion
├── constants.py        Car lists, race types, model lists, limits
├── translations.py     EN/RU strings, t(), draw_hints(), _panel_header()
├── bangers.py          Props (Bangers) system
├── camera_anim.py      Pre-race camera animation (.anim export)
├── roads.py            Road network import and management
├── traffic_lights.py   Traffic light controls and triggers
├── *.aib               Traffic light data (LA, Paris, Tokyo)
└── *_over.json         Waypoint network data (LA, Paris, Tokyo)
```

---

## Troubleshooting

**Objects snap to elevated roads instead of ground (Tokyo)**  
→ Switch Surface Detection to **Vertical Ray** or **No Raycast** in the Import panel.

**Waypoints stay at height 50 after import**  
→ The city mesh must be loaded before importing waypoints. Build it with mc2-map-toolkit first.

**Waypoints at correct height on first import but wrong on second import**  
→ Fixed in v6.0. Imports always use start_z=50 regardless of waypoint_height state.

**Objects placed at z=0 instead of surface**  
→ Check that the city mesh is visible (not hidden). Try switching to **Camera Ray** mode and look directly at the ground when placing.

**Blender lags during object placement**  
→ Avoid the "temporarily hide objects" approach — it was removed in v6.0. If lag persists, reduce the number of visible objects via the Visibility panel.

**Ctrl+Scroll doesn't change checkpoint height**  
→ Fixed in v6.0 (`_z_manual` flag). After first Ctrl+Scroll the auto-raycast stops overriding it.

**"Edge at End" adds edge from wrong waypoint**  
→ Fixed in v6.0. The operator now finds the true graph sink (no outgoing edges) instead of the last item in the list.

**Pre-race path / nitro triggers unavailable without a route**  
→ Fixed in v6.0. Both are now always available for the active opponent regardless of route state.

**Game crashes loading the race**  
→ Check that all route waypoint intersection numbers exist in the selected city. Wrong city → invalid intersections.

---

*For the Midnight Club 2 modding community.*
