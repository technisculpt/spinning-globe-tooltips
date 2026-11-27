# Spinning globe with live tooltips (MapLibre GL)

A small free-stack demo: a vector globe that slowly spins, with hover tooltips, click or tap popups, and a side panel that lists the sensors currently in view, sorted by their live readings.

All readings are randomly generated demo data.

## Stack

- [MapLibre GL JS](https://maplibre.org/) 5.24.1 (BSD-3) with globe projection, bundled locally in `maplibre-gl.js` / `maplibre-gl.css`
- Country shapes from [Natural Earth](https://www.naturalearthdata.com/) via [world-atlas](https://github.com/topojson/world-atlas) 50m, converted to GeoJSON in `world.json`
- No API keys, no tile server, no build step

The map is drawn with WebGL at the screen's native pixel ratio, so it stays sharp at every zoom and on high-DPI phones.

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

(Opening `index.html` directly from disk won't load `world.json`, because browsers block `fetch` on `file://`.)

## Deploy to GitHub Pages

Push these files to a repo, then go to Settings → Pages → Deploy from branch → `main` / root.

## Want street-level detail?

Swap the bundled `world.json` for free vector tiles, such as OpenFreeMap. Set `style: 'https://tiles.openfreemap.org/styles/dark'` and call `map.setProjection({type:'globe'})` on `style.load`. The sensor layers and panel code stay the same.
