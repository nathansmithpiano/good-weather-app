# NWS API Research

> 🔓 **Auth:** None (no key). Requires `User-Agent` header with app name + contact email.

Research date: 2026-03-06
Sources: OpenAPI spec (v3.6.0), NWS documentation site, weather-gov/api GitHub repo

## Overview

- Base URL: `https://api.weather.gov`
- Free, no API key (yet — planned). Auth via `User-Agent` header (include app name + contact email).
- Rate-limited (undocumented limits). Designed for proper HTTP caching.
- Formats: GeoJSON (default), JSON-LD, DWML (legacy XML), CAP XML (alerts), ATOM
- OpenAPI spec: https://api.weather.gov/openapi.json
- Community/docs repo: https://github.com/weather-gov/api

## Key Endpoints for Summit Intelligence

### /points/{lat},{lon}
Entry point. Returns grid coordinates, forecast office, zone IDs, links to forecast endpoints.
- Coordinate precision: max 4 decimal places (~30 feet). More precise → 400 error.
- Result is highly cacheable — grid mappings rarely change (but can, so periodic re-check needed).
- Returns: `forecastGridData`, `forecast`, `forecastHourly` links, plus zone/county/fire weather zone IDs.

### /gridpoints/{wfo}/{x},{y}
Raw numerical forecast data. Richest endpoint — 50+ data layers as time series.
- Time series format: ISO 8601 intervals with duration (e.g., `2019-07-04T18:00:00+00:00/PT3H`).
- Consecutive equal values merged to save bandwidth.
- Values can be `null` — must handle gracefully.
- Supports HTTP conditional requests (`Last-Modified` / `If-Modified-Since` → 304 Not Modified).

### /gridpoints/{wfo}/{x},{y}/forecast
12-hour textual forecast periods (e.g., "Tuesday Night", "Wednesday").

### /gridpoints/{wfo}/{x},{y}/forecast/hourly
Hourly textual forecasts. Response shape per period:
- `number`, `name`, `startTime`, `endTime`, `isDaytime`
- `temperatureTrend` (string: "rising", etc.)
- `probabilityOfPrecipitation`, `dewpoint`, `relativeHumidity` — QuantitativeValue objects
- `windDirection` (compass string), `shortForecast`, `detailedForecast`

Feature flags (via `Feature-Flags` header):
- `forecast_temperature_qv`: temperature as QuantitativeValue (use this now to avoid future migration)
- `forecast_wind_speed_qv`: wind speed as QuantitativeValue

Units parameter: `us` (default) or `si`.

### /stations/{id}/observations/latest
Current conditions from observation stations.
- Known 20-minute delay from MADIS quality control pipeline.
- Surface data freshness should be communicated to users.

### /alerts/active
Active weather alerts. Filterable by state, zone, point, severity.
- CAP XML format available.

### /zones
Forecast zones, counties, fire weather zones.

## Gridpoint Data Layers

### Commonly Used
- `temperature` — air temperature
- `dewpoint` — dewpoint temperature
- `maxTemperature` / `minTemperature` — high/low
- `relativeHumidity`
- `apparentTemperature` — heat index or wind chill
- `heatIndex` — apparentTemperature filtered to heat index threshold
- `windChill` — apparentTemperature filtered to wind chill threshold
- `skyCover` — cloud cover percentage
- `windDirection` / `windSpeed` / `windGust`
- `weather` — array of decoded NDFD GRIB weather strings (not numeric)
- `hazards` — array of P-VTEC phenomenon/significance codes (e.g., FF + A = Flash Flood Watch)
- `probabilityOfPrecipitation`
- `quantitativePrecipitation` — liquid precipitation amount

### Layers Relevant to Summit Intelligence
- `snowfallAmount`
- `snowLevel`
- `iceAccumulation`
- `visibility`
- `ceilingHeight`
- `lightningActivityLevel`
- `probabilityOfThunder`
- `grasslandFireDangerIndex`
- `redFlagThreatIndex`
- `pressure`

### Other Available Layers
- Transport wind: `transportWindSpeed`, `transportWindDirection`
- `mixingHeight`, `hainesIndex`
- `twentyFootWindSpeed`, `twentyFootWindDirection`
- Wave data: `waveHeight`, `wavePeriod`, `waveDirection`, `primarySwellHeight`, `primarySwellDirection`, `secondarySwellHeight`, `secondarySwellDirection`, `wavePeriod2`, `windWaveHeight`
- `dispersionIndex`, `atmosphericDispersionIndex`
- `lowVisibilityOccurrenceRiskIndex`
- `stability`, `davisStabilityIndex`
- Tropical: `probabilityOfTropicalStormWinds`, `probabilityOfHurricaneWinds`
- Wind potential: `potentialOf15mphWinds` through `potentialOf45mphWinds`
- Gust potential: `potentialOf20mphWindGusts` through `potentialOf60mphWindGusts`

