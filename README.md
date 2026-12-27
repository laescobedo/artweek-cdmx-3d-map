# Art Week CDMX 2027 · 3D dark-and-gold map

Interactive 3D dark-and-gold map of Mexico City Art Week 2027 (February 3 to 8), presented by [Second Life of Solar](https://secondlifeofsolar.org).

- Live map: https://secondlifeofsolar.org/artweekcdmx/
- Draft 3D preview: https://6b30895bf750fbbe51efb78d--second-life-of-solar.netlify.app/artweekcdmx/

## What's in this preview

- `index.html`: the full Art Week map with an inline MapLibre GL JS v8 dark-and-gold style. It uses OpenFreeMap vector tiles (`https://tiles.openfreemap.org/planet`) and glyphs directly, with no remote style JSON.
- Warm gold 3D extruded buildings (`3d-buildings`, fill-extrusion) with viewport lighting, deep obsidian ground, and glowing terracotta pins.
- Compact terracotta pill labels with collision avoidance: fairs and the current Second Life of Solar venue on the opening view, all venue names once zoomed in, plus the hovered or selected venue.
- A 3D/2D toggle and neighborhood fly-to buttons (San Miguel Chapultepec, Roma Norte, Condesa, Juárez, Polanco).
- All original data and features: day filters, layer filters, search, popups, route planner and downloads.
- `assets/brand/slos-emblem.png`: the Second Life of Solar emblem used in the header.

## Run locally

Serve the folder over HTTP (the logo path is absolute, `/assets/brand/slos-emblem.png`) and open `/index.html`, or place `index.html` at `/artweekcdmx/index.html` as on the live site.

Map data © OpenStreetMap contributors, © OpenMapTiles, OpenFreeMap. Venue data: SIC México, Overture Maps, Art of NOMA.
