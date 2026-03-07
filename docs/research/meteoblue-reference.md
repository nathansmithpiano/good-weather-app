# meteoblue API Reference

> ⚠️ **Usage limit:** 5,000 API calls/year on free tier. Budget carefully during testing.
> 🔑 **Auth:** API key via URL param `&apikey=`. See `.env` → `METEOBLUE_API_KEY`

Research date: 2026-03-06
Sources: content.meteoblue.com (product pages), docs.meteoblue.com (technical docs)

## Overview

Swiss-based commercial weather provider (ISO 9001:2015 certified). Runs proprietary weather models plus aggregates third-party models (GFS, ECMWF, etc.). Uses machine learning multi-model (mLM) technology and nowcasting with real-time corrections from weather stations, satellite, and radar.

Global coverage. Any lat/lon on Earth. Uses 80m resolution digital elevation model for automatic terrain adjustment. In complex alpine terrain (Alps, central Europe), runs specialized 700m resolution domains.

## Access & Pricing

- Free tier: 1-year trial (renewable), 5,000 API calls included
- Non-commercial use only for free tier
- API key authentication via URL parameter `&apikey=`
- Rate limit: 500 calls/minute default
- Daily credits limit configurable per key (default: 10 million — effectively unlimited for free tier's 5,000 total)
- Each package in a combined call counted separately
- Formats: JSON (default), CSV
- RESTful API, standard HTTP GET requests
- Base URL: `https://my.meteoblue.com/packages/[package]-[aggregation]?lat=&lon=&apikey=`
- API key protection options: HMAC-SHA256 signed URLs (with shared secret + expiration), referrer/origin allowlist, IP allowlist
- Signing examples provided in: PHP, JavaScript, C#, Python, Java, Go, Ruby
- Recommended: 10-minute expiration for web integrations; for mobile apps, authenticate users on your backend then return signed URLs
- Self-service API key management dashboard: real-time usage stats, create multiple keys with names/descriptions, per-key daily limits, shared secret enforcement, delete unused keys
- Management URL: https://www.meteoblue.com/en/weather-api/apikey/index

### Full API Product Suite
- Forecast API — data packages (CSV/JSON) for weather forecasts — **Enabled on free key**
- History API — single variable historical data (CSV/JSON)
- Image API — pre-rendered charts (PNG): meteograms, pictoprints, cross sections — **Enabled on free key**
- Maps API — weather maps, satellite and radar images — Disabled on free key
- Dataset API — access to full meteoblue weather data archive — Disabled on free key
- Package API — Disabled on free key
- Measurement API — Disabled on free key
- Climate Data API — climate data
- Further APIs: Location Search, Account, Domains, Crop Risk, Weather Warnings

## API Design

Package-based architecture. Weather variables grouped into packages. Multiple packages combinable in one HTTP call (e.g., `basic-1h_agro-1h`).

Time resolutions available per package:
- Sub-hourly interpolations: 5, 10, 15, 20, 30 minutes
- Native: 1h, 3h
- Aggregations: 6h, day (with min/max/mean/sum as appropriate)

Mandatory params: `lat`, `lon`
Key optional params:
- `&asl=` — elevation in meters (auto-detected from 80m DEM if omitted)
- `&tz=` — timezone (auto-detected if omitted)
- `&forecast_days=` — limit forecast length (default ~7+ days)
- `&history_days=` — include up to 4 days of recent history
- `&temperature=F` — Fahrenheit
- `&windspeed=kmh|mph|kn|bft` — wind units
- `&precipitationamount=inch` — precip units
- `&timeformat=iso8601|timestamp_utc` — time format
- `&format=csv` — CSV output

## Forecast Packages (Available on Free Tier)

### Basic
The core package. 7-day forecast. Uses mLM + nowcasting + real-time station/satellite/radar corrections.
- Temperature (2m, °C/°F) — mLM-based, station-corrected when available
- Felt temperature (wind chill / heat index combined)
- Precipitation (total, mm/inch) — radar-corrected for previous hours + next 2h
- Convective precipitation (thunderstorm showers only — do NOT sum with total)
- Precipitation probability (%)
- Snow fraction (0-1, multiply with precip for snowfall amount; ×7 for snow depth equivalent)
- Wind speed (10m) and direction
- Relative humidity
- Sea level pressure
- Pictocode (weather condition icon codes: 1-35 hourly, 1-17 daily)
- Is-daylight flag
- rainSPOT (7×7 grid of precipitation around location)
- Predictability (% and class 0-5)
- UV index (daily)

### Current
Current conditions from interpolated station observations + satellite/radar.
- Temperature, wind speed, pictocode, is-daylight, is-observation flag
- Zenith angle, METAR station ID

### Clouds
- Low/mid/high cloud cover (%)
- Total cloud cover (%)
- Visibility (m)
- Sunshine time (min/h)
- Fog probability (%)

### Sun and Moon
- Sunrise/sunset times
- Moonrise/moonset times
- Moon phase (angle, age, name, illuminated fraction, transit time)

### Moonlight
- Moonlight clear sky / actual (% of full moon luminance)
- Night sky brightness (lux) clear sky / actual
- Zenith angle

### Wind
- Wind gusts (10m)
- Wind speed and direction at 80m
- Air density
- Surface air pressure (not sea-level adjusted)

### Air (Atmospheric)
- CAPE (J/kg)
- Lifted index (thunderstorm risk)
- Thunderstorm probability (%)
- Boundary layer height
- Helicity
- Convective inhibition
- Cloud ice / cloud water (total column)
- Freezing level height (m above sea level)
- Wind chill, heat index, wet-bulb globe temperature
- Convective cloud base/top pressure
- Convective updraft velocity

### Air Quality
- Ozone, dust, PM2.5, PM10, SO2, NO2, CO concentrations
- Pollen: birch, grass, olive (Europe only)
- Aerosol optical depth (AOD550)
- Air quality index (0-100)
- Sandstorm alert
- Resolution: 12km within Europe

### Snow Ice
- Freezing rain (mm)
- Icing on surface / wire (mm)
- Precipitation type breakdown: none/rain/snow/rain-snow mix/sleet/freezing rain/frozen mix (mm each)
- Precipitation type probabilities: freezing rain, ice pellets, rain, snow (%)
- Snow accumulation, snow depth, snow melt

### Solar
- GHI, GNI, DIR, DNI, DIF radiation
- Clear sky and extraterrestrial solar radiation

### Agro
- Skin/surface temperature
- Wet-bulb temperature
- Evapotranspiration (total, potential, reference ET₀)
- Leaf wetness index
- Soil temperature (0-10cm)
- Soil moisture (0-10cm, vol%)
- Dew point temperature
- Mean sensible heat flux

### Sigma Level
- Temperature, humidity, wind speed/direction, air density at any height above 300m
- Specify height with `&sigmalevel=` parameter

### Profile Series
Vertical atmospheric profiles at pressure levels (150-1000mb):
- Temperature, geopotential height, wind speed/direction, cloud cover, relative humidity

## Extended Forecast Packages

### Trend / Trend Pro (14-day)
- Ensemble-based 14-day forecasts
- Includes spread (1 StD) for temperature, precipitation, wind, cloud cover
- Trend Pro adds: felt temperature, wind gusts, visibility, CAPE, lifted index, dew point, surface temp, sunshine, cloud layers, UV index

### Multimodel
- Raw output from all available models for a location (no post-processing)
- Variable number of models depending on location
- Includes temperature/wind/precip spread (1 StD from multimodel mean)
- Single-variable multimodel packages also available with percentile exceedance data

### Ensemble
- GFS ensemble (20 perturbed members + control) — downscaled, bias-corrected
- ECMWF ensemble also available for some variables
- 14-day horizon

### Seasonal / Subseasonal
- Weekly subseasonal anomaly forecasts (CFSv2, ECMWF SEAS5, proprietary MME)
- Probabilistic tercile forecasts (below/near/above normal)
- Monthly seasonal anomalies for 6 months ahead
- Variables: temperature, precipitation, wind, pressure, radiation, snow depth, etc.

## Packages NOT on Free Tier
- PV Pro (solar power production)
- Wind Power, Wind Power Ensemble
- PV Ensemble
- Snow Ice
- Sigma Level
- Profile Series (temperature, height, wind, cloud cover, relative humidity)
- Moonlight
- Soil Trafficability
- Seasonal / Subseasonal anomaly forecasts
- Web Colors
- History API packages (all)
- Dataset API
- Maps API
- Multimodel Wind Direction, Wind Direction 80m, Wind Power, PV
- "Large discount for non-commercial use" available for excluded packages

## Packages Included on Free Tier (confirmed)

General: Basic (15min/1h/3h/day), Current, Clouds (1h/3h/day), Sun and Moon
Agronomical: Agro (1h/3h/day), Agromodel Leaf Wetness (1h), Agromodel Sowing (1h/day), Agromodel Spray (1h/day)
Renewable Energy: Solar (15min/1h/3h/day), Solar Ensemble (1h), Wind (15min/1h/3h/day), Wind 80m Ensemble (1h)
Advanced: Sea (1h/3h/day), Air (1h/3h/day), Air Quality (1h/3h/day)
Multimodel: Multimodel (1h), plus single-variable: Temperature, Precipitation, Relative Humidity, Wind, Wind 80m, Clouds, Radiation (all 1h)
14-Day: Trend (1h/day), Trend Pro (1h/day), Ensemble (1h)

## Image API
Included in free trial. Provides pre-rendered weather diagrams and climate visualizations. Customizable by language and location. Includes meteograms, climate diagrams, etc.

Regarding relevance: The Image API generates static/pre-rendered visualizations. For Summit Intelligence, which plans its own React frontend with interactive maps and custom visualizations, the Image API is unlikely to be useful. The data APIs (Forecast, History) are what matter — you'd build your own visualizations from the raw data. The Image API would only make sense for a quick MVP or email/SMS briefings where you want a pre-made chart without building rendering infrastructure.

## Elevation Handling

Critical for mountain forecasting. meteoblue uses an 80m resolution DEM and allows manual elevation override via `&asl=` parameter. In the Alps/central Europe, they run 700m resolution model domains. The docs explicitly note that changing elevation "can significantly change also the shape of the temperature curve, e.g. on a mountain peak, the diurnal variations seen in the valley can disappear almost completely."

This is directly relevant — for Colorado 14ers, specifying the correct summit elevation could produce meaningfully different forecasts than letting the API auto-detect from the DEM (which averages terrain in the grid cell, similar to the NWS 2.5km grid issue we observed).

However: the 700m high-resolution domains are noted for "Alps and central Europe." Colorado Rockies may not have the same high-resolution treatment. Would need to test.

## Data Sources & Post-Processing

- Proprietary meteoblue models (multiple resolutions)
- Third-party models (GFS, ECMWF, others — variable by location)
- Reanalysis datasets (for history)
- Observations: weather stations, satellite, radar, user observations
- Post-processing: nowcasting, MOS statistics, mLM (learning multi-model)
- History data: gapless hourly from 1940

## What meteoblue Provides That NWS API Does Not

Factual comparison of capabilities not available from api.weather.gov:

- Predictability/confidence scoring (% and class per day)
- Snow fraction (rain vs snow ratio, not just snow amount)
- Precipitation type breakdown with probabilities (rain/snow/sleet/freezing rain/frozen mix)
- Freezing level height
- CAPE, lifted index, convective inhibition, helicity (thunderstorm parameters)
- Thunderstorm probability (%) — NWS has probabilityOfThunder but it was sparse in our test
- Air quality forecasts (PM2.5, PM10, ozone, NO2, SO2, CO, AQI)
- UV index
- Fog probability
- Visibility forecast (NWS had zero entries for Mt. Elbert)
- Cloud layers (low/mid/high separately)
- Sunshine duration
- Moonlight/night sky brightness
- Soil temperature and moisture
- Snow depth, snow accumulation, snow melt as separate variables
- Icing forecasts (surface, wire)
- Sigma level data (any altitude above 300m)
- Vertical atmospheric profiles (temp, wind, humidity, clouds at pressure levels)
- 14-day ensemble forecasts with spread/uncertainty
- Multimodel comparison (raw output from multiple models)
- Seasonal/subseasonal forecasts (6 months)
- Sub-hourly interpolation (5-minute resolution)
- Elevation-aware forecasting with manual override
- 4 days of recent history included with forecast
- Historical data back to 1940

## What NWS API Provides That meteoblue Does Not

- Hazard/alert information (Winter Weather Advisory, etc.)
- Zone-based forecasts (fire weather zones, forecast zones)
- Detailed text narratives ("Snow showers, mainly before 9pm...")
- Observation station data (raw METAR/ASOS readings)
- Weather condition objects with coverage/intensity/visibility detail
- Free unlimited use (no call limits, no API key required)
- US government data — no licensing restrictions on redistribution

## Live API Test — Mt. Elbert (2026-03-06)

API key: See `.env` → `METEOBLUE_API_KEY`
Packages tested: basic-1h, clouds-1h, wind-1h, air-1h (4 packages = 4 API calls from quota)

### Elevation Comparison: DEM Auto-Detect vs Summit Override

DEM auto-detected elevation: 3,296m (10,813 ft) — from 80m DEM grid
Summit actual elevation: 4,401m (14,440 ft)
Difference: 1,105m (3,625 ft)

Note: The DEM elevation (3,296m) is closer to reality than the NWS grid elevation (3,144m) but still 1,105m below the actual summit. The `&asl=4401` parameter fixes this.

### Noon Snapshot Comparison (2026-03-06 12:00 MT)

Variable                          3296m (DEM)    4401m (summit)    Difference
Temperature                       -5.3°C         -11.7°C           -6.4°C
Felt temperature                  -11.4°C        -19.2°C           -7.8°C
Wind chill                        -10.8°C        -20.1°C           -9.3°C
Wind speed (10m)                  4.0 m/s        5.8 m/s           +1.7 m/s
Wind gust                         9.0 m/s        9.5 m/s           +0.4 m/s
Surface air pressure              692.8 hPa      577.3 hPa         -115.5 hPa
Air density                       0.90 kg/m³     0.77 kg/m³        -0.13
Relative humidity                 69%            89%               +20%
Freezing level height             2,569m         2,569m            same
Visibility                        9,009m         9,009m            same
Total cloud cover                 92%            92%               same
Precipitation probability         76%            76%               same
CAPE                              270 J/kg       270 J/kg          same
Thunderstorm probability          1%             1%                same

### Key Findings

1. Temperature difference is dramatic: -6.4°C between DEM and summit. This is roughly consistent with a lapse rate of ~5.8°C per 1,105m (5.2°C/km), which aligns with Skurka's "4-5°F per 1,000 ft" rule for semi-arid climates.

2. Wind chill difference is even larger: -9.3°C. The combination of colder temps AND higher wind speeds at the summit compounds the felt temperature difference. A hiker planning for -11°C wind chill (DEM) vs -20°C (summit) would pack very differently.

3. Relative humidity jumps 20 percentage points at the summit — makes sense as the air is closer to saturation at higher/colder elevations.

4. Surface pressure drops 115 hPa — physically correct for 1,100m elevation gain.

5. Some variables are identical at both elevations: freezing level, visibility, cloud cover, precipitation probability, CAPE, thunderstorm probability. These are atmospheric column properties that don't change with surface elevation.

6. The `&asl=` parameter works as documented — meteoblue adjusts temperature, wind, humidity, and pressure for the specified elevation while keeping column-integrated variables unchanged.

### Variables Available (43 from 4 packages)

From basic-1h: temperature, felttemperature, precipitation, precipitation_probability, convective_precipitation, snowfraction, windspeed, winddirection, relativehumidity, sealevelpressure, pictocode, isdaylight, uvindex, rainspot

From clouds-1h: totalcloudcover, lowclouds, midclouds, highclouds, visibility, sunshinetime, fog_probability

From wind-1h: gust, windspeed_80m, winddirection_80m, airdensity, surfaceairpressure

From air-1h: cape, liftedindex, k_index, thunderstorm_probability, boundarylayerheight, helicity, convectiveinhibition, cloudice, cloudwater, freezinglevelheight, windchill, heatindex, wetbulbglobetemperature, convectivecloudbase_pressure, convectivecloudtop_pressure, convectiveupdraftvelocity

### Forecast Horizon
169 hourly data points = 7 days + 1 hour (2026-03-06 00:00 to 2026-03-13 00:00)

### API Call Cost
4 packages in one call = 4 calls from the 5,000 annual quota. At this rate, ~1,250 multi-package forecasts per year, or ~3.4 per day. Sufficient for development but tight for production.
