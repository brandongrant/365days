# Plan: Rebuild 365days as a multi-source location-data visualization app

## Context

The existing `365days` app (this repo) produces a poster-size, year-long calendar visualization of a person's frequented places (home / work / others) plus inter-timezone trips. It was built around the now-defunct **Moves App** export format (`json/yearly/places/places_YYYY.json`).

The user wants the same visualizations but fed from a **mix** of personal-tracking exports they already have:

1. **Gyroscope** (gyrosco.pe) export — JSON / CSV timeline with named places + coordinates.
2. **Life Cycle** (iOS app) export — CSV / JSON of stays at named places with coordinates.
3. **GPX files** — raw GPS tracks from various mapping apps; lat/lon/time only, **no place names**, **no stay segmentation**.

Some data has place names; **all of it has coordinates**. The data spans multiple sources for overlapping time periods, so the adapter must merge/deduplicate.

We will build a **fresh static SPA in Vite + React + TypeScript + D3 v7** that:

1. Accepts drag-and-drop upload of files in any of the three formats (auto-detected).
2. Runs source-specific parsers, then a normalization + (for GPX) **stay-point detection** stage that turns raw points into named places.
3. Merges the resulting visits across sources, deduplicating overlapping stays.
4. Re-implements the original analyzer + place-picker + visualizer pipeline in modern code, matching the original poster output.

The original repo is preserved as a reference implementation; the new app lives in a sibling folder `poster/` inside this same repo on branch `claude/review-location-data-ghE4W`.

---

## Reference: how the original app consumes data

Concrete file/line evidence from the existing codebase that the new app must replicate:

- **Original input shape** (Moves API export): array of day objects each with `segments[]` whose entries carry `place.{id, name, type, location.{lat,lon}}` and `startTime`/`endTime` formatted `YYYYMMDDTHHmmssZ`. See `client/scripts/services/analyzer.js:120-166`.
- **Internal "place" shape** consumed by the visualizer: `{id, name, location:{lat,lng}, duration, atMidnight, logs:[{dateIndex,start,end}], count}` — see `analyzer.js:69-84` and `analyzer.js:154-165`. Note: internal field is `lng`, not `lon`.
- **Trip detection**: same-axis lat/lon distance > 6° between consecutive segments → record a trip (`analyzer.js:134-151`). The original then queries Google Timezone API to convert these into UTC-offset round-trips (`server/socketComm.js:21-58`).
- **Dataset feeding visualization**: `analyzer.getDatasetForVis()` returns `{period:{startDate,endDate,thisYearEndDate,rangeLabel,dayCount}, places:{home:[...],work:[...],others:[...]}, trips:[{startDateId,endDateId,destination,offsetDiff}]}`. See `analyzer.js:368-384`.
- **Visual rendering**: D3v3-driven SVG, A0/A1 portrait or landscape, day grid where each visit is a colored rectangle whose width/height encodes duration; bar charts of cumulative duration and visit count to the right. Implemented in `client/scripts/services/visualizer.js` (lines 25-403) and orchestrated by `client/scripts/controllers/vis.js`.
- **Entry flows**: `client/scripts/controllers/year.js` → `places.js` → `trips.js` → `vis.js`.

**Internal canonical types we will reproduce** (typed in `poster/src/analyzer/types.ts`):

```ts
type Segment = {
  id: string;                  // place ID (stable across visits)
  name: string;                // "Home", "Cafe Y", or "unnamed"
  semanticType: 'home' | 'work' | 'others';
  location: { lat: number; lng: number };
  startTime: Date;
  endTime: Date;
  source: 'gyroscope' | 'lifecycle' | 'gpx';   // for diagnostics & dedup
};

type Day = { date: string /* YYYYMMDD */; segments: Segment[] | null };
```

Everything downstream (analyzer port + visualizer port) consumes `Day[]` and is identical to the original logic.

---

## Multi-source adapter layer (`poster/src/adapter/`)

Each source gets its own parser → all parsers emit `Segment[]`; a merger sorts/clusters/dedupes them into the canonical `Day[]`.

