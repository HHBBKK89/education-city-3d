# Education City Explorer

An interactive 3D model of Education City in Doha, Qatar, made for a display stand: visitors tap around the campus on an iPad next to a 3D-printed model.

Open it: https://hhbbkk89.github.io/education-city-3d/

On an iPad, open that address in Safari, tap Share, then Add to Home Screen. Opened from the Home Screen icon it fills the screen, and it keeps working without Wi-Fi after the first visit.

## Files

- `index.html`: the whole model in one page (three.js r128 and all map data are inside it)
- `sw.js`: saves a copy on the device so the page opens offline
- `manifest.webmanifest`, `icon-*.png`: name and icon for the Home Screen

## Data and credits

- Building outlines, roads, paths and green areas: © OpenStreetMap contributors, under the Open Database License
- Extra building footprints: Google Open Buildings and Microsoft Global ML Building Footprints (via VIDA)
- Roof layouts were traced from Esri World Imagery and photographs
- 3D engine: three.js (MIT licence)

Sizes are real: 1 unit is 1 metre, heights included. The positions of the university name signs are estimates.
