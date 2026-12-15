# McMaster 3D Campus

Explore McMaster University in 3D: fly over campus, search buildings, and **walk around in first person**.

**Live:** https://omar9ll.github.io/mcmaster-3d-map/

Built with Three.js and OpenStreetMap data. No framework, no build step.

## Features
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
