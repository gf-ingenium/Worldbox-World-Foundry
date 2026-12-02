# WorldBox World Foundry v0.2 — Compatibility Foundation

## What changed
- Imports a `.wbox` file by zlib/DEFLATE decompression followed by JSON parsing.
- Validates `tileMap`, `tileArray`, and `tileAmounts`.
- Reconstructs the row-wise run-length encoded tile grid.
- Displays the tile identifiers found in the imported save.
- Paints only palette indices already present in that save.
- Exports by replacing only `tileArray` and `tileAmounts` in a copy of the original JSON, then zlib-compressing it.
- Preserves all other JSON fields from the loaded save.
- Includes responsive interface, PWA manifest icons, and offline service worker.

## Important findings from the supplied sample
The supplied `map (28).wbox` is a zlib stream containing JSON. It has `saveVersion: 16`, metadata `width: 8`, `height: 8`, and 512 rows of terrain RLE. Each row expands to 512 cells, so the terrain grid is 512 × 512. These metadata dimensions and terrain-grid dimensions are different fields/meanings and must not be conflated.

`tileArray[y]` stores palette indices for runs in row y. `tileAmounts[y]` stores the corresponding run lengths. `tileMap[index]` maps each palette index to a tile identifier string. The sample has 128 palette entries, though entries 58–127 are repeated `mountains` strings. The known semantic identifiers occupy indices 0–57.

There is no separate numeric elevation array in this sample. Terrain elevation is represented by tile classes such as `hills`, `mountains`, `summit`, `soil_low`, and `soil_high`; this build does not invent a continuous native height field.

## Compatibility caution
The importer/exporter is based on one supplied version-16 sample. It validates the RLE structure and preserves unrelated fields, but a generated save has not yet been confirmed to load in the game. Always keep the original save and test the exported copy in WorldBox. The swatch colors are editor visualization colors, not canonical game hex colors. No claim is made that palette display colors equal the game's rendered colors.

## Run on Android
A PWA must be served from HTTPS (or localhost for development). It cannot be fully installed by opening `index.html` from a ZIP/file manager.
1. Extract this ZIP.
2. Upload the folder contents to a static HTTPS host (GitHub Pages is one free option for a public repository).
3. Open the HTTPS URL in Chrome on Android.
4. Chrome menu → Install app or Add to Home screen.
5. Open the installed app once while online so its service worker caches the application. Then it can launch offline.

## Current controls
- Open .wbox: choose a save file using Android's file picker.
- Tile brush: paint selected palette ID.
- Raise/lower class: converts between paired low/high soil and biome classes, hills/mountains/summit where the corresponding ID exists.
- Smooth classes: local majority smoothing.
- Pick tile: sample a tile from the map.
- Generate island: makes a simple procedural island using tile IDs from the loaded save.
- Export .wbox: emits zlib-compressed JSON with new RLE terrain rows.
- Project: downloads an editable `.wfp.json` snapshot.
