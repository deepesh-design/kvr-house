# KVR House — 3D walkthrough (handoff notes)

Interactive 3D model of **KVR House**, a G+1 residence on a 43′ × 51′ plot (road on the west), built
from the owner's floor-plan PDF (ground, first, terrace). Single-page three.js app.

- Live site: https://deepesh-design.github.io/kvr-house/ (GitHub Pages, `main` branch, root)
- Everything lives in `index.html` (~1,000 lines, inline CSS + JS). `models/family-5ft.glb` is the 5 ft family figure in the kitchen.
- Libraries load from jsDelivr, pinned to **three@0.147.0** (last version with `examples/js` UMD builds):
  `three.min.js`, `OrbitControls`, `RoomEnvironment`, `RoundedBoxGeometry`, `GLTFLoader`.
- A mirror of the page is also published as a private claude.ai artifact; it only serves
  .html/.json/.js etc. (no .glb) — that's why the model is glTF-JSON with an embedded base64 buffer.

## Coordinate system (important)
- 1 unit = 1 foot. **North = −X, South = +X, East = −Z, West = +Z (road/front)**, Y up.
- Geometry is authored in **plan-pixel coordinates** from the 40-dpi PDF render and converted:
  `fx(px) = (px − 111) / 16.65`, `fz(py) = (py − 129) / 16.65`. Plot spans px 111–827 × 129–978.
- Levels: `LV = {g: 1.5, f: 11.5, t: 21.5}` (plinth 1.5′, 10′ floor-to-floor, 0.5′ slabs).
- Stairs: U-shape, 22 risers (`RISE = 10/22`), stair box px x642–765, y390–595.

## Builders (top of the script)
- `box(g, x0,x1, y0,y1, z0,z1, mat, {col, cast, parent})` — feet; adds a collider unless `col:false`.
- `boxP(...)`, `planeP(...)` — same in plan pixels. `rbox` = rounded box. `cyl`, `plane` (world-UV tiled).
- `wall(level, px1,py1,px2,py2, openings, {out, h, base, mat})` — axis-aligned wall with openings
  `{a,b,t}` where `t` ∈ `d` door, `md` main door, `w` window (3′ sill), `tw` tall window (1′ sill),
  `v` ventilator, `sd` sliding door; `double`, `side`, `noShade` options. `out` = exterior side (±1) →
  exterior paint face, window grills and chajjas.
- Groups: `groups.site / g / f / t` (floor cutaway views hide upper groups).

## Plan variants (Layout dropdown)
- `VAR = 'p2' | 'p4' | 'p3'` while building puts meshes into `VG[VAR]` and tags colliders `c.v`.
  `setPlan(p)` toggles visibility; collision code skips colliders whose `c.v !== PLAN`. Default `p4`.
- Old Plan 1 (open NE corner, north + west doors) was removed at the owner's request.
- **Plan 2 · NE pooja** (`p2`) — pooja room in NE corner, NE doors removed, back door on east wall between
  pooja and kitchen, lobby open to kitchen.
- **Plan 2B · NE pooja cabinet** (`p4`) — Plan 2 without the pooja room (corner opens to the hall,
  ventilator becomes a window), movable 4′×2.5′×7′ pooja cabinet in the corner instead.
- **Plan 3 · pooja room, east door** (`p3`) — original pooja room, east door kept, north door removed; pooja room
  5′ × 4′ (front wall at px 309), door at its north (left in top view) end, wall-hung cabinet on the
  outside of the front wall, right of the door.
- Kitchen island (all plans): 4′×2′ cabinet + granite top, px 622–689 × 315–348, centre of the kitchen.

## Movable furniture
- `beginMovable(name, g, pivotPx, pivotPy)` … `endMovable()` captures meshes/colliders into a group.
  `applyMove(m)` applies `dx, dz, q` (quarter turns), `dy` (floor change); `blocked(m)` checks overlap.
- Movables: **Sofa** (cognac leather L with chaise, `lsofa`), **Dining set** (4 chairs, 6′×4′ zone),
  **Pooja cabinet** (`poojaCab`, Plan 2B only via `m.plan`), **Kitchen island**, **Person (5 ft)**.
- Arrange mode (drag in orbit view) and carry mode (walk view: Pick up / Rotate / Place, keys E / R).
  Positions persist in `localStorage` key `kvr-move-v1`; plan in `kvr-plan`; labels in `h3d-labels`.

## Navigation / UI
- Camera rules (owner's ask): buttons never move the camera. Floor cutaways and Arrange only toggle
  visibility; only Home and the view cube fly the camera. Wheel / trackpad two-finger scroll / pinch
  (ctrl-wheel, Safari gesture events) zoom toward the cursor (`zoomAt`); Shift+drag always pans.
- Walk in/out are animated (`camTrans`): walk lands ~6′ behind the orbit target on the chosen floor
  (`spawnAt`), facing the same way; Exit flies back to the saved orbit view (`orbitSave`).
- Arrange: drag follows the pointer freely (through walls), red box = no room, drop on a blocked
  spot reverts to the last free spot. No damping in Arrange; camera and object drags never overlap.
- Orbit: OrbitControls + left toolbar (Rotate / Pan / Zoom modes, +/−, Home), view cube with
  N/E/S/W compass ring (click = face that direction), Persp/Ortho toggle.
- Walk: WASD/arrows (+Shift run), drag to look; phones get on-screen ▲▼◀▶ + ↺ ↻ + Run.
  Toolbar in walk: Rotate = look, Pan = drag to move, Zoom = FOV. Collision via AABB colliders,
  step-up 0.95′, gravity. `spawn(k)` finds a free spot if blocked.
- Room labels per floor (toggle), floor cutaways (House / Ground / First / Terrace).

## Site
- Garden on the north strip (former parking): lawn, hedge, flower bed, stepping stones, A-frame
  swing, seated Buddha statue (primitives), lamps. Two cars parked on the road. Compound wall + gates.

## Assets / credits
- `models/family-5ft.glb`: family member made in Meshy (image-to-3D, Meshy 7.1 + 2K texture) from the
  owner's photo. Static, scaled to 5 ft at load, faces the hall; published with the owner's go-ahead.
- `models/mannequin.json`: old 6 ft "Mannequiny" figure (GDQuest, CC-BY 4.0), no longer loaded.

## Testing (what was used)
- Headless Chrome via Playwright with SwiftShader:
  `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --allow-file-access-from-files`.
  Copy index.html to a test file with CDN URLs rewritten to a local `node_modules/three` (0.147.0).
- A debug hook `window.__walk = {P, spawn, walk, keys, movables, camera, colliders, …}` was used
  in the working copy for scripted walks; it's stripped from the published `index.html`.
- Swiftshader is slow; animations use wall-clock time (not capped frame dt) so they complete.

## Pending / ideas from the owner
- Earlier Vastu suggestions not yet modelled: clockwise staircase option, ground-floor toilet door
  opening to the passage instead of the master bedroom, under-stair storage.
- Fridge is LG 60×71×164 cm in dark brown (`fridge()`), against the south wall by the stairs.
