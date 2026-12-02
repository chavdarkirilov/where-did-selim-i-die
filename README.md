# Istanbul–Edirne routes, 1515–1574 — interactive map

Interactive version of Maps 1 and 2 in *[ARTICLE TITLE]* ([AUTHOR], *Osmanlı Araştırmaları* [YEAR]).
Data and documentation: [ZENODO DOI].

## Publish on GitHub Pages
1. Create a public repository (e.g. `istanbul-edirne-routes`) and upload `index.html`, `README.md` and the folders `data/` and `tiles/`.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. After a minute the map is at `https://<user>.github.io/istanbul-edirne-routes/`.

Optional: connect the repository to Zenodo (Zenodo → GitHub → enable the repository), then make a GitHub *release*; Zenodo archives it with its own DOI.

## View locally
Browsers block `fetch` from local files; start a small server in this folder, e.g. `python -m http.server`, and open http://localhost:8000.

## Licences
Places and stops: CC BY 4.0. Relief tiles: derived from FABDEM (Hawker et al. 2022), CC BY-NC-SA 4.0. Rivers: drainage network derived from FABDEM (upstream area ≥ 100 km², script webmap_rivers_d8.py); lakes: Copernicus DEM Water Body Mask (Maritsa/Meriç river polygon removed). Optional base map: © OpenStreetMap contributors. Leaflet: BSD-2-Clause.
