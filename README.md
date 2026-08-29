# Ridgeline

Five browser tools for GPX files: **merge** tracks, **animate** a route as video, export **artwork** over your own photo, build a **poster** over a real map, and **convert** to other formats. Nothing is uploaded — every file stays on your device.

## The five tools

**1 · Merge GPX** — combine up to 10 files into a single valid `.gpx`. Choose whether stages stay distinguishable as separate segments, collapse into one continuous line, or remain separate tracks. Timestamps can be kept, removed, or rebased so consecutive stages run back to back.

**2 · Animate** — a marker runs the route with a live stats overlay, an elevation profile strip that fills in behind it, optional per-file captions, and free text that stays on screen. Export as WebM at up to 4K, including vertical 9:16.

**3 · Image** — the route as artwork on a transparent, solid, or **photo** background. Place it across the whole frame or in the top, middle or bottom third. Instagram and Story shapes included. PNG or SVG, with optional title, stats and free text.

**4 · Poster** — the route over a real map, framed with title, subtitle, labelled stats and free text, in three themes and four shapes. Export as PNG, or as SVG sized in real millimetres for A4, A3 or A2.

**5 · Convert** — GPX to GeoJSON, CSV or KML, or a cleaned GPX. Optional simplification on the way out.

## Languages

English and Spanish, switchable from the top right. The language is detected from your browser on first visit and remembered afterwards. Stat headings on posters follow the language — *Distance / Elevation gain / Time* become *Distancia / Desnivel positivo / Tiempo*.


## What is new in this build

- **Photo backgrounds** in the Image tab, with EXIF rotation handled so phone photos are not sideways, a darkening slider, and Instagram/Story/Square output shapes
- **Route placement** — whole frame, or the top, middle or bottom third
- **Track simplification** (Ramer–Douglas–Peucker) in Merge and Convert. 5–10 m typically removes 80–90% of points with no visible change; the slider shows the exact saving before you commit
- **Convert tab** — GeoJSON, CSV, KML, or a cleaned GPX
- **Print-ready SVG posters** sized in millimetres for A4, A3 and A2
- **Spanish and English**, with poster stat headings following the language
- **Multi-day trips** report time in days rather than a meaningless hour count, once the span passes 24 h and more than two files are loaded
- **Custom map style URL** alongside the three OpenFreeMap styles

## Poster preview

The preview is no longer a modal. It fills the map area with the panel still reachable, so you can edit the title, switch theme or toggle the time column and watch the poster update without closing anything.

**Progress is reported by stage** — *Preparing the map → Loading map tiles → Composing* — with an indeterminate bar. There is no percentage, because tile loading gives no honest way to compute one.

**The captured map is cached.** Text, theme, stat toggles and map intensity recompose from the cached bitmap in milliseconds, and refresh automatically as you type. Only changes that actually alter the capture — framing, shape, size, map style, or the files themselves — trigger a slower recapture.

**Capture happens off-screen.** The map is moved out of view rather than taking over the screen, since the progress indicator now tells you something is happening.

### Framing and zoom

**Framing slider** (0–75%) sets the space left around the route. At 50% the route fills half the frame; at 75%, a quarter.

This is applied as a zoom offset rather than `fitBounds` padding. Padding is applied per side, so 26% already consumed 52% of the frame and 50% left nothing at all — there was no way to go further. Zooming out has no such ceiling, and each halving of the route is exactly one zoom level.

**Use the map's current view** lets you frame by hand. A dashed rectangle on the live map shows exactly what the poster will capture — it always matches the poster's aspect ratio, so what you frame is what you get, even though the map and the poster are different shapes.

## Fixed in this build

**Poster text no longer collides with the divider rule.** The vertical layout used fixed constants for the title and subtitle heights, which stopped matching as soon as the shrink-to-fit changed the font size — so a long subtitle landed on top of the stats rule. Every element's position is now measured and computed once in `posterGeometry()`, and both the PNG and SVG renderers read the same numbers, so they cannot drift apart.

**New: "Include time" toggle** on the poster. Turn it off and the row shows only distance and elevation gain, automatically centred.


**Totals no longer include the gaps between files.** Distance, elevation gain and time were measured across all files concatenated into one array, so the straight-line jump from the end of one stage to the start of the next was counted as travel. With eight Portuguese coastal stages that inflated 398 km into 824 km. Every total is now measured per file and summed, and the running counters in the animation no longer jump at a file boundary. Reordering files can no longer change the total.

