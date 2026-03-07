# NCEI (National Centers for Environmental Information) API Reference

> 🔓 **Auth:** None. No API key, no rate limits documented.

## Source Overview

- **Provider:** NOAA National Centers for Environmental Information
- **API Docs:**
  - Search Service: https://www.ncei.noaa.gov/support/access-search-service-api-user-documentation
  - Data Service: https://www.ncei.noaa.gov/support/access-data-service-api-user-documentation
- **Auth:** None required (no API key)
- **Rate Limit:** Not documented — no explicit limit mentioned
- **Formats:** JSON, CSV, SSV, PDF, NetCDF
- **Coverage:** Global — GHCN-Daily has 100,000+ stations worldwide

## Two APIs

NCEI provides two complementary REST APIs:

### 1. Search Service — Discover datasets and stations

```
GET https://www.ncei.noaa.gov/access/services/search/v1/datasets
GET https://www.ncei.noaa.gov/access/services/search/v1/data
```

**Parameters:**
- `dataset` — dataset identifier (e.g., `daily-summaries`, `normals-monthly-1991-2020`)
- `bbox` — bounding box: N,W,S,E
- `startDate` / `endDate` — ISO 8601 (YYYY-MM-DD or YYYY-MM-DDTHH:mm:ss)
- `keywords` — GCMD keywords
- `text` — free text search
- `available` — boolean, filter to datasets available via Data Service
- `limit` / `offset` — pagination

**Returns:** JSON with faceted results — station IDs, data type counts, keyword buckets.

### 2. Data Service — Retrieve actual data

```
GET https://www.ncei.noaa.gov/access/services/data/v1
```

**Parameters:**
- `dataset` — required
- `stations` — comma-separated station IDs (required for some datasets)
- `dataTypes` — comma-separated variable codes (case-sensitive)
- `startDate` / `endDate` — ISO 8601
- `bbox` — bounding box (alternative to stations)
- `format` — json, csv, ssv, pdf, netcdf
- `units` — `metric` or `standard`
- `includeStationName` — true/false
- `includeStationLocation` — true/false (adds lat/lon/elevation)
- `includeAttributes` — true/false (adds QC flags)

## Available Datasets (via API)

Confirmed available through the Data Service API:

| Dataset ID | Name | Temporal |
|------------|------|----------|
| `daily-summaries` | GHCN-Daily v3 | Daily, ongoing |
| `global-hourly` | GHCNh v1 (ISD) | Hourly, ongoing |
| `global-summary-of-the-month` | GSOM v1 | Monthly aggregates |
| `global-summary-of-the-year` | GSOY v1 | Annual aggregates |
| `normals-monthly-1991-2020` | 30-year monthly normals | Climatological |
| `normals-annual-1991-2020` | 30-year annual normals | Climatological |
| `normals-daily-1991-2020` | 30-year daily normals | Climatological |
| `normals-hourly-1991-2020` | 30-year hourly normals | Climatological |
| `normals-monthly-2006-2020` | 15-year monthly normals | Climatological |
| `normals-annual-2006-2020` | 15-year annual normals | Climatological |
| `normals-daily-2006-2020` | 15-year daily normals | Climatological |
| `normals-hourly-2006-2020` | 15-year hourly normals | Climatological |

Plus: ASOS 1-min/5-min, satellite CDRs, global marine.

## Live Test Results — 2026-03-06

### Station Discovery (Elbert area bbox: 39.3,-106.8,38.8,-106.0)

16 stations found in daily-summaries for March 2026:

| Station ID | Type | Notes |
|------------|------|-------|
| USW00093009 | ASOS | Leadville Lake Co Airport |
| USC00051071 | COOP | Buena Vista 2 S |
| USC00058064 | COOP | (Salida area) |
| USC00058184 | COOP | (Salida area) |
| USC00058501 | COOP | (Twin Lakes area) |
| USR0000CRED | RAWS | (Red Cliff area) |
| USR0000CTAY | RAWS | (Taylor Park area) |
| USS0006K04S-USS0006L14S | SNOTEL | 9 SNOTEL stations |

Note: USS-prefixed stations are SNOTEL — same data available via AWDB API with more variables.

### Daily Summaries — Leadville Airport (USW00093009, 3,031m)

