# USDA AWDB REST API Reference (SNOTEL / SCAN / USGS)

**Source:** https://wcc.sc.egov.usda.gov/awdbRestApi
**OpenAPI spec:** https://wcc.sc.egov.usda.gov/awdbRestApi/v3/api-docs
**R package wrapper:** https://github.com/kbvernon/awdb
**Reviewed:** 2026-03-06
**Auth:** None required
**Rate limits:** Not documented (appears unrestricted)

## What It Is

The USDA Air-Water Database (AWDB) REST API provides access to data from SNOTEL (SNOwpack TELemetry), SCAN (Soil Climate Analysis Network), USGS, Bureau of Reclamation, and other federal/state monitoring networks. Primary value: real-time and historical snowpack, precipitation, and temperature data from mountain stations.

## Endpoints

### 1. Stations — `/services/v1/stations`

Returns station metadata. Supports filtering by state, network, and station triplet.

**Station triplet format:** `{id}:{stateCode}:{networkCode}` (e.g., `369:CO:SNTL`)

**Key parameters:**
- `stateCode` — two-letter state code
- `networkCode` — network filter (SNTL, SCAN, USGS, BOR, COOP, SNOW, etc.)
- `stationTriplets` — specific station(s), comma-separated

### 2. Data — `/services/v1/data`

Returns time series data for specified stations and elements.

**Required parameters:**
- `stationTriplets` — one or more station triplets
- `elements` — element codes (WTEQ, SNWD, TOBS, etc.) or `*` for all

**Optional parameters:**
- `duration` — HOURLY, DAILY, SEMIMONTHLY, MONTHLY, CALENDAR_YEAR, WATER_YEAR
- `beginDate` / `endDate` — date range (yyyy-MM-dd)
- `centralTendencyType` — NONE, ALL, MEDIAN, AVERAGE (for normals)

### 3. Forecasts — `/services/v1/forecasts`

Streamflow forecasts with exceedance probabilities.

### 4. Reference Data — `/services/v1/reference-data`

Code dictionaries for elements, durations, networks, states, units, etc.

## Networks in Colorado

| Network | Code | Description | Stations near Elbert |
|---------|------|-------------|---------------------|
| SNOTEL | SNTL | Automated snowpack monitoring | Many |
| SNOTEL Telemetry | SNTLT | Extended SNOTEL | Some |
| USGS | USGS | Stream gauges with weather | Several |
| Bureau of Reclamation | BOR | Reservoir monitoring | Several |
| Cooperative Observer | COOP | Manual weather stations | Several |
| Snow Course | SNOW | Manual snow surveys | Several |

## Stations Near Mt. Elbert (within 30 miles)

**Total Colorado stations returned: 4,388** (all networks)
**Within 30 miles of Mt. Elbert: 58 stations**

### Nearest SNOTEL Stations

| Triplet | Name | Elevation | Distance |
|---------|------|-----------|----------|
| 369:CO:SNTL | Brumley | 10,570 ft | 5.5 mi |
| 542:CO:SNTL | Independence Pass | 10,570 ft | 9.0 mi |
| 1281:CO:SNTLT | Cottonwood Pass | 11,670 ft | 15.9 mi |
| 547:CO:SNTL | Ivanhoe | 10,540 ft | 16.7 mi |
| 1101:CO:SNTL | Chapman Tunnel | 10,090 ft | 16.9 mi |
| 1141:CO:SNTL | Upper Taylor | 10,710 ft | 16.9 mi |
| 1326:CO:SNTL | Castle Peak | 11,510 ft | 21.6 mi |
| 938:CO:SNTL | Buckskin Joe | 11,160 ft | 24.3 mi |
| 485:CO:SNTL | Fremont Pass | 11,310 ft | 25.6 mi |
| 531:CO:SNTL | Hoosier Pass | 11,600 ft | 29.1 mi |

**Note:** No SNOTEL stations above ~11,700 ft near Elbert. Summit is 14,440 ft — a 2,700+ ft gap to the highest nearby station. This is why model-based elevation correction (Open-Meteo, meteoblue) is essential for summit conditions.

## Available Elements at Brumley SNOTEL (369:CO:SNTL)

### Hourly Elements
| Code | Unit | Description |
|------|------|-------------|
| TOBS | degF | Observed temperature |
| WTEQ | in | Snow water equivalent |
| SNWD | in | Snow depth |
| PREC | in | Accumulated precipitation |
| BATT | volt | Battery voltage |

### Daily Elements
| Code | Unit | Description |
|------|------|-------------|
| TAVG | degF | Average temperature |
| TMAX | degF | Maximum temperature |
| TMIN | degF | Minimum temperature |
| TOBS | degF | Observed temperature (at reading time) |
| WTEQ | in | Snow water equivalent |
| SNWD | in | Snow depth |
| SNDN | pct | Snow density (%) |
| PREC | in | Accumulated precipitation (water year) |
| PRCP | in | Daily precipitation increment |
| PRCPMTD | in | Month-to-date precipitation |
| PRCPSA | in | Precipitation since last snow adjustment |

## Live Test Results

### Daily Data (Mar 1-5, 2026)

**Brumley (369:CO:SNTL, 10,570 ft, 5.5 mi from summit):**

