# McMaster 3D Campus

Explore McMaster University in 3D: real terrain, satellite imagery, 1,500+ buildings, an optional Google photoreal mode, and **a first-person walk mode**.

**Live:** https://omar9ll.github.io/mcmaster-3d-map/

Built with Three.js and OpenStreetMap data. No framework, no build step.

## Features
- **Real terrain** from AWS Terrain Tiles (Terrarium-encoded PNGs decoded in the browser); buildings, roads, trees and the walker all sit on the slope down to Cootes
- **Satellite imagery** (Esri World Imagery, zoom 18 ≈ 0.6 m/px) stitched into one texture and mapped onto the terrain with Web Mercator UVs; toggle to a stylised map look
- **Photoreal mode**: Google Photorealistic 3D Tiles via `3d-tiles-renderer`, re-oriented into the same local frame (bring your own Map Tiles API key, stored only in your browser)
- **Pitched roofs** (gabled/hipped/pyramidal/dome) from OSM `roof:shape`, with procedural roofs for houses; `building:part` support for towers on podiums
- **Street furniture**: 140+ street lamps that light up at night, benches, bike racks, bins and building entrances from OSM nodes
- **1,500+ buildings** extruded from OpenStreetMap footprints, including multipolygon buildings with courtyards (e.g. ABB); heights from `height` / `building:levels` tags
- **Materials and colours**: brick, limestone, concrete and glass palettes from `building:material`, with a procedural window texture that lights up at night
- **Roads and sidewalks as real-width ribbons** (by road class), dashed centre lines on main roads, plazas, parking lots, sports fields, the running track, woods and water
- **2,000+ trees**: mapped trees plus procedurally scattered forest, rendered with `InstancedMesh`
- **Walk mode (first person)**: WASD + mouse look (Pointer Lock), sprint, footprint collision via a spatial hash + point-in-polygon tests, live "near" building HUD and a rotating minimap
- Search (by code or name), click-to-select with camera fly-to, floating building labels, day/night

## How it works
1. `campus.json` is a compact export of an Overpass query for the campus bounding box: coordinates are projected to local metres (equirectangular around a centre point) and stored as 0.5 m integers (~430 KB, 1.6 MB → gzip ~110 KB)
2. Buildings: `THREE.Shape` (+ holes) → `ExtrudeGeometry`, with a roof/wall material split and shared materials
3. Roads/paths: polylines widened into triangle strips and merged into one geometry per style
4. Collision: building footprints are bucketed into a 40 m grid; each step tests nearby polygons and slides along the free axis

## Run locally
```bash
python3 -m http.server 8000   # open http://localhost:8000
```

## Roadmap
- A* walking directions between buildings with walk-time estimates
- Animated students moving between classes at class-change times
- Indoor floors for key buildings
