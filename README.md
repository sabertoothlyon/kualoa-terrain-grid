# Kualoa Terrain Grid

The KDLP elevation map as a playable level-design asset: raw terrain geometry, placeable low-poly Oʻahu foliage in the same color as the land, and a third-person ragdoll runner for experiencing the place at ground level.

Live: https://sabertoothlyon.github.io/kualoa-terrain-grid/

## Terrain

- The same `assets/dem.bin` used by [KDLP](https://github.com/sabertoothlyon/kdlp), imported without re-deriving or smoothing it.
- A 311 × 328 heightfield at 20 m cell spacing.
- Elevation range 0–689 m; the summit is Puʻu ʻŌhulehule.
- Grid, Solid, and Both display modes. Grid mode draws the actual east-west and north-south cell edges, without triangle diagonals.
- No land-cover coloring, roads, labels, signs, tours, boundary, pond treatment, or water. The land is neutral grey-green.

## Level designer

Place low-poly Oʻahu foliage assets on the terrain. Every plant uses the exact same color as the land, so the level reads as one sculptural material and form comes from silhouette, shading, and shadow.

Assets:

- Niu (coconut palm)
- Hala (pandanus)
- Koa
- Kukui
- ʻŌhiʻa
- Hau
- Tī
- Fern
- Grass

Tools:

- **Place** one asset by clicking/tapping the land.
- **Scatter** a brushful of the selected species.
- **Erase** plants inside the brush.
- Adjust brush size, undo, seed a starter grove, or clear the level.
- Placements autosave in the browser.
- Export/import the level as JSON.

Design camera: drag to orbit, right-drag/Shift-drag/two-finger drag to pan, scroll/pinch to zoom, WASD/arrows to move, Q/E for height, R to reset, T for top-down. Tap the minimap to jump.

## Third-person ragdoll runner

Tap **Run** (or press 2) to drop into the level at ground level.

- WASD/arrows or the touch joystick to run; Shift to sprint.
- Drag to orbit the third-person camera; scroll/pinch to change camera distance.
- Space or the Jump button to jump.
- F or the Ragdoll button to ragdoll / recover.
- Hard landings and fast runs down very steep slopes can trip the runner into a full verlet ragdoll with articulated limbs, terrain collision, and recovery.
- Tap the minimap in Run mode to teleport the runner there.
- Press 1 to return to Design mode.

## Data

Elevation: USGS 3DEP 1 m lidar DEM, project `HI_NOAAMauiOahu_2020_B20` (Oʻahu collected January–July 2023), U.S. public domain, via the USGS National Map ImageServer. KDLP aggregated the source to this 20 m game grid.

Grid registration in KDLP coordinates:

- West edge: -3521 m
- North edge: -3882 m
- Cell size: 20 m
- Columns × rows: 311 × 328

`assets/dem.bin` is gzip-compressed. After decompression it contains two 102,008-byte planes: low bytes followed by high bytes. Each signed 16-bit value is row-delta encoded; within each row, add the previous decoded height.

Three.js is vendored in `assets/three.min.js` under the MIT license.
