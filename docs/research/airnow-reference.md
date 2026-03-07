# AirNow API Reference

> ⚠️ **Usage limit:** 500 requests/hour per API key. Resets on the hour.
> 🔑 **Auth:** API key via query param `API_KEY=`. See `.env` → `AIRNOW_API_KEY`

## Source Overview

- **Provider:** U.S. EPA via AirNow program (airnow.gov)
- **API Docs:** https://docs.airnowapi.org (login required)
- **Auth:** API key required (free account)
- **Rate Limit:** 500 requests/hour per key
- **Formats:** JSON, CSV, XML, KML
- **Coverage:** US, Canada, Mexico — 2,500+ monitoring stations, forecasts for 500+ cities

## API Key

See `.env` → `AIRNOW_API_KEY`

## Endpoints

### 1. Current Observations by Lat/Lon

```
GET https://www.airnowapi.org/aq/observation/latLong/current/
```

**Inputs:**
- `latitude` / `longitude` — decimal degrees (required)
- `distance` — miles, fallback search radius if no reporting area matches (optional)
- `format` — application/json, text/csv, application/xml
- `API_KEY` — required

**Outputs per pollutant:**
- `dateObserved`, `hourObserved` (LST), `localTimeZone`
- `reportingArea`, `stateCode`, `latitude`, `longitude`
- `parameterName` — O3, PM2.5, PM10
- `aqi` — numeric AQI value (peak across monitors in reporting area)
- `categoryNumber` / `categoryName` — 1-7 (Good → Hazardous → Unavailable)

**Notes:**
- Returns reporting area data, not individual monitor data
- AQI is the peak value across all monitors in the reporting area
- Observations update hourly, generally available 10-30 min past the hour

### 2. Forecast by Lat/Lon

```
GET https://www.airnowapi.org/aq/forecast/latLong/
```

**Inputs:**
- `latitude` / `longitude` — decimal degrees (required)
- `date` — yyyy-mm-dd, omit for current forecast (optional)
- `distance` — miles, fallback search radius (optional)
- `format`, `API_KEY`

**Outputs per pollutant per forecast day:**
- `dateIssue`, `dateForecast`
- `reportingArea`, `stateCode`, `latitude`, `longitude`
- `parameterName` — O3, PM2.5
- `aqi` — numeric (-1 if only categorical forecast available)
- `categoryNumber` / `categoryName`
- `actionDay` — boolean, indicates unhealthy air quality expected
- `discussion` — narrative text from forecaster (may be empty)

**Notes:**
- Forecasts are issued by local agencies, not all areas have them
- Coverage varies: 1-6 days ahead, seasonal in some areas
- May include only category (Good/Moderate) without numeric AQI

### 3. Observations by Monitoring Site

```
GET https://www.airnowapi.org/aq/data/
```

**Inputs:**
- `bbox` — bounding box: minX,minY,maxX,maxY (required)
- `startDate` / `endDate` — UTC datetime, e.g. 2014-01-01T13 (optional, defaults to last hour)
- `parameters` — comma-separated: ozone, pm25, pm10, co, no2, so2
- `monitorType` — 0=permanent (default), 1=mobile, 2=both
- `dataType` — A=AQI, C=concentrations, B=both
- `verbose` — 1 adds site name, agency, AQS ID
- `includerawconcentrations` — 1 adds raw hourly instrument readings
- `format`, `API_KEY`

**Outputs per monitor per hour:**
- `Latitude`, `Longitude`, `UTC` (datetime)
- `Parameter` — OZONE, PM2.5, PM10, CO, NO2, SO2
- `Concentration` — NowCast for O3/PM2.5/PM10; raw for CO/NO2/SO2
- `Unit` — PPB, UG/M3
- `RawConcentration` — raw instrument reading (if requested)
- `AQI`, `Category`
- `SiteName`, `SiteAgency`, `AQSID`, `FullAQSID` (if verbose)

**Notes:**
- This is the only endpoint that returns individual monitor data
- Supports historical queries (date range)
- Ozone NowCast data missing prior to July 26, 2019 due to methodology change
- -999 indicates missing/invalid readings

### 4. File Products (Bulk Data)

Not tested via API, but documented in FAQ:
- `reportingarea.dat` — updated 2x/hour at :55 and :25, contains current obs + forecasts
- `cityzipcodes.csv` — zip-to-reporting-area mapping, updated daily
- Hourly/Daily data value files available on files.airnowtech.org
- Recommended for database population instead of looping web service calls

## Live Test Results — 2026-03-06

### Current Observations (Mt. Elbert area → Aspen reporting area)

```
GET /aq/observation/latLong/current/?latitude=39.0639&longitude=-106.4453&distance=150
```

Nearest reporting area: **Aspen, CO** (39.19, -106.82)

| Parameter | AQI | Category |
|-----------|-----|----------|
| O3        | 31  | Good     |
| PM2.5     | 6   | Good     |
| PM10      | 2   | Good     |

Hour observed: 17:00 MST

### Forecast (Mt. Elbert area)

```
GET /aq/forecast/latLong/?latitude=39.0639&longitude=-106.4453&distance=150
```

Reporting area: **Aspen, CO**

