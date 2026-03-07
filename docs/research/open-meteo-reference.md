# Open-Meteo API Reference

> ⚠️ **Usage limit:** 10,000 calls/day. Free tier is permanent (not a trial), no auth required.

**Source:** https://open-meteo.com/en/docs
**Reviewed:** 2026-03-06
**Auth:** None required (free tier)
**Free tier:** 10,000 calls/day, 300,000/month, non-commercial, CC BY 4.0 attribution required
**Rate limits:** 600/min, 5,000/hour on free tier

## APIs Available

Open-Meteo provides multiple specialized APIs, all free for non-commercial use:

| API | Endpoint | Purpose |
|-----|----------|---------|
| Weather Forecast | `api.open-meteo.com/v1/forecast` | Current + 16-day forecast |
| Historical Forecast | `historical-forecast-api.open-meteo.com/v1/forecast` | Archived model runs (2022+) |
| Historical Weather | `archive-api.open-meteo.com/v1/archive` | Reanalysis data (1940+) |
| Ensemble Models | `ensemble-api.open-meteo.com/v1/ensemble` | Probabilistic forecasts |
| Air Quality | `air-quality-api.open-meteo.com/v1/air-quality` | PM2.5, PM10, ozone, etc. |
| Elevation | `api.open-meteo.com/v1/elevation` | DEM elevation lookup |
| Geocoding | `geocoding-api.open-meteo.com/v1/search` | Location search |
| Marine | `marine-api.open-meteo.com/v1/marine` | Wave/swell data |
| Flood | `flood-api.open-meteo.com/v1/flood` | River discharge forecasts |
| Satellite Radiation | (commercial) | Solar radiation data |
| Seasonal Forecast | (commercial) | 6-month outlooks |
| Climate Change | (commercial) | Climate projections |

## Elevation Override — Critical for Mountain Forecasting

All forecast/historical APIs support `&elevation=` parameter:
- Default: 90m DEM auto-detect (Open-Meteo returns `3247m` for Mt. Elbert coordinates)
- Override: `&elevation=4401` forces statistical downscaling to summit elevation
- `&elevation=nan` disables downscaling entirely, uses raw grid-cell average
- `&cell_selection=land` (default) finds grid cell with similar DEM elevation

### Live Test: DEM vs Summit Override (Mt. Elbert, 2026-03-06 noon)

| Variable | DEM (3,247m) | Summit (4,401m) | Δ |
|----------|-------------|-----------------|---|
| Temperature | -6.2°C | -15.6°C | -9.4°C |
| Apparent temp | -11.8°C | -22.0°C | -10.2°C |
| Wind speed | 16.3 km/h | 18.6 km/h | +2.3 km/h |
| Surface pressure | 677.8 hPa | 581.3 hPa | -96.5 hPa |

Lapse rate: 9.4°C over 1,154m = **8.1°C/km** (steeper than standard 6.5°C/km, consistent with active weather).

## Weather Forecast API

**Endpoint:** `https://api.open-meteo.com/v1/forecast`

### Models Available for US

| Model | Resolution | Forecast Range | Update Frequency |
|-------|-----------|----------------|------------------|
| HRRR (gfs_hrrr) | 3 km | ~7 days | Every hour |
| GFS Seamless | 11-25 km | 16 days | Every 6 hours |
| ECMWF IFS | 9-25 km | 10 days | Every 6 hours |
| Best Match (default) | Auto | 7 days | Auto |

### Live Test: HRRR at Summit (2026-03-06)

```
Model: GFS HRRR 3km
Elevation: 4401.0m
Forecast range: 168 hours (7 days)
Generation time: 0.3ms
```

**Noon snapshot (2026-03-06):**
- Temperature: -15.6°C, Apparent: -22.0°C
- Relative humidity: 94%
- Precipitation probability: 68%, Precipitation: 0.1mm
- Snowfall: 0.07cm
- Weather code: 71 (light snowfall)
- Cloud cover: 100%
- Visibility: 600m
- Wind: 18.6 km/h, gusts 18.7 km/h, direction 311° (NW)
- Surface pressure: 581.3 hPa
- Freezing level: 2,000m
- CAPE: 30 J/kg

**Noon snapshot (2026-03-07 — post-storm):**
- Temperature: -13.7°C, Apparent: -18.5°C
- Relative humidity: 49%
- Precipitation probability: 0%
- Weather code: 0 (clear sky)
- Cloud cover: 0%
- Visibility: 40,700m
- Wind: 16.6 km/h
- Freezing level: 2,290m
- CAPE: 0 J/kg

