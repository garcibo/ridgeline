# Ridgeline

Four browser tools for GPX files: **merge** several tracks into one, **animate** a route as video, export **transparent artwork**, and build a **poster** over a real map. Nothing is uploaded — every file stays on your device.

## The four tools

**1 · Merge GPX** — combine up to 10 files into a single valid `.gpx`. Choose whether stages stay distinguishable as separate segments, collapse into one continuous line, or remain separate tracks. Timestamps can be kept, removed, or rebased so consecutive stages run back to back.

**2 · Animate** — a marker runs the route with a live stats overlay, an elevation profile strip that fills in behind it, optional per-file captions, and free text that stays on screen. Export as WebM at up to 4K, including vertical 9:16.

**3 · Transparent image** — the route as clean artwork on a transparent background, PNG or SVG, with optional title, stats and free text. For compositing over photos, printing, or stickers.

**4 · Poster** — the route over a real map, framed with title, subtitle, stats and free text, in three themes and four shapes. Map intensity is adjustable so the route stays the subject.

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