```
GET /access/services/data/v1?dataset=daily-summaries&stations=USW00093009
    &dataTypes=TMAX,TMIN,PRCP,SNOW,SNWD,AWND&startDate=2026-03-01&endDate=2026-03-06
    &format=json&units=metric&includeStationName=true&includeStationLocation=1
    &includeAttributes=true
```

| Date | TMAX (°C) | TMIN (°C) | PRCP (mm) | Attributes |
|------|-----------|-----------|-----------|------------|
| 03-01 | 7.2 | -3.9 | 1.5 | QC flag: D |
| 03-02 | 8.3 | -6.7 | 0.0 (trace) | PRCP: T flag |

Only 2 days returned (Mar 1-2). Data latency is significant — today is Mar 6 and only data through Mar 2 is available. SNOW, SNWD, AWND not returned for this station/period.

### Daily Summaries — Buena Vista (USC00051071, 2,424m)

| Date | TMAX (°C) | TMIN (°C) | PRCP (mm) | SNOW (mm) | SNWD (mm) |
|------|-----------|-----------|-----------|-----------|-----------|
| 03-01 | 16.1 | 2.8 | 0.0 | 0.0 | 0.0 |
| 03-02 | 14.4 | -2.8 | 0.0 | 0.0 | 0.0 |
| 03-03 | 15.0 | -0.6 | 0.0 | 0.0 | 0.0 |

3 days returned. Lower elevation station (2,424m vs Elbert summit 4,401m).

### Climate Normals — Monthly (1991-2020)

Buena Vista 2S (2,424m) — temperatures in °F, precip in inches, snow in inches:

| Month | TMAX | TMIN | PRCP | SNOW |
|-------|------|------|------|------|
| Jan | 40.6 | 11.1 | 0.33 | 6.2 |
| Feb | 42.6 | 13.6 | 0.44 | 7.4 |
| Mar | 50.4 | 21.2 | 0.62 | 8.2 |
| Apr | 56.5 | 26.6 | 1.02 | 8.1 |
| May | 66.5 | 35.7 | 1.17 | 3.2 |
| Jun | 78.4 | 43.4 | 0.70 | 0.0 |
| Jul | 83.2 | 49.2 | 1.51 | 0.0 |
| Aug | 80.2 | 47.2 | 1.57 | 0.0 |
| Sep | 74.0 | 39.6 | 0.90 | 0.4 |
| Oct | 62.3 | 28.9 | 0.80 | 3.1 |
| Nov | 49.7 | 19.5 | 0.44 | 5.1 |
| Dec | 40.1 | 11.3 | 0.43 | 7.6 |

Leadville Airport (3,027m):

| Month | TMAX | TMIN | PRCP | SNOW |
|-------|------|------|------|------|
| Jan | 29.5 | 4.6 | 0.99 | 18.8 |
| Feb | 30.6 | 5.7 | 0.91 | 20.1 |
| Mar | 36.9 | 12.3 | 1.02 | 21.1 |
| Apr | 43.0 | 19.1 | 1.36 | 26.6 |
| May | 54.3 | 27.4 | 1.06 | 11.8 |
| Jun | 66.2 | 34.0 | 0.82 | 0.8 |
| Jul | 71.0 | 39.2 | 1.72 | 0.2 |
| Aug | 68.1 | 38.1 | 1.87 | 0.0 |
| Sep | 61.5 | 31.6 | 1.13 | 1.0 |
| Oct | 49.9 | 23.6 | 0.90 | 13.8 |
| Nov | 37.1 | 12.5 | 0.86 | 25.1 |
| Dec | 29.4 | 4.8 | 0.88 | 17.6 |

**Key observation:** Leadville (600m higher than Buena Vista) shows ~12°F colder TMAX and ~8°F colder TMIN in winter. March normal TMAX at Leadville is 36.9°F (2.7°C). Extrapolating the lapse rate to Elbert summit (4,401m, ~1,370m higher) would suggest roughly -9°C colder, putting March normal TMAX around -6°C at summit — consistent with our Open-Meteo model estimates.

### Hourly Normals — Leadville Airport

```
GET /access/services/data/v1?dataset=normals-hourly-1991-2020&stations=USW00093009
    &dataTypes=HLY-TEMP-NORMAL,HLY-DEWP-NORMAL,HLY-WIND-AVGSPD
```

**Result: Empty array.** Hourly normals not available for Leadville. Likely only available at first-order weather stations (major airports).

### Global Hourly (ISD) — Elbert Area