### Hourly Variables Available (Forecast API)

**Core weather:** temperature_2m, apparent_temperature, relative_humidity_2m, dew_point_2m, precipitation_probability, precipitation, rain, showers, snowfall, snow_depth, weather_code, surface_pressure, pressure_msl

**Cloud/visibility:** cloud_cover (total/low/mid/high), visibility

**Wind (multiple heights):** wind_speed_10m/80m/120m/180m, wind_direction_10m/80m/120m/180m, wind_gusts_10m, temperature_80m/120m/180m

**Soil:** soil_temperature (0/6/18/54 cm), soil_moisture (0-1/1-3/3-9/9-27/27-81 cm)

**Additional:** UV index, UV index clear sky, is_day, sunshine_duration, wet_bulb_temperature_2m, total_column_integrated_water_vapour, CAPE, lifted_index, convective_inhibition, freezing_level_height, boundary_layer_height

**Solar radiation:** shortwave, direct, diffuse, DNI, GTI, terrestrial (both averaged and instant)

### Pressure Level Variables

Available at 19 levels from 1000 hPa (110m) to 10 hPa (26 km):
- Temperature, relative humidity, cloud cover, wind speed, wind direction, geopotential height

**Key level for Mt. Elbert: 600 hPa (~4.2 km)**

Live test (2026-03-06 noon):
- Temperature: -15.1°C (closely matches surface override -15.6°C)
- Relative humidity: 85%
- Cloud cover: 29%
- Wind speed: 14.5 km/h, direction: 344° (NNW)
- Geopotential height: 4,160m

### Daily Aggregations

Max/min/mean temperature, apparent temperature, precipitation sum, snowfall sum, rain sum, precipitation hours, sunrise/sunset, daylight/sunshine duration, UV index, wind max/gusts/dominant direction, shortwave radiation sum, ET₀

### Multi-Model Comparison (2026-03-06 noon, summit)

| Model | Temp | Wind | Precip Prob |
|-------|------|------|-------------|
| HRRR (3km) | -15.6°C | 18.6 km/h | 68% |
| GFS Seamless | -15.6°C | 18.6 km/h | 68% |
| Best Match | -15.6°C | 18.6 km/h | 68% |

All three agree for today — HRRR is likely the source model for the US at this range. Divergence expected at longer lead times.

### WMO Weather Codes

0=clear, 1-3=partly cloudy to overcast, 45/48=fog, 51-57=drizzle, 61-67=rain, 71-77=snow, 80-82=rain showers, 85-86=snow showers, 95-99=thunderstorm

## Historical Forecast API

**Endpoint:** `https://historical-forecast-api.open-meteo.com/v1/forecast`

Archived high-resolution weather model runs from 2022 onwards. Same variables as the forecast API. Updated daily.

**Use case:** "What did the HRRR model predict for Mt. Elbert on July 4, 2024?" — enables forecast verification, model accuracy analysis, and "what would Summit Intelligence have recommended?" backtesting.

**Key parameters:**
- Same as forecast API plus `start_date` / `end_date` (required)
- `&forecast_hours=` and `&past_hours=` to control time range
- All weather models available (HRRR, GFS, ECMWF, etc.)

**30+ weather models archived** including all regional high-resolution models (HRRR, ICON-D2, AROME, etc.)

## Historical Weather API (Reanalysis)

**Endpoint:** `https://archive-api.open-meteo.com/v1/archive`

### Data Sources

| Model | Region | Resolution | Temporal | Available | Update |
|-------|--------|-----------|----------|-----------|--------|
| ECMWF IFS | Global | 9 km | Hourly | 2017–present | Every 6h, no delay |
| ERA5 | Global | 0.25° (~25 km) | Hourly | 1940–present | Daily, 5-day delay |
| ERA5-Land | Global | 0.1° (~11 km) | Hourly | 1950–present | Daily, 5-day delay |
| ERA5-Ensemble | Global | 0.5° (~55 km) | 3-Hourly | 1940–present | Daily, 5-day delay |
| CERRA | Europe | 5 km | Hourly | 1985–Jun 2021 | Frozen |
| IFS Assimilation LW | Global | 9 km | 6-Hourly | 2024–present | Daily, 2-day delay |

### Variable Coverage by Model