```
poster/src/adapter/
  index.ts              # detectFormat(file) → which parser; main entry
  gyroscope.ts          # JSON / CSV → Segment[]
  lifecycle.ts          # CSV / JSON → Segment[]
  gpx.ts                # XML → raw points → stay-points → Segment[]
  stayDetector.ts       # cluster raw GPS points into stay segments
  merger.ts             # combine Segment[] from all sources, dedupe, group by day
  placeIndex.ts         # canonical place-ID assignment by spatial clustering
  *.test.ts             # vitest fixtures per parser
```

### Format detection

`detectFormat(file)` decides by extension + content sniffing:
- `.gpx` or starts with `<?xml ... <gpx` → GPX.
- `.json` containing `timeline` / `events` arrays with Gyroscope's known keys → Gyroscope.
- `.csv` / `.json` with Life Cycle's known column / key names → Life Cycle.
- Unknown → reject with a clear error in the upload UI.

Because we don't yet have sample files in hand, **the parser implementations will be finalized once the user provides one example file per source**. Field names below are based on documented exports and may need fine-tuning. The plan's structure does not change — only field-mapping constants do.

### Gyroscope parser (`gyroscope.ts`)

Gyroscope's export (typically a `.zip` containing JSON timeline files, or CSV) usually exposes events of `type: "place"` with `start_time`, `end_time`, `place: {name, latitude, longitude, type}`. Mapping:

| Gyroscope field            | Internal field                         |
|----------------------------|----------------------------------------|
| `place.name`               | `name`                                 |
| `place.latitude/longitude` | `location.lat/lng`                     |
| `start_time`,`end_time`    | `startTime`, `endTime` (ISO → `Date`)  |
| `place.type` ("home"/"work"/...) | `semanticType` (mapped)          |
| `place.foursquare_id` or `place.id` | `id`                          |

If `id` is missing we synthesize one from rounded lat/lng (see `placeIndex.ts`).

### Life Cycle parser (`lifecycle.ts`)

Life Cycle's CSV export includes columns roughly: `Place name, Latitude, Longitude, Start time, End time, Type` (sometimes a category like "Home", "Work", "Restaurant"). The JSON export wraps the same fields. Mapping is direct; types map to `home`/`work`/`others`.

### GPX parser + stay detector (`gpx.ts` + `stayDetector.ts`)

GPX has no concept of "place" — only `<trkpt lat lon><time>...</time></trkpt>` waypoints. We need stay-point detection:

**Algorithm** (standard Li/Zheng stay-point detection):
1. Parse all `<trkpt>` into `{lat, lng, time}` points, sorted by time.
2. Walk the points; for each point P, find the longest forward window where every later point Q satisfies `haversine(P,Q) ≤ DIST_THRESHOLD` (default **80 m**).
3. If the window's time span is `≥ TIME_THRESHOLD` (default **15 min**), emit a stay segment with:
   - `location` = mean of points in the window.
   - `startTime` = first window point's time, `endTime` = last.
   - `name` = `"unnamed"` (GPX has none).
   - `semanticType` = `'others'` initially.
   - `id` = synthesized via `placeIndex.ts` (see below).
4. Skip past the window's last point and continue.

Thresholds are exposed as constants and surfaced in the upload UI as an advanced "stay detection" tweak.

### Place ID unification (`placeIndex.ts`)

Same physical location may be visited many times across many files / sources, each with a different ID (or no ID). We must assign **one stable ID per real-world place** so the analyzer's `groupPlacesById` (`analyzer.js:69-84`) works.

Algorithm: spatial bucket — round each `(lat, lng)` to a grid cell (~50 m at the equator: 4 decimal places ≈ 11 m, use 3 decimals ≈ 110 m for tolerance), then assign the same ID to all visits in the same bucket. If a visit has a name, prefer keeping the most-frequent name within the bucket. Sources that already provide stable IDs (Gyroscope `place.id`, Life Cycle if present) override the spatial bucket assignment.

### Merger (`merger.ts`)

1. Concatenate `Segment[]` from every parsed file.
2. Sort by `startTime`.
3. **Deduplicate overlapping stays from different sources** (e.g., GPX track for the same hour as a Life Cycle "at home" stay): if two segments have the same place ID and time-window overlap > 50%, keep the one from the higher-priority source: **Life Cycle > Gyroscope > GPX** (named sources first, since GPX has no name).
4. Group by local-day (`YYYYMMDD`) into `Day[]`. Splits across midnight follow the same logic as `analyzer.js:22-36`.