| Date       | Parameter | AQI | Category | Action Day |
|------------|-----------|-----|----------|------------|
| 2026-03-07 | O3        | -1  | Good     | false      |
| 2026-03-07 | PM2.5     | -1  | Good     | false      |
| 2026-03-08 | O3        | -1  | Good     | false      |
| 2026-03-08 | PM2.5     | -1  | Good     | false      |

Notes: AQI = -1 means only categorical forecast available (no numeric value). No discussion text provided. 2-day forecast horizon for this area.

### Monitoring Site Observations (Elbert bounding box)

```
GET /aq/data/?BBOX=-106.8,38.8,-106.0,39.3&parameters=ozone,pm25,pm10&dataType=B&verbose=1
```

**Result: Empty array** — no monitoring stations within the immediate Mt. Elbert bounding box. Nearest monitors are in the Aspen reporting area.

## Cross-Source Comparison: AirNow vs Open-Meteo Air Quality

### Same location, same hour: 2026-03-06 17:00 MST, near Mt. Elbert

| Metric | AirNow | Open-Meteo |
|--------|--------|------------|
| O3 AQI | 31 | 46 |
| PM2.5 AQI | 6 | 21 |
| PM10 AQI | 2 | 6 |
| Overall/Composite AQI | not provided | 46 |
| Data source | Ground monitors (Aspen) | CAMS global model (11km grid) |

AQI values differ because AirNow uses actual monitor readings while Open-Meteo uses the CAMS atmospheric chemistry model. Neither is "wrong" — they measure different things (point observation vs. gridded model estimate).

### Feature Comparison

| Capability | AirNow | Open-Meteo Air Quality |
|------------|--------|------------------------|
| **Data source** | Ground monitors (EPA network) | CAMS model (Copernicus) |
| **Auth** | API key required | None |
| **Rate limit** | 500/hour | 10,000/day |
| **Pollutants** | O3, PM2.5, PM10, CO, NO2, SO2 | O3, PM2.5, PM10, CO, NO2, SO2 |
| **AQI** | US AQI per pollutant | US AQI + European AQI per pollutant |
| **Composite AQI** | No | Yes (overall US AQI) |
| **Concentrations** | Via monitoring site endpoint only | Always (µg/m³) |
| **UV Index** | No | Yes (+ clear sky UV) |
| **Pollen** | No | Yes (7 types: alder, birch, grass, mugwort, olive, ragweed + more) |
| **Dust** | No | Yes |
| **Aerosol optical depth** | No | Yes |
| **Forecast horizon** | 1-6 days (varies by area) | 5 days |
| **Temporal resolution** | Hourly obs, daily forecast | Hourly (obs + forecast) |
| **Spatial resolution** | Reporting areas (~county-level) | 11km grid (CAMS global), 4km (CAMS Europe) |
| **Historical data** | Via monitoring site endpoint (date range) | Not available (forecast only) |
| **Action Day flag** | Yes (unique) | No |
| **Forecast discussion** | Yes, narrative text (unique) | No |
| **Monitor metadata** | Site name, agency, AQS ID | No (model, not monitors) |
| **Wildfire smoke** | Reflected in PM2.5 readings | Reflected in PM2.5 model |
| **Coverage near Elbert** | Aspen reporting area (~20 mi) | Gridded, any coordinate |

### Unique AirNow Value

1. **Ground truth** — actual monitor readings, not model estimates. During wildfire events, monitors may detect smoke plumes that models miss or lag on.
2. **Action Day flag** — official EPA designation that air quality is expected to be unhealthy. Useful for go/no-go decisions.
3. **Forecast discussion** — human-written narrative from local air quality forecasters (when available). Similar to NWS forecast discussions.
4. **Monitor-level data** — individual station readings with agency attribution, useful for identifying localized pollution sources.

### Where Open-Meteo Wins

1. **No auth, higher rate limit** — simpler integration
2. **Hourly forecast resolution** — AirNow forecasts are daily only
3. **UV, pollen, dust, aerosol** — entire categories AirNow doesn't cover
4. **Any coordinate** — no dependency on reporting area proximity
5. **Composite AQI** — single overall number

## Assessment for Summit Intelligence

**Priority: Low — nice-to-have complement to Open-Meteo**

Open-Meteo Air Quality covers the primary need (AQI, pollutant concentrations, UV, pollen) with simpler integration. AirNow adds value in two specific scenarios:

1. **Wildfire season** (June-September in Colorado) — ground monitors may detect smoke before models. The Action Day flag is a clear go/no-go signal.
2. **Validation** — cross-referencing model AQI against actual monitor readings, similar to how we cross-reference Open-Meteo temperature against SNOTEL observations.

**Recommendation:** Use Open-Meteo Air Quality as primary. Add AirNow as a secondary source for wildfire season alerts and Action Day flags. The monitoring site endpoint is less useful for our area (no monitors near Elbert).

## API Quirks and Gotchas

- airnow1 and airnow2 docs were identical (same page saved twice)
- The monitoring site endpoint returned empty for the Elbert bounding box — sparse monitor coverage in mountain areas
- Forecast AQI = -1 means only categorical forecast available, not missing data
- Rate limit is per-hour (resets on the hour), not rolling window
- FAQ strongly discourages looping through zip codes to build a database — use file products instead
- Ozone NowCast historical data missing before July 26, 2019
- Sample code in docs uses Python 2 syntax (`print` statements, `urllib.URLopener`)
