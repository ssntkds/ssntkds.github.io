# Transit Diagram Project

Source of [ssntkds.github.io](https://ssntkds.github.io) — the personal site of map author **Timur Kushnarenko**.

## Current project: Zemljevid Slovenskih Železnic

An unofficial schematic map of Slovenia's passenger railway network
(2024/25 edition), designed on a 30° grid with geometry inspired by Stadler rolling stock.

The site shows the map in a **zoomable viewer** (self-hosted Leaflet, `vendor/`),
switches between public iterations (`v1` geographic → `v2` diagram → `v3` current),
and links full-resolution PNG downloads.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The landing page (HTML + CSS + JS, no build step) |
| `main_v1..v3.png` | Full-resolution map exports (also the download files) |
| `before.png`, `after.png` | Koper-region fragment for the comparison slider: the original map (`before`) vs. the author's diagram (`after`) |
| `img/` | Optimized web assets (WebP maps, train sprite, OG image, icons) |
| `vendor/` | Self-hosted [Leaflet 1.9.4](https://leafletjs.com) (BSD-2) |
| `favicon.svg` | Site icon |

## Conventions

- **Publishing a new map version:** export a 4960×4960 PNG as `main_vN.png`,
  generate a lossless WebP into `img/map-vN.webp`, add the entry to `VERSIONS`
  in `index.html` and to the version-history list, update the preload link.
- **Regenerating assets:** `python + Pillow` is enough
  (lossless WebP beats the PNG ~4× on flat-color maps):
  `py -c "from PIL import Image; Image.open('main_v3.png').save('img/map-v3.webp','WEBP',lossless=True,method=6)"`
- Keep full-res PNGs in the repo root — they are the canonical download files.

## Related projects

- **Koper bus network map** — in development (bus system of Koper, Slovenia).

## License

Site code: MIT. Map artwork © Timur Kushnarenko.
Unofficial project — not affiliated with or endorsed by Slovenske železnice.