---

## App structure (new code under `poster/`)

```
poster/
  index.html
  package.json
  vite.config.ts
  tsconfig.json
  src/
    main.tsx
    App.tsx
    adapter/                    # see above
    analyzer/
      analyzer.ts               # port of analyzer.js (pure TS, no Angular)
      analyzer.test.ts
      types.ts
    components/
      UploadStep.tsx            # multi-file drag-drop, format auto-detect
      PlacesStep.tsx            # pick home/work/others (Leaflet map)
      TripsStep.tsx             # confirm/edit auto-detected trips
      VisStep.tsx               # poster preview + Print/SVG export
      Stepper.tsx               # 4-step progress UI
    visualizer/
      Poster.tsx                # React wrapper that owns the SVG element
      drawGrid.ts               # day/hour grid lines + labels
      drawPlaces.ts             # colored visit rectangles
      drawBars.ts               # right-side duration & count bar charts
      drawTrips.ts              # trip lines + destination labels
      layout.ts                 # canvas sizing (A0/A1, portrait/landscape)
      colors.ts                 # palettes ported from visualizer.js
    state/
      store.ts                  # zustand store — single source of truth
```

No server. Pure static SPA — `vite build` outputs to `poster/dist/`.

---

## Algorithm port (`analyzer.ts`)

Direct line-by-line port of `client/scripts/services/analyzer.js`, keeping behavior:

- `getDuration(start, end, currentDate)` — clamp segments that span midnight, return minutes (`analyzer.js:22-36`).
- `toFormatForVis(t, currentDate)` — convert a timestamp to "minutes since midnight of currentDate", clamped 0–1440 (`analyzer.js:51-61`).
- `groupPlacesById` — sum durations / `atMidnight` / `logs` for the same place (`analyzer.js:69-84`).
- `getPlaceList(data)` — main pipeline (`analyzer.js:110-174`). Trip detection threshold (6°) preserved.
- `getPlaces(type)` — sort by `atMidnight` for home, by `duration` otherwise (`analyzer.js:180-198`).
- `getRoundTrips` / `setUserSelectedTrips` — port as-is (`analyzer.js:283-363`).

**UTC-offset replacement**: original used Google Timezone API on the server (`server/socketComm.js:21-58`). New app uses **`tz-lookup`** (offline IANA lookup from lat/lon) → `Intl.DateTimeFormat` → offset-in-hours. No network calls.

Replace lodash/Underscore + Moment with native ES + `date-fns`.

---

## Visualization port (`visualizer/`)

`visualizer.js` is ~400 lines of D3 v3 calls building one big SVG. Port strategy:

1. Translate D3 v3 → D3 v7 idioms (`d3.scale.linear()` → `d3.scaleLinear()`, etc.).
2. Wrap each major draw block in its own pure function `(svgSelection, data, layout)` — see file split above. Testable units instead of one monolith.
3. Render through React only at the SVG root level; D3 owns children inside ("React owns mount, D3 owns paint" pattern). Re-render on dataset change only.
4. Preserve constants: A0 = 3000×4000, A1 = halved (`visualizer.js:8-13`); palettes (home: warm pinks/oranges; work: cool blues/cyans; others: greys, see `visualizer.js:374-403`).
5. Export: render the same SVG into a `<a download>` blob and into print CSS — original used a separate `canvas.html` route; we collapse this into a "Download SVG" + "Print" button on the Vis screen.

---

## UI flow (matches the original 4-step wizard)

1. **Upload** — drag-drop one or many files; the panel shows per-file detected format + visit count + date range. After parse, summary like `"Loaded 2,341 visits from 7 files (Gyroscope ×3, Life Cycle ×1, GPX ×3) across 2023-01-04 → 2023-12-30."` Year / date-range picker driven by data min/max.
2. **Places** — three sub-steps: pick up to N home, work, others candidates. Leaflet map shows top-10 candidates as markers (mirror of `client/scripts/controllers/places.js:113-191`). Manual rename + merge-duplicates supported (the GPX-derived places will all be `"unnamed"` initially — user can rename here).
3. **Trips** — review auto-detected trips and confirm/edit (mirror of `client/scripts/controllers/trips.js`).
4. **Visualize** — render the poster, offer "Download SVG" / "Print".

