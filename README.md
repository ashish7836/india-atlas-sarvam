# India Atlas — India Builds

A single-page, self-contained atlas of India's new, ongoing and proposed infrastructure, deep-tech and strategic projects.

**Live:** https://ashish7836.github.io/india-atlas-sarvam/

![India Atlas — dashboard](preview-dashboard.png)

## What it is

One HTML file with no build step, no CDN and no map tiles — open it anywhere, including offline.

- **820 projects** across **48 sectors**, 21 route corridors, 34 national programmes and 33 global offers
- **225 places** in search: states, cities and districts
- Status on every entry: operational, partly operational, under construction, proposed / approved
- **Dashboard**: status mix, biggest sectors, top states, sector tiles, defence deals by service, startups by field, tech radar, EV section, pipeline board, government labs, global offers
- **Map**: embedded India state outline, marker shape per sector group, glyph per sector, status badges, animated routes, clusters coloured by sector mix, state density shading, city labels, area/status/kind filters, shareable URLs
- **Update button**: copies a prompt that tells an assistant to research what changed, edit the data in place and republish

## Screenshots

| Dashboard | Map | Detail view |
| --- | --- | --- |
| ![Dashboard](preview-dashboard.png) | ![Map](preview-map.png) | ![Detail](preview-detail.png) |

## Data

All data lives in `window.DATA` inside `index.html`:

| Key | Contents |
| --- | --- |
| `items[]` | projects: `id, n, s (sector), st (status), lat, lon, stt (state), d, f[], t[]` |
| `routes[]` | corridors with `path: [[lat,lon],...]` |
| `programmes[]` | national programmes with no single location |
| `partners[]` | offers from other countries to co-develop, license or invest in India |
| `gazetteer[]` | searchable places |
| `sectors` | sector labels, groups, glyphs |

Data as of **15 December 2026**. Sources are official releases (PIB, ministries, Parliament answers, ISRO, RBI, state governments) with reputable reporting where no primary source exists. Coordinates are at city or site level, not exact project coordinates.

State outlines are a simplified public dataset, indicative only.

## Run locally

```
open index.html
```

## License

Content compiled from public sources for reference; verify before relying on any figure.