| Date | TAVG | TMAX | TMIN | SNWD | SWE | Precip |
|------|------|------|------|------|-----|--------|
| Mar 1 | 31.8°F | 41.9°F | 21.7°F | 25 in | 5.1 in | 7.5 in |
| Mar 2 | 33.8°F | 45.5°F | 22.5°F | 25 in | 5.1 in | 7.5 in |
| Mar 3 | 27.5°F | 39.0°F | 13.1°F | 24 in | 5.1 in | 7.5 in |
| Mar 4 | 22.6°F | 42.8°F | 9.0°F | 25 in | 5.0 in | 7.5 in |
| Mar 5 | 27.3°F | 42.1°F | 13.8°F | 24 in | 5.0 in | 7.5 in |

**Independence Pass (542:CO:SNTL, 10,570 ft, 9 mi from summit):**

| Date | TAVG | TMAX | TMIN | SNWD | SWE | Precip |
|------|------|------|------|------|-----|--------|
| Mar 1 | 31.1°F | 42.8°F | 23.4°F | 30 in | 7.4 in | 8.7 in |
| Mar 2 | 33.3°F | 45.5°F | 23.2°F | 29 in | 7.4 in | 8.8 in |
| Mar 3 | 26.1°F | 39.0°F | 12.9°F | 29 in | 7.4 in | 8.7 in |
| Mar 4 | 22.1°F | 41.0°F | 8.4°F | 28 in | 7.4 in | 8.7 in |
| Mar 5 | 27.7°F | 40.6°F | 14.7°F | 28 in | 7.4 in | 8.8 in |

### Hourly Data (Brumley, Mar 5 evening)

| Time | Temp | Snow Depth | SWE | Precip (accum) |
|------|------|-----------|-----|----------------|
| 19:00 | 26.8°F | 24 in | 5.1 in | 7.5 in |
| 20:00 | 24.4°F | 24 in | 5.1 in | 7.5 in |
| 21:00 | 26.1°F | 24 in | 5.0 in | 7.5 in |
| 22:00 | 24.1°F | 24 in | 5.0 in | 7.5 in |
| 23:00 | 25.3°F | 24 in | 5.1 in | 7.5 in |
| 00:00 | 24.3°F | 24 in | 5.0 in | 7.5 in |

### Key Observations

1. **PREC is cumulative** (water year total), not daily increment — need PRCP for daily precipitation
2. **Snow density** (SNDN) available: 20.8% at Brumley = relatively light snow
3. **SWE stable at 5.0-5.1 in** — no significant new snow accumulation this week at Brumley
4. **Independence Pass has 48% more SWE** (7.4 vs 5.0 in) — windward side of the range gets more precipitation
5. **Hourly temperature oscillations** visible (24-27°F range over 6 hours) — useful for freeze/thaw cycle detection
6. **No wind data from SNOTEL** — this is a significant gap. SNOTEL measures snow/precip/temp but not wind. Need other sources (Synoptic Data, NWS, Open-Meteo) for wind.

## API Quirks

- **No spatial query** — can't search by lat/lon radius. Must get all stations for a state/network and filter client-side.
- **Wildcard element query** — `elements=*` returns all available elements for a station
- **Station triplets must be URL-encoded** — colons become `%3A`, commas become `%2C`
- **PREC vs PRCP** — PREC is water-year cumulative, PRCP is daily increment. Easy to confuse.
- **Element names not returned** in data response when using wildcard — need reference data endpoint or station metadata for names
- **Hourly data availability** — not all elements have hourly resolution. TOBS, WTEQ, SNWD, PREC are hourly; TAVG, TMAX, TMIN are daily only.

## Comparison to Synoptic Data

| Feature | AWDB | Synoptic Data |
|---------|------|---------------|
| SNOTEL data | ✓ (primary source) | ✓ (aggregates SNOTEL) |
| Wind data | ✗ | ✓ (from RAWS, ASOS, etc.) |
| Spatial query | ✗ (filter client-side) | ✓ (radius search) |
| Networks | SNOTEL, SCAN, USGS, BOR | 400+ networks |
| SWE/snow depth | ✓ (primary) | ✓ (via SNOTEL) |
| Historical depth | Decades | 20+ years |
| Auth | None | Token required |
| Rate limits | Undocumented | Documented tiers |

**Verdict:** AWDB is the authoritative source for SNOTEL data (it's the USDA's own API). Synoptic Data aggregates SNOTEL alongside hundreds of other networks with better spatial querying. For Summit Intelligence, Synoptic Data may be sufficient as a single station-observation source, but AWDB is the fallback/verification source for snowpack-specific data (SWE, snow density, snow depth).

## Summit Intelligence Integration Notes

- **Snowpack conditions** — SWE and snow depth are critical for spring/early summer hiking (when will the snow melt?)
- **Snow density** — indicates snow type (light powder vs. heavy wet snow), affects postholing risk
- **Temperature at station elevation** — ground truth for validating model forecasts (Open-Meteo, meteoblue)
- **Freeze/thaw cycles** — hourly temp data shows when snow surface freezes (good for early morning starts) vs. softens (postholing risk)
- **No wind data** — must combine with other sources for complete conditions picture
- **Cumulative precipitation** — tracks water year totals, useful for drought/flood context
- **Historical normals available** — `centralTendencyType=MEDIAN` returns 30-year normals for comparison
