# McMaster 3D Campus Map

Interactive 3D map of McMaster University's campus in the browser. Live: **https://omar9ll.github.io/mcmaster-3d-map/**

Built with Three.js and live OpenStreetMap data. No build step, one HTML file.

## Features
- Pulls every campus building, footpath, road and green space from OpenStreetMap (Overpass API) and caches it locally
- Extrudes building footprints into 3D using OSM `height` / `building:levels` tags, with shadows
- Orbit, zoom and tilt; hover for names; click a building to highlight it and fly the camera there
- Building search (e.g. "ITB", "Mills") and a day/night toggle

## How it works
1. Overpass query for the campus bounding box (`way["building"]`, footways, roads, parks, water)
2. Lat/lon projected to local metres around a centre point (equirectangular)
3. Footprints turned into `THREE.Shape` → `ExtrudeGeometry`; paths drawn as `LineSegments`
4. Raycasting for hover/click picking; eased camera fly-to

## Run locally
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Roadmap
- Hand-curated building codes and heights
- A* walking routes between buildings with walk-time estimates
- Animated students moving between classes at class-change times