## QuantitativeValue Structure

Consistent across all numeric measurements:
```json
{
  "value": 0,
  "maxValue": 0,
  "minValue": 0,
  "unitCode": "string",
  "qualityControl": "Z"
}
```

## Known Issues and Gotchas

- Null 24-hour temperatures outside Central timezone (known upstream issue)
- 20-minute observation delay from MADIS QC
- Coordinate precision > 4 decimal places → 400 error
- Cache-busting via query params → 400 error (use proper HTTP caching)
- Grid coordinates can change — don't cache /points results forever
- Radar data NOT available in this API (requires RIDGE2, OGC Web Services, or MRMS)
- Geocoding NOT provided — need third-party (Census Bureau geocoder is free)
- `obs_station_provider` feature flag active (undocumented effect)

## Recent Fixes (from Updates tab)

- Jan 2026: No more stale forecast periods
- Dec 2025: Precipitation rounding fix

## Live Data Observations (Mt. Elbert, 2026-03-06)

Tested with real API calls to Mt. Elbert (39.0639, -106.4453) — Colorado's highest 14er.

### /points response
- Grid: PUB office, gridX=34, gridY=106
- Nearest city: Twin Lakes, CO (11.7km away)
- Forecast zone: COZ059, fire weather zone: COZ220, county: COC065
- Radar station: KGJX
- Astronomical data included: sunrise/sunset, civil/nautical/astronomical twilight times
- NWR (NOAA Weather Radio) info included

### Nearby observation stations (from /gridpoints/.../stations)
- KLXV — Leadville, Lake County Airport (3,026m)
- K7BM — Cottonwood Pass (2,995m)
- KAEJ — Central Colorado Regional Airport (2,422m)
- KASE — Aspen-Pitkin County Airport (2,339m)
- KCCU — Copper Mountain - Red Cliff Pass (3,666m)
- KMYP — Salida - Monarch Pass (3,625m)

Note: Highest stations are ~3,600m. Mt. Elbert summit is 4,401m. No stations at summit elevation.