---

## Critical files to modify or create

**Create (all under `poster/`):**

- `poster/package.json`, `vite.config.ts`, `tsconfig.json`, `index.html`
- `poster/src/adapter/{index, gyroscope, lifecycle, gpx, stayDetector, merger, placeIndex}.ts` + tests
- `poster/src/analyzer/{analyzer, types}.ts` + tests (port of `client/scripts/services/analyzer.js`)
- `poster/src/visualizer/{Poster.tsx, drawGrid, drawPlaces, drawBars, drawTrips, layout, colors}.ts` (port of `client/scripts/services/visualizer.js`)
- `poster/src/components/{UploadStep, PlacesStep, TripsStep, VisStep, Stepper}.tsx`
- `poster/src/state/store.ts`
- `poster/README.md` (how to dev/build, supported export formats, sample-file links)

**Reference (read-only from existing repo):**

- `client/scripts/services/analyzer.js` (data pipeline source of truth)
- `client/scripts/services/visualizer.js` (visual layout source of truth)
- `client/scripts/controllers/places.js` (place picker UX)
- `client/scripts/controllers/trips.js` (trip-edit UX)
- `client/scripts/controllers/vis.js` (rendering orchestration)

**Touch in repo root:**

- Add a one-paragraph pointer in root `README.md` to the new `poster/` app.
- `.gitignore` already excludes `node_modules`; add `poster/dist/`.

---

## Reused libraries

- **D3 v7** — replaces D3 v3.
- **Leaflet + react-leaflet** — replaces `angular-leaflet-directive`.
- **tz-lookup** — offline timezone lookup for trips (replaces Google Timezone API).
- **date-fns** — replaces Moment.js.
- **fast-xml-parser** — GPX parsing.
- **papaparse** — CSV parsing for Life Cycle / Gyroscope CSV exports.
- **zustand** — global store; replaces the `analyzer` Angular service singleton.
- **vitest** — unit tests.

---

## Verification

End-to-end test plan to run before declaring done:

1. **Per-parser unit tests** with the user-supplied sample files (one per source). Assert each emits a non-empty `Segment[]` with valid `lat/lng/startTime/endTime`.
2. **Stay-detector tests** (`stayDetector.test.ts`): synthetic GPX with a 30-minute static cluster + a moving leg; expect exactly one stay segment covering the static window.
3. **Merger tests**: two sources reporting overlapping stays at the same coords → exactly one segment kept, with the higher-priority source's name and ID.
4. **Analyzer regression test**: feed a fixture `Day[]` matching the original Moves shape into the ported `analyzer.ts` and snapshot `getDatasetForVis()`. Compare against a known-good snapshot derived from the original `analyzer.js` running on the same fixture.
5. **Trip detection test**: synthetic dataset with a >6° lon jump on day N → one trip with correct `from`/`to`/`date`.
6. **Visual smoke test**: load the user's real combined dataset, walk through all 4 wizard steps, eyeball the poster against the original `365days` reference visuals. Confirm: 365-cell day grid, home blocks span midnight, work blocks during work hours, trip lines on correct dates.
7. **Export test**: "Download SVG" → file opens identically in browser/Inkscape.
8. **Browser test**: `cd poster && npm run dev`; upload all sample files; complete all 4 wizard steps; zero console errors.

---

## Open items requiring user input before implementation

These should be resolved before coding starts; field-name guesses in this plan come from public documentation and may not match the actual exports.

1. **One sample file per source** (Gyroscope, Life Cycle, GPX). Critical — the field names in `gyroscope.ts` / `lifecycle.ts` need to be locked to the user's actual export schema (Gyroscope and Life Cycle have changed format over time).
2. **Date range of interest**: total span across all data, and the specific year(s) the user wants posters for.
3. **Stay-detection thresholds**: defaults are 80 m / 15 min; the user may want different values depending on tracking density (city vs. rural, etc.). Will be a tunable in the UI.
4. **Hosting**: SPA can be served from GitHub Pages, Netlify, or `vite preview`. Default to local-only until requested.