Note that **time is now the sum of each file's recorded span**, not the elapsed time from the first point to the last. Eight day-stages walked over two weeks report the hours actually walked, not two weeks.


**The route now renders on the overlay canvas, not as MapLibre layers.** Keeping GL sources and layers alive across style switches kept failing in real use — the route would silently stop drawing on the map. Since `map.project()` is reliable, the route is now drawn on the 2D canvas that already sits above the map, using the same projection the poster export uses. One renderer feeds the screen, the video export and the poster, so they cannot disagree, and nothing depends on the basemap's layer state. Long tracks are decimated for drawing only (never for measurement or export), so a 60,000-point track animates without stalling.


**The poster no longer depends on the basemap having drawn the route.** It now captures the route's exact screen coordinates with `map.project()` at capture time and draws the line itself on top of the map bitmap. If the map's own route layer fails to render for any reason, the poster is unaffected. As a side benefit the line weight is now consistent regardless of zoom, and in SVG posters the route stays true vector even though the basemap is an embedded bitmap.

**Long titles no longer overflow.** Poster titles shrink to fit, then wrap onto a second line, down to a floor of half the base size.

**HUD canvas sizing.** `paintLiveHud()` checked the canvas size only on first paint, so if the map settled at a different size afterwards the overlay rendered at the wrong resolution for the rest of the session. It is now checked every paint, and only reassigned when it actually changed (assigning `canvas.width` clears the canvas).


The route disappearing when you switched map style. `setStyle()` tears down every custom source and layer, and the old code listened only for `style.load` — which can fire before the new style is fully installed, so the re-added layers were discarded and the route vanished. Both `style.load` and `styledata` now funnel into one idempotent restore that checks `isStyleLoaded()` first.

## Deploy to GitHub Pages

