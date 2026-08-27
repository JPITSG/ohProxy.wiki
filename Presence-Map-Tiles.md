# Presence Map Tiles

The `/presence` GPS history map needs background map tiles. Out of the box every browser fetches them straight from the public OpenStreetMap tile service - which means the tile provider sees each viewer's IP address, the deployment's Referer, and the exact tile-by-tile viewing pattern (including track playback, which traces a movement trail in real time).

ohProxy can instead serve those tiles itself. With the tile proxy enabled, the browser only ever talks to ohProxy, and a three-tier decider answers every tile request:

```
tile request
   │
   ├─ 1. RENDER   vector data primed locally?  render the tile in-process
   │              (Skia/WASM, OSM-inspired style, cached per style version)
   │
   ├─ 2. RASTER   previously cached raster tile on disk?  serve it
   │
   └─ 3. PROXY    fetch once from the public tile service, cache, serve
```

After the primer has covered your GPS history, everywhere you have actually been renders **entirely locally** - the sensitive viewing (your home area, playback scrubbing) produces zero outbound requests. Tier 3 only ever fires for places with no GPS history at all.

## The primer

A background worker (default: every 24 hours) reads every coordinate ever logged in `log_gps`, buffers each by a configurable radius (default 10 km), and downloads the vector map data for that coverage - zoom 0 through 15 - into `cache/mvt/`. Fetches are HTTP byte-range reads against a [PMTiles](https://protomaps.com/docs/pmtiles) archive (the Protomaps daily planet build by default), drip-fed with limited concurrency, and only for tiles not already stored - so after the initial run, daily runs only fetch newly visited areas.

Unlike bulk-downloading from the OSM tile servers (which their policy prohibits), PMTiles archives are built for exactly this kind of bulk access.

## Rendering

Tiles are rendered on demand (then cached) by an in-process renderer:

* **No native dependencies** - Skia compiled to WebAssembly (`canvaskit-wasm`), plus pure-JS MVT decoding. No external binaries, no GPU, works on any Node.
* **OSM-inspired style** - familiar colours (beige land, blue water, yellow/orange road hierarchy, grey buildings), so locally rendered tiles sit reasonably next to proxied OSM tiles at coverage edges.
* **Sharp at every zoom** - the data ceiling is z15; deeper zooms render by scaling the vector geometry (no raster blur), with line widths and label sizes following the display zoom.
* **Labels** - place names with collision handling, using a system TrueType font (DejaVu Sans by default).

Rendered tiles carry an `X-Tile-Cache` response header naming the tier that served them (`render-hit`, `rendered`, `raster-hit`, `miss`, `coalesced`), which pairs with the debug logging toggle for verifying behaviour.

## Data freshness

A small pill in the presence map's bottom-right corner shows how old the **oldest** map data currently on screen is (measured against the authoritative source for each visible tile - the vector tile a render derives from, else the cached raster copy):

```
[⟳ map data 24d old]
```

| Pill colour | Meaning |
|-------------|---------|
| Green | Everything on screen is within the configured `maxAgeDays` (default 30) |
| Red | At least one visible tile is older than `maxAgeDays` |
| Neutral grey | Nothing cached for this view yet ("map data …") or a manual refresh is in flight ("map data refreshing…") |

The label updates after every pan, zoom and tile load. Note it shows the *oldest* tile in view, so a single stale corner tile drives the colour.

The **refresh icon** on the pill's left marks all visible map data for renewal: the server backdates the area's tiles past the max age, immediately re-pulls vector sources via a one-off primer run (this works even when the periodic primer is disabled), and re-renders follow automatically. Cached raster tiles refresh the next time they are served. Each refresh also bumps a tile-URL epoch (`?e=N`), so browsers drop their long-cached tile copies on the next page load. While the renewal is pending the pill shows a neutral "map data refreshing…" (the backdating would otherwise read as an alarming "31d old" in red) and keeps re-checking every few seconds, turning green once fresh data has landed (typically seconds for vector-covered areas). If a marked tile never receives fresh data within a few minutes, the pill falls back to the honest stale age.

## Settings

Admin users configure everything under **System Settings → MAP TILES** (server group):

| Setting | Default | Meaning |
|---------|---------|---------|
| Proxy Map Tiles | off | Master switch. Off = browsers fetch tiles directly from OpenStreetMap exactly as before |
| Tile Debug Logging | off | One log line per tile request with the tier taken |
| Prime Vector Tiles | off | Enable the 24h background primer |
| Prime Radius (km) | 10 | Buffer around every visited coordinate |
| Prime Interval (ms) | 86400000 | How often the primer checks for new areas |
| Vector Tile Source | auto | `auto` = newest Protomaps daily build; or an explicit PMTiles URL (e.g. a self-built [planetiler](https://github.com/onthegomap/planetiler) archive) |
| Render Locally | on | Tier 1 on/off (with it off, requests fall through to the raster tiers) |
| Map Label Font | DejaVu Sans | TrueType font for map labels; labels are skipped if missing |

All tile routes require a logged-in user with GPS tracking enabled - the same gate as the presence map itself.

## Storage

| Path | Contents |
|------|----------|
| `cache/mvt/` | Raw vector tiles covering GPS history + radius (zero-length files mark tiles with no upstream data) |
| `cache/render/<styleVersion>/` | Rendered PNG tiles; regenerated automatically when the style version changes |
| `cache/tiles/` | Raster tiles cached from the public tile service (tiers 2/3) |

All three are excluded from version control. Since coverage is derived from GPS history, treat `cache/mvt/` with the same care as the location database itself.

## Attribution

The map data is © OpenStreetMap contributors (ODbL). The presence map shows this attribution bottom-right; when self-rendering, displaying it is a licence obligation, not just a courtesy.