### /gridpoints raw data — layers with data for this location
Grid elevation: 3,144m (the 2.5km grid square's elevation, not summit)

Layers with data (non-zero entries):
- temperature: 146 entries (hourly, °C)
- dewpoint: 102 entries (°C)
- relativeHumidity: 125 entries (%)
- apparentTemperature: 150 entries (°C)
- windChill: 150 entries (°C)
- windSpeed: 47 entries (km/h, merged consecutive equal values)
- windDirection: 34 entries (degrees)
- windGust: 58 entries (km/h)
- skyCover: 69 entries (%)
- snowfallAmount: 30 entries (mm, 4-6h intervals)
- snowLevel: 78 entries (m — snow line elevation)
- iceAccumulation: 30 entries (mm)
- probabilityOfPrecipitation: 38 entries (%)
- quantitativePrecipitation: 31 entries (mm)
- probabilityOfThunder: 10 entries
- weather: 9 entries (structured objects, see below)
- hazards: 1 entry (WW/Y = Winter Weather Advisory active)
- mixingHeight: 171 entries (m)
- transportWindSpeed/Direction: 55-62 entries
- maxTemperature/minTemperature: 8-9 entries
- wetBulbGlobeTemperature: 123 entries (°C)
- heatRisk: 1 entry

Layers with NO data for this mountain location:
- visibility, ceilingHeight, pressure
- all wave/swell layers (inland location)
- all tropical wind layers
- all wind potential/gust potential layers
- grasslandFireDangerIndex, redFlagThreatIndex
- lightningActivityLevel
- twentyFootWindSpeed/Direction
- stability, davisStabilityIndex
- atmosphericDispersionIndex, dispersionIndex

### Weather layer structure (decoded NDFD)
Each entry is an array of weather condition objects:
```json
{
  "coverage": "definite",
  "weather": "snow_showers",
  "intensity": "heavy",
  "visibility": {"unitCode": "wmoUnit:km", "value": null},
  "attributes": []
}
```
Coverage values seen: "chance", "likely", "definite", "slight_chance"
Weather types seen: "snow_showers", "thunderstorms"
Intensity values seen: "light", "heavy", null

### Hourly forecast response (with feature flags)
With `forecast_temperature_qv` and `forecast_wind_speed_qv` flags enabled:
- temperature and windSpeed returned as QuantitativeValue objects (unitCode + value)
- windGust can be null (no gust forecast)
- temperatureTrend can be null
- detailedForecast is empty string for hourly (only populated in 12h forecast)
- 156 hourly periods returned (~6.5 days)
- Units returned in metric (°C, km/h) even though `units` param defaults to `us`
  — the feature flags force QuantitativeValue which uses SI internally

### Time series format confirmed
```json
{"validTime": "2026-03-06T14:00:00+00:00/PT4H", "value": 43.18}
```
ISO 8601 with duration. PT1H = 1 hour, PT4H = 4 hours, PT6H = 6 hours, etc.
Consecutive equal values merged (e.g., snowLevel has hourly entries, windDirection has fewer).

## Legacy Website & DWML XML (forecast.weather.gov)

The legacy NWS website at `forecast.weather.gov/MapClick.php` serves the same underlying NDFD grid data as the API but through a different interface. It offers several output formats: graphical (charts), tabular, text, KML, and DWML XML.

### What the website provides

Main forecast page (`FcstType=text`):
- 7-day forecast in 12-hour periods with detailed text narratives
- Current conditions from nearest observation station (inline, no separate call)
- Active hazards with links to full text
- Zone identification (e.g., COZ060 — "Eastern Sawatch Mountains Above 11000 ft")
- Links to: Forecast Discussion, Air Quality Forecasts, radar/satellite imagery, road conditions (cotrip.org)

Hourly graphical page (`FcstType=graphical`):
- Configurable 48-hour window with slideable start time, forward/back 2 days
- Weather elements: temperature, dewpoint, wind chill, surface wind, sky cover, precipitation potential, relative humidity, rain/thunder/snow/freezing rain/sleet/fog
- Fire weather elements: mixing height, transport wind, vent rate, dispersion index, red flag threat index
- Probabilistic forecasts (experimental): probability of exceeding specific precipitation thresholds (0.10/0.25/0.50/1.00 inches) and snowfall thresholds (0.1/1/3/6/12 inches) at 3/6/12/24-hr intervals
- Wind unit options: kt, mph, km/h, m/s

### DWML XML format

The XML export (`FcstType=digitalDWML`) produces DWML (Digital Weather Markup Language):
- Schema: `http://graphical.weather.gov/xml/DWMLgen/schema/DWML.xsd`
- 156 hourly periods (~7 days), same count as API hourly forecast
- All values in US customary units (°F, mph, inches, degrees, percent)
- Time layout uses explicit start/end pairs per hour (verbose compared to API's ISO 8601 duration format)
- Weather conditions use simple attributes (`weather-type="snow"`, `coverage="likely"`) vs. API's richer JSON objects with intensity/visibility/attributes
- Wind gusts use `xsi:nil="true"` for no-gust periods
- Hourly QPF in inches (API uses mm)
- Includes parameters not easily accessible via API: hourly QPF as individual values (API aggregates into multi-hour buckets)

### Differences from api.weather.gov

Same underlying data (NDFD grid), different presentation:

| Aspect | api.weather.gov | forecast.weather.gov |
|--------|----------------|---------------------|
| Format | JSON-LD | DWML XML, HTML, KML |
| Units (raw) | SI (°C, km/h, mm) | US customary (°F, mph, in) |
| Time series | ISO 8601 duration, merged equal values | Explicit start/end per hour |
| Weather conditions | Rich objects (coverage, type, intensity, visibility, attributes) | Simple attributes (type, coverage) |
| Current observations | Separate API call required | Inline on main page |
| Probabilistic exceedance | Not available | Available (experimental) |
| Fire weather params | Some layers populated (mixing height, transport wind) | Full menu with vent rate, dispersion index, red flag |
| Air quality | Not available | Link to separate AQ system |
| Hourly QPF | Multi-hour buckets (4-6h) | Individual hourly values |
| Programmatic access | REST API, JSON, documented | URL parameter manipulation, XML scraping |

### Programmatic access considerations

The legacy site is not a documented API — it's a website with predictable URL parameters:
- `textField1` / `textField2` = lat/lon
- `FcstType` = output format (graphical, digital, text, dwml, digitalDWML, kml)
- `w0` through `w27` = parameter toggles
- `unit=0` (US) or `unit=1` (SI)
- `AheadHour` = time offset
- `pqpfhr` / `psnwhr` = QPF/snowfall accumulation interval (3/6/12/24)

The XML endpoint (`FcstType=digitalDWML`) is the most machine-readable legacy format. However, this is the old system — NWS has been migrating to api.weather.gov. The legacy site could be deprecated or changed without notice.

## Design Notes

- Feature flags (`forecast_temperature_qv`, `forecast_wind_speed_qv`) return QuantitativeValue format — opt-in now, likely default in future
- Null values are common and expected — upstream data issues
- `updateTime` field indicates data freshness; observation delay is ~20 min from MADIS QC
- HTTP conditional requests supported for efficient polling
- /points grid mappings are cacheable but can change — need periodic re-check
- Radar data requires separate integration (RIDGE2, OGC Web Services, MRMS)
- QuantitativeValue structure is consistent across all numeric measurements