**Result: 0 records.** No global-hourly stations in the Elbert bounding box. The Leadville ASOS station appears in daily-summaries but not in global-hourly for this date range. Data latency or station classification issue.

## Comparison: NCEI vs Open-Meteo Historical API

| Capability | NCEI | Open-Meteo Historical |
|------------|------|----------------------|
| **Data type** | Station observations (ground truth) | Reanalysis model (ERA5, gridded) |
| **Auth** | None | None |
| **Rate limit** | Undocumented | 10,000/day |
| **Temporal coverage** | Varies by station (some back to 1800s) | ERA5 from 1940, ERA5-Land from 1950 |
| **Spatial coverage** | Station-based (sparse in mountains) | Any coordinate (gridded, 25km ERA5 / 11km ERA5-Land) |
| **Climate normals** | Official 30-year normals (1991-2020) | Compute from ERA5 archive |
| **Elevation handling** | Station elevation only | Elevation override parameter |
| **Data latency** | 2-4 days for daily summaries | ~5 days for ERA5 reanalysis |
| **Variables** | TMAX, TMIN, PRCP, SNOW, SNWD, AWND, etc. | 50+ variables including wind, humidity, radiation, soil |
| **Formats** | JSON, CSV, PDF, NetCDF | JSON |
| **QC flags** | Yes (attribute flags) | No (model output, inherently QC'd) |

### Where NCEI Wins

1. **Official climate normals** — the authoritative 30-year averages (1991-2020). These are the numbers cited in guidebooks, trail descriptions, and planning resources. Computing your own from ERA5 is possible but not "official."
2. **QC flags** — attribute codes indicate data quality (trace precipitation, estimated values, etc.)
3. **Station-level ground truth** — actual thermometer readings, not model estimates
4. **Historical depth** — some stations have 100+ years of records

### Where Open-Meteo Wins

1. **Any coordinate** — no need to find nearby stations. Critical for summit-level data where no stations exist.
2. **Elevation override** — can model conditions at 4,401m. NCEI stations near Elbert are at 2,424-3,031m.
3. **Hourly resolution** — ERA5 provides hourly data everywhere. NCEI hourly data is sparse in mountain areas.
4. **Richer variable set** — wind components, humidity, radiation, soil temperature, pressure levels
5. **Simpler API** — single endpoint, no station discovery step needed

## Assessment for Summit Intelligence

**Priority: Low-medium — valuable for one specific use case**

### Primary value: Climate normals for context

The killer feature is official 30-year climate normals. When a user asks "is this weather unusual for March on Elbert?", we need a baseline to compare against. Options:

- **NCEI normals** (Leadville, 3,027m): Official, authoritative, but 1,370m below summit
- **Open-Meteo ERA5** (any elevation): Can compute normals at summit elevation, but not "official"
- **Hybrid approach**: Use NCEI normals as the official baseline, note the elevation gap, and supplement with ERA5-derived estimates at summit elevation

### Not useful for:

- **Real-time or near-real-time data** — 2-4 day latency makes it useless for current conditions
- **Summit-level observations** — no stations above 3,031m in the Elbert area
- **Hourly data** — sparse/unavailable for mountain stations

### Recommendation

Use NCEI for:
- Pre-computed climate normals (monthly, daily) for "what's typical" context
- Historical station data for long-term trend analysis
- One-time data loads (normals don't change until the next decadal update)

Don't use NCEI for:
- Current conditions (use Open-Meteo, SNOTEL, NWS)
- Forecasts (use Open-Meteo, NWS)
- Summit-level estimates (use Open-Meteo with elevation override)

## API Quirks and Gotchas

- **No explicit rate limit documented** — but no API key either, so presumably they throttle by IP
- **Station ID formats vary by dataset** — daily-summaries uses `USW00093009`, global-hourly may use `72462093009` (WBAN prefix)
- **Data latency** — daily summaries lag 2-4 days behind real-time
- **Normals units** — returned in °F and inches even when `units=metric` is not specified; the normals dataset may not support unit conversion
- **Global-hourly requires station ID** — can't query by bbox alone (returns 400 error)
- **Search vs Data are separate APIs** — must search first to find station IDs, then query data
- **`+` in timezone offsets must be URL-encoded as `%2B`** — common gotcha
- **Attributes are comma-separated strings** — e.g., `"T,,D"` where T=trace, D=derived. Need to parse these.
- **Empty results return `[]`** not an error — no way to distinguish "no data" from "bad query" without checking
