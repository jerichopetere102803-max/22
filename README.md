# Hinundayan Hazard & Evacuation WebGIS

## Included files
- `index.html` — semantic HTML5 page and Leaflet CDN links
- `style.css` — responsive layout, map sizing, legend and popup styling
- `script.js` — Leaflet map, two basemaps, layers, conditional symbols, popups and embedded GeoJSON data
- `data/hinundayan_spatial_data.csv` — raw tabular data
- `data/hinundayan_hazards.geojson` — converted GeoJSON FeatureCollection (45 point features)

## Run locally
1. Extract the ZIP file.
2. Open the extracted folder.
3. Double-click `index.html` (or right-click and choose your browser).

The GeoJSON data is embedded in `script.js`, so a local web server is no longer required. An internet connection is still needed for the Leaflet library and map tiles.

## Deploy to GitHub Pages
1. Create a **public** GitHub repository, e.g. `hinundayan-webgis`.
2. Upload the complete contents of this folder, preserving the `data/` directory.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. Wait for the Pages URL to appear. Open it and check the map, layer toggles, popups and browser console.
6. The GeoJSON is embedded in `script.js`, so GitHub Pages does not need to fetch the separate GeoJSON file. Keep the `data/` files in the repository as the project data-source copies.

## Use in CodePen
CodePen's normal HTML/CSS/JS editor does not automatically host a multi-file folder. Easiest route:
1. Create a new Pen.
2. Put the contents of `index.html`'s body (not the outer `<html>`, `<head>`, or script tags) into the HTML panel.
3. Put `style.css` in the CSS panel.
4. Put `script.js` in the JS panel. The GeoJSON is already embedded, so no separate data URL is required. Keep the CSV and GeoJSON files in the repository as source-data copies. If you prefer an externally hosted dataset instead, use the raw GitHub URL format:
   `https://raw.githubusercontent.com/YOUR-USERNAME/YOUR-REPO/main/data/hinundayan_hazards.geojson`
5. In Pen Settings → JavaScript, add Leaflet 1.9.4 as an external script; in HTML settings add the Leaflet CSS URL as an external stylesheet. Alternatively include the Leaflet CDN tags in the HTML panel.
6. Save and run. The GitHub Pages site remains the canonical deployed application.

## Data quality and safety limitations
- The supplied hazard coordinates are point indicators. They are not polygons and do not define the extent of flood or landslide zones.
- The source supplied `Low/Moderate` for landslide rows L04–L13. This project normalizes those to `Moderate` for consistent map styling while preserving the source interpretation in each feature's notes.
- Evacuation sites were supplied as Potential, Previously assessed, or Proposed. They are shown as blue facilities with the original status in the popup; none is represented as a confirmed safe shelter.
- Coordinate overlap is possible because several source records share a location. Markers may overlap; zoom in or temporarily toggle layers to inspect them.
- Verify coordinates, risk ratings, evacuation designation, capacity, accessibility, and operational status with the Hinundayan LGU/MDRRMO and authoritative agencies before using this map for real decisions.