| Variable | ERA5 | ERA5-Land | CERRA | IFS 9km | IFS Assim |
|----------|------|-----------|-------|---------|-----------|
| Temp, RH, dewpoint, VPD | ✓ | ✓ | ✓ | ✓ | ✓ |
| Soil temp & moisture | ✓ | ✓ | - | ✓ | ✓ |
| Precipitation, rain, snowfall | ✓ | -* | ✓ | ✓ | - |
| Solar radiation | ✓ | -* | ✓ | ✓ | ✓ |
| Snow depth | - | ✓ | ✓ | - | - |
| Wind speed & direction | ✓ | -* | ✓ | ✓ | ✓ |
| Wind gusts | - | ✓ | ✓ | ✓ | - |
| Apparent temp, ET₀ | ✓* | ✓ | ✓ | ✓ | - |

*ERA5-Land uses ERA5 for these variables in "Best Match" mode

### Live Test: Same Date Last Year (2025-03-06, summit)

```
Noon: temp -10.1°C, apparent -16.3°C, wind 18.1 km/h
Cloud cover: 100%, Precip: 0.2mm, Snowfall: 0.14cm
Surface pressure: 579.9 hPa
Daily range: -19.6 to -9.9°C
Total precip: 7.3mm, Total snowfall: 5.1cm
```

Comparison to today (2026-03-06): Last year was warmer at summit (-10.1 vs -15.6°C) but also snowy. Similar pattern (storm day).

### Elevation Override

Same `&elevation=` parameter works. Confirmed: `elevation=4401` returns `4401.0m` in response.

## Cross-Source Comparison (2026-03-06 noon, Mt. Elbert summit)

| Source | Temp | Apparent | Wind | RH | Pressure |
|--------|------|----------|------|----|----------|
| Open-Meteo HRRR (4401m) | -15.6°C | -22.0°C | 18.6 km/h | 94% | 581.3 hPa |
| Open-Meteo 600hPa | -15.1°C | — | 14.5 km/h | 85% | — |
| meteoblue NEMS4 (4401m)* | -11.7°C | -20.1°C | 14.4 km/h | 89% | 577 hPa |
| SNOTEL Brumley (3,222m) | -2.6°C avg | — | — | — | — |

*meteoblue data from earlier session

**Key observations:**
1. Open-Meteo and meteoblue disagree by 3.9°C at summit — different models, different downscaling
2. Open-Meteo 600hPa (-15.1°C) closely matches surface override (-15.6°C) — good internal consistency
3. SNOTEL at 10,570ft confirms cold conditions at lower elevation; implied lapse rate to summit is steep (~11°C/km) suggesting active weather amplification
4. Pressure values are consistent across sources (577-581 hPa at summit)
5. Wind estimates vary: Open-Meteo 18.6 km/h vs meteoblue 14.4 km/h vs 600hPa 14.5 km/h
6. Tomorrow (Mar 7) shows classic post-storm clearing: 0% precip, 0% cloud, 40.7km visibility

## API Counting

1 API call = 1 HTTP request with up to 10 variables and 2 weeks of data. Beyond that, fractional counting applies. Our HRRR test with 16 variables × 2 days = 1 call.

## Output Formats

JSON (default), CSV (`&format=csv`), XLSX (`&format=xlsx`). Multi-location via comma-separated lat/lon.

## Comparison to meteoblue

| Feature | Open-Meteo | meteoblue |
|---------|-----------|-----------|
| Free tier | 10,000/day | 5,000/year |
| Auth | None | API key |
| Elevation override | `&elevation=` | `&asl=` |
| Models | 30+ selectable | Proprietary NEMS blend |
| Pressure levels | 19 levels | Not in free tier |
| Historical | 1940+ (ERA5) | Not in free tier |
| HRRR 3km | ✓ | ✗ |
| 15-minutely | ✓ (HRRR) | ✗ |
| Snow/ice package | ✓ (free) | Paid only |
| Precipitation probability | ✓ | ✓ |
| Visibility | ✓ | ✗ (free tier) |
| CAPE/lifted index | ✓ | ✓ |

Open-Meteo is significantly more generous and capable on the free tier. meteoblue's value is its proprietary model blending (NEMS) which may be more accurate in some conditions.

## Summit Intelligence Integration Notes

- **Primary forecast source candidate** — free, no auth, HRRR 3km, elevation override, massive variable set
- **Historical normals engine** — ERA5 back to 1940 enables "what's typical for this date/location"
- **Forecast verification** — Historical Forecast API enables backtesting model accuracy
- **Multi-model ensemble** — can query multiple models and compare/blend
- **Pressure level data** — 600 hPa gives true free-atmosphere conditions at summit altitude
- **Air Quality API** — covers wildfire smoke (PM2.5), maps to Skurka's air quality category
- **Rate limits are generous** — 10,000/day is plenty for development and moderate production use
- **Attribution required** — CC BY 4.0, must cite Open-Meteo