1. Create a **public** repo at [github.com/new](https://github.com/new)
2. **Add file → Upload files** → drag in `index.html`, `README.md`, `.gitignore` → commit
3. **Settings → Pages → Source:** `Deploy from a branch`, branch `main`, folder `/ (root)` → Save
4. Live at `https://YOUR_USERNAME.github.io/YOUR_REPO` within a minute

## Shared behaviour

Files load once and every tool uses them. The list is drag-to-add, reorderable with ↑ ↓, and each file gets a colour matching its route on the map. Settings persist in `localStorage`.

**Merge order is the animation order** is the animation order and the drawing order — reordering files changes all four outputs.

## Tool reference

### 1 · Merge GPX

| Setting | Options | Notes |
|---|---|---|
| Track name | free text | Written to `<metadata><name>` and the track name |
| Structure | segments / continuous / separate tracks | Segments keep stages distinguishable inside one track. Continuous makes one unbroken line. Separate keeps each file as its own `<trk>` |
| Timestamps | keep / rebase / remove | Rebase shifts each stage so it starts where the previous one ended — useful when stages were recorded on different days but you want one continuous activity |
| Keep elevation | on / off | Off strips `<ele>`, making a much smaller file |

Output is GPX 1.1 with a `<bounds>` element, which most tools expect.

### 2 · Animate

| Setting | Options |
|---|---|
| Animation length | ≈5s – ≈80s |
| Caption hold | 0.5s – 6s |
| Camera follows marker | on / off |
| Live stats | on / off — distance, climb, elapsed |
| Elevation strip | on / off — hidden automatically when no file has elevation |
| Free text | any lines, positioned top-right, top-left or bottom-left |
| Resolution | screen size, 1920×1080, 1080×1920, 1080×1080, 1280×720, 2560×1440, 3840×2160 |
| Frame rate | 30 / 60 fps |
| Quality | 4 / 8 / 16 Mbps |
| Hold final frame | none / 2s / 4s |

**How resolution works:** `MediaRecorder` captures a canvas, and the map canvas is however big the map element is. Exporting at a chosen size means physically resizing the map, letting it re-render, recording, then restoring it. The map will visibly change shape during export — that is expected. 4K is heavy; drop to 1440p if it stutters.

### 3 · Transparent image

| Setting | Options |
|---|---|
| Format | PNG (bitmap) / SVG (vector) |
| Size | 1200 / 2000 / 4000 px longest side |
| Background | transparent / white / dark / cream |
| Line weight | fine / regular / bold |
| Start & finish dots | on / off |
| Single colour | on / off — ignores per-file colours |
| Text | stats toggle, optional title, free text block |

SVG ignores the size setting — it is vector, so it scales to any dimension without loss and is usually a fraction of the PNG's file size.

### 4 · Poster

| Setting | Options |
|---|---|
| Shape | portrait 2:3 / square / landscape 3:2 / vertical 9:16 |
| Size | 1600 / 2400 / 3600 px |
| Theme | light / cream / dark |
| Include map | on / off — off draws the route as clean vector art instead |
| Map style | Positron / Bright / Liberty |
| Map intensity | 15% – 100% — fades the basemap so the route dominates |
| Text | title, subtitle, free text, stats row |

Poster rendering temporarily resizes the map to capture it at full resolution, then restores. Use **Preview** to check before downloading; it is the same render, so what you preview is what you get.

## Limitations worth knowing

- **Video is WebM, not MP4.** That is what browsers record natively. Fine for Chrome, Firefox, Edge and most editors; Instagram and iOS Photos generally want MP4, so convert with HandBrake or `ffmpeg -i in.webm out.mp4`.
- **Keep the tab visible while recording or rendering a poster.** Browsers throttle background tabs, which stalls the capture.
- **Recording is realtime.** A 20-second animation takes 20 seconds, plus the hold.
- **Safari's `MediaRecorder` support is patchy.** Video export may fail there; everything else works.
- **Very large files** (100k+ points) work but the browser will labour.
- **Settings do not persist in private browsing** — `localStorage` is unavailable and the app carries on with defaults.

## GPX compatibility

The parser is built in rather than pulled from a library, and reads:

- Track points (`trkpt`) across multiple `trkseg` blocks
- Route points (`rtept`) when there is no track
- Waypoints (`wpt`) as a last resort
- GPX 1.0 and 1.1, any namespace, and files with no namespace declared
- Garmin, Strava and Wikiloc extension blocks are ignored safely

**Bad data is filtered, not trusted.** Points at exactly 0°,0° are dropped, as are single points that jump more than 100 km from their neighbours — one bad GPS fix otherwise stretches the map to a whole country. The status line reports how many were removed. Elevation gain ignores changes under 1 metre so jitter does not inflate the total.

## Troubleshooting

**Nothing happens when I pick a file** — check the status message at the bottom of the sidebar; it names the file and the reason.

**"not a GPX file"** — it is probably KML, TCX or FIT. Convert with GPSBabel or re-export as GPX.

**The map is zoomed way out and I cannot see my route** — a stray point was dragging the bounds. This is filtered automatically now; if it still happens, the status line will say how many points were removed.

**Elevation strip missing** — none of your files carry elevation. Some phone apps omit it.

**Map is blank** — tiles come from OpenFreeMap and need a connection. The route still draws over an empty background.

**Video blank or black** — the tab was backgrounded, or the browser lacks WebM recording. Try Chrome.

**Poster map looks washed out** — that is the intensity slider. Raise it toward 100%.

## Customising

Everything is in `index.html`. Constants at the top of the script block:

```js
const MAX_FILES     = 10;      // file limit
const BASE_DURATION = 20000;   // ms for one playthrough at 1x
const MAX_HOP_KM    = 100;     // outlier filter threshold
const PALETTE       = [...];   // per-file route colours
const STYLES        = {...};   // map style URLs
const THEMES        = {...};   // poster colour schemes
```

To add a map style, add an entry to `STYLES` and an `<option>` to `#posterStyle`. Any MapLibre style JSON works — MapTiler and Stadia offer more with a free API key. Do **not** point it at `tile.openstreetmap.org`; their usage policy forbids it for public apps.

## Tests

```bash
npm install jsdom
node test/parse.test.js     # GPX parsing, filtering, geo maths — 26 assertions
node test/merge.test.js     # merged GPX structure and validity — 27 assertions
node test/artwork.test.js   # projection, stats, SVG output — 21 assertions
```

All three extract functions directly from the shipped `index.html`, so they test the real code rather than a copy. Merged GPX output is re-parsed as XML to confirm it is well-formed.

## Credits

[MapLibre GL JS](https://maplibre.org/) for the map, [OpenFreeMap](https://openfreemap.org/) for tiles, GitHub Pages for hosting. GPX parsing, merging, animation, overlay rendering and all export paths are hand-rolled with no other dependencies.

## License

MIT.
