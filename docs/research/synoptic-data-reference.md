# Synoptic Data (formerly MesoWest) API Reference

> 🔑 **Auth:** Token via query param `token=`. See `.env` → `SYNOPTIC_TOKEN`. Non-commercial use only.

Research date: 2026-03-06
Source: synopticdata.com, docs.synopticdata.com, live API testing
Account: Open Access tier, token active

## Documentation Links
- Main docs hub: https://docs.synopticdata.com/services/
- Getting started: https://docs.synopticdata.com/services/welcome-to-synoptic-data-s-web-services
- Weather API overview: https://docs.synopticdata.com/services/weather-api
- Time Series: https://docs.synopticdata.com/services/time-series
- Latest: https://docs.synopticdata.com/services/latest
- Nearest Time: https://docs.synopticdata.com/services/nearest-time
- Precipitation: https://docs.synopticdata.com/services/precipitation
- Statistics: https://docs.synopticdata.com/services/statistics
- Percentiles: https://docs.synopticdata.com/services/percentiles
- QC Segments: https://docs.synopticdata.com/services/quality-control-segments
- Metadata: https://docs.synopticdata.com/services/metadata
- Variables: https://docs.synopticdata.com/services/variables
- Networks: https://docs.synopticdata.com/services/networks
- Network Types: https://docs.synopticdata.com/services/network-types
- QC Types: https://docs.synopticdata.com/services/quality-control-types
- JSON Output Format: https://docs.synopticdata.com/services/json-output-format
- Code Examples: https://docs.synopticdata.com/services/code-examples
- API Performance & Limits: https://docs.synopticdata.com/services/api-performance-and-limits
- Errors: https://docs.synopticdata.com/services/errors
- Latency: https://docs.synopticdata.com/services/latency
- Station Variables list: https://docs.synopticdata.com/services/station-variables
- Station Networks & Providers: https://docs.synopticdata.com/services/station-networks-providers
- Mesonet Data QC: https://docs.synopticdata.com/services/mesonet-data-qc
- QC Flag Types: https://docs.synopticdata.com/services/qc-flag-types
- Precipitation Explained: https://docs.synopticdata.com/services/precipitation-service-explained
- Weather Condition Codes: https://docs.synopticdata.com/services/weather-condition-codes
- Cloud Height & Sky Condition: https://docs.synopticdata.com/services/cloud-height-and-sky-condition
- Pricing (Open Access): https://synopticdata.com/pricing/open-access-pricing/
- Pricing (Commercial): https://synopticdata.com/pricing/commercial-pricing
- OpenSnow case study: https://synopticdata.com/blog/how-opensnow-uses-the-synoptic-data-api/
- Data Viewer: https://synopticdata.com/data-viewer/
- Explore Tool (legacy): http://explore.synopticdata.com/

## Overview

Synoptic Data is a massive weather observation aggregator — 170,000+ stations, 320+ networks, 265 variables, 100+ countries. This is the "one API to rule them all" for station observations. It aggregates the same networks we've been researching individually (SNOTEL, RAWS, CAIC, CDOT, ASOS, HADS, CoCoRaHS, etc.) into a single unified API.

Key insight: OpenSnow (the popular ski/hiking weather app) uses Synoptic as their data backbone for real-time station observations. This validates both the data quality and the use case alignment with Summit Intelligence.

Synoptic is a Public Benefit Corporation — they provide free Open Access for academic/research use.

## Account Details

Token: See `.env` → `SYNOPTIC_TOKEN`
Tier: Open Access (non-commercial)
Status: Active trial (still setting up)

### Open Access Tier Limits
- Concurrent API requests: 1
- Historical data: 1 year
- Server resource: Community (shared, variable response times)
- Basic QC: included
- Advanced QC: NOT included
- Basic precipitation: included
- Advanced precipitation: NOT included
- Push streaming: NOT included
- International datasets: NOT included (US only)
- No SLA, no uptime guarantee
- Email support: "as availability allows"
- Requires .edu email for permanent access
- NOT for commercial use or resale

### What Open Access EXCLUDES vs Commercial
- Advanced QC (spatial + percentile checks)
- Advanced precipitation (custom time intervals)
- Push streaming (real-time data push)
- International data
- Statistics & Percentiles service
- ArcGIS layer
- SLA / uptime guarantee
- Custom data solutions

### Commercial Considerations
- Open Access is explicitly non-commercial — Summit Intelligence would need a commercial license if deployed
- 14-day free trial available for commercial evaluation
- Pricing is quote-based (not published)
- For research/development phase, Open Access is fine

## API Endpoints

Base URL: `https://api.synopticdata.com/v2/`

### Data Services
```
/stations/timeseries   — time series of observations for station(s)
/stations/latest       — most recent observation from station(s)
/stations/nearesttime  — observation nearest to a specific time
/stations/precip       — precipitation accumulations/totals
/stations/statistics   — daily/monthly min/max/mean (paid add-on)
/stations/percentiles  — percentile distributions (paid add-on)
/stations/qcsegments   — QC segment data
```

### Metadata Services
```
/stations/metadata     — station metadata (location, elevation, network, variables)
/networks              — list all networks
/networktypes          — list network types
/variables             — list all variables (265 total)
/qctypes               — list QC check types
```

### Station Selection Parameters (shared across all services)
All data services accept these selectors, combinable and excludable with `!` prefix:
- `stid` — station ID(s), comma-separated (e.g., `stid=HOOC2,CABLD`)
- `radius` — `lat,lon,miles` or `stn_id,miles` — find stations within radius
- `bbox` — bounding box `lonmin,latmin,lonmax,latmax`
- `state` — 2-char state abbreviation(s)
- `country` — 2-3 char country code(s)
- `county` — county name(s) (use with `state` for disambiguation)
- `network` — network ID(s) or short names
- `nwszone` — NWS zone(s)
- `nwsfirezone` — NWS fire zone(s)
- `cwa` — NWS County Warning Area(s)
- `gacc` / `subgacc` — Geographic Area Coordination Center(s)
- `vars` — variable name(s) to filter stations by
- `varsoperator` — `or` (default, any var matches) or `and` (station must have all vars)
- `status` — `active` or `inactive`
- `limit` — max stations returned (useful with radius)

### Time Parameters (timeseries service)
- `start` + `end` — `YYYYMMDDHHmm` format (UTC input)
- `recent` — minutes of recent data (alternative to start/end)

### Output Parameters
- `token` — API token (required)
- `units` — `metric` (default), `english`, or custom: `temp|F`, `speed|mph`, `precip|in`, `pres|mb`, `height|ft`, `alti|inhg`
- `obtimezone` — `UTC` (default) or `local`
- `output` — `json` (default), `csv` (timeseries only, single station), `xml`, `geojson`
- `timeformat` — strftime format string or `%s` for Unix time
- `complete` — `1` for extended metadata (zones, regions)
- `fields` — limit metadata fields returned
- `showemptystations` — `1` to include stations with no data
- `showemptyvars` — `1` to include variables with no data

### Bbox Thinning (for map displays)
When using `bbox`, additional params for map-optimized station density:
- `height` / `width` — viewport pixels
- `spacing` — preferred pixels per station
- `networkimportance` — prioritize networks when stations overlap

### QC Parameters
- `qc` — `on` (default) or `off`
- `qc_remove_data` — `on` (remove flagged), `off` (keep), `mark` (replace with false)
- `qc_flags` — `on` or `off` (return flag details)
- `qc_checks` — specific checks: `sl_range_check`, `sl_rate_check`, `sl_persistence_check`, or groups: `basic`, `advanced`, `all`, or sources: `synopticlabs`, `mesowest`, `madis`

### Latest Service Extras
- `within` — only stations reporting within N minutes
- `minmax` — days (1-7) to show daily min/max values
- `minmaxtype` — `UTC` or `local` (default) for min/max calculation
- `value_percentile` — `complete`, `daily_min`, or `daily_max` — returns nearest percentile for air_temp, wind_speed, wind_gust

### Precipitation Service
- `precip=1` — enable derived precipitation (basic tier)
- Returns `precip_intervals_set_1d` (between observations) and `precip_accumulated_set_1d` (cumulative)
- `all_reports=1` — include all precip variable variants
- Advanced precipitation (paid): custom time intervals via `/stations/precip` endpoint with `pmode=totals`

### Concurrency and Performance
- Open Access: 1 concurrent request, community (shared) server
- Up to 20 requests can be queued, processed sequentially at concurrency=1
- Commercial: dedicated resource pool, configurable concurrency (e.g., 5 = 4x faster)
- Historical data: 1 year (Open Access), configurable (Commercial)
- No explicit rate limit documented — throttled by concurrency

## Networks Near Mt. Elbert (within 30 miles)

95 stations found. Key networks represented:

Network ID  Short Name   Long Name                                    Stations
25          SNOTEL       Natural Resources Conservation Service        multiple
46          CAIC         Colorado Avalanche Information Center          multiple
2           RAWS         Interagency Remote Automatic Weather Stations  multiple
63          CDOT         Colorado Department of Transportation          multiple
106         HADS         Hydrometeorological Automated Data System      multiple
73          COOPA        NWS Cooperative Station Climate                multiple
6           AVALANCHE    Ski and Avalanche Networks                     multiple
1           ASOS/AWOS    NWS/FAA (airport stations)                     multiple

Total networks in platform: 400

### Highest Stations Near Mt. Elbert (by elevation)

Station      Elevation    Network   Name
CABLD        12,704 ft    CAIC      Snowmass Ski Area Baldy
CBCBH        12,703 ft    AVALANCHE Carbonate Hill - Jan Parker Memorial
CAHPK        12,392 ft    CAIC      Aspen Highlands Peak
IDWC2        12,070 ft    HADS      Independence Pass near Aspen
CAALP        11,970 ft    CAIC      Snowmass Ski Area Alpine
CABRN        11,933 ft    CAIC      Snowmass Ski Area Big Burn
HOOC2        11,611 ft    SNOTEL    Hoosier Pass
CATLS        11,522 ft    CAIC      Snowmass Ski Area Timberline
CAPC2        11,500 ft    SNOTEL    Castle Peak
FMTC2        11,400 ft    SNOTEL    Fremont Pass

Note: Stations up to 12,700 ft — significantly higher than the NWS stations we found earlier (max ~12,000 ft / 3,666m for KCCU). Still below Mt. Elbert summit (14,440 ft) but much closer than NWS grid data.

## Live Data Observations (2026-03-06)

### SNOTEL Station: Hoosier Pass (HOOC2, 11,611 ft)
Time series: hourly observations, 23 data points for the day
Variables: air_temp, snow_depth, snow_water_equiv, precip_accum

Recent readings:
- Temperature: -9.5°C (14.9°F)
- Snow depth: 838.2 mm (33 inches)
- SWE: 180.34 mm (7.1 inches)
- Precip accumulation: 193.04 mm (7.6 inches, season total)

### CAIC Station: Snowmass Baldy (CABLD, 12,704 ft)
Variables: air_temp, relative_humidity, wind_speed, wind_direction, wind_gust, wind_chill, dew_point

Recent readings:
- Temperature: -11.8°C (10.8°F)
- Wind speed: 8.1 m/s (18 mph)
- Plus: relative humidity, wind direction, wind gust, wind chill, dew point

### Key Observation: Network Variable Differences
- SNOTEL stations: temperature, snow depth, SWE, precip, soil temp (NO wind)
- CAIC stations: temperature, humidity, wind (speed/direction/gust), wind chill, dew point (NO snow depth)
- This means combining networks gives a more complete picture than any single network

## Variables (265 total)

### Hiking-Relevant Variables (176 of 265)

Temperature:
  air_temp, air_temp_2m, air_temp_10m, air_temp_high_24_hour, air_temp_low_24_hour
  air_temp_high_6_hour, air_temp_low_6_hour
  dew_point_temperature, wet_bulb_temp, wet_bulb_globe_temp
  heat_index, wind_chill, black_globe_temperature
  surface_temp, soil_temp, fuel_temp, road_temp

Wind:
  wind_speed, wind_direction, wind_gust, wind_gust_time
  peak_wind_speed, peak_wind_direction
  wind_cardinal_direction, wind_direction_standard_deviation
  sonic_wind_speed, sonic_wind_direction

Precipitation:
  precip_accum (+ 1min, 5min, 10min, 15min, 30min, 1hr, 3hr, 6hr, 12hr, 24hr variants)
  precip_accum_since_local_midnight, precip_accum_since_7_local
  precipitation_rate, precip_interval, precip_smoothed, precip_storm
  precipitable_water_vapor, rolling_precipitation

Snow:
  snow_depth, snow_accum, snow_accum_24_hour
  snow_water_equiv, snow_core_water_equiv
  snow_interval, snow_smoothed
  estimated_snowfall_rate

Atmospheric:
  relative_humidity, pressure, sea_level_pressure, altimeter
  change_in_pressure, pressure_tendency
  visibility, visibility_code, ceiling
  cloud_layer_1/2/3 (+ codes), total_cloud_coverage
  high/mid/low_cloud_coverage, cloud types

Radiation/UV:
  solar_radiation, total_solar_radiation, uv_index
  incoming/outgoing_radiation_sw/lw/uv, net_radiation
  diffuse_radiation, clear_sky_solar_radiation

Soil/Water:
  soil_moisture, soil_temp, soil_moisture_tension
  water_level, stream_flow, gage_height

Lightning:
  lightning_strike_count, lightning_strike_guard_state

Ice/Freezing:
  freezing_rain_ice_signal, freezing_rain_status_signal

### Air Quality Variables (in "Other" category but relevant)
  PM_25_concentration, PM_10_concentration
  ozone_concentration, CO_concentration, NO2_concentration
  air_quality_index_usa, air_quality_index_eu

### Fire Weather Variables
  fuel_moisture, fuel_temp
  fosberg_fire_weather_index
  cffdrs_fire_weather_index, cffdrs_build_up_index
  cffdrs_fine_fuel_moisture_code, cffdrs_drought_code

## API Response Format

```json
{
  "SUMMARY": {
    "RESPONSE_CODE": 1,
    "RESPONSE_MESSAGE": "OK",
    "NUMBER_OF_OBJECTS_RETURNED": 28
  },
  "STATION": [
    {
      "STID": "HOOC2",
      "NAME": "HOOSIER PASS",
      "ELEVATION": "11611.0",
      "LATITUDE": "39.3614",
      "LONGITUDE": "-106.0614",
      "STATUS": "ACTIVE",
      "MNET_ID": "25",
      "STATE": "CO",
      "TIMEZONE": "America/Denver",
      "UNITS": { "position": "m", "elevation": "ft" },
      "OBSERVATIONS": {
        "date_time": ["2026-03-06T00:00:00Z", ...],
        "air_temp_set_1": [-10.0, -9.3, ...],
        "snow_depth_set_1": [787.4, 812.8, ...]
      }
    }
  ]
}
```

Note: Elevation returned in feet. Observation values in metric (Celsius, mm, m/s) by default. Unit conversion available via `units` parameter.

## Comparison with Other Sources

### Synoptic vs MADIS
- MADIS: raw netCDF/XML, Fortran API, complex QC bitmasks, free but clunky
- Synoptic: clean REST API, JSON, simple QC flags, aggregates same data + more
- Synoptic aggregates many of the same networks MADIS does (SNOTEL, RAWS, CAIC, CDOT)
- Synoptic is essentially "MADIS with a good API" for most use cases
- Winner for Summit Intelligence: Synoptic (dramatically simpler integration)

### Synoptic vs Direct SNOTEL (NRCS AWDB)
- AWDB: SNOTEL-only, SOAP/REST, free, no rate limits
- Synoptic: includes SNOTEL + 399 other networks, REST/JSON, rate limited
- SNOTEL data appears identical in both (same source)
- Synoptic adds value by combining SNOTEL with CAIC wind data, RAWS fire weather, etc.
- Could use AWDB as fallback if Synoptic rate limits become an issue

### Synoptic vs NWS API
- NWS: forecasts + gridded data, free, no auth
- Synoptic: observations only (no forecasts), auth required
- Complementary, not competing — NWS for forecasts, Synoptic for current conditions
- Synoptic observations can validate/ground-truth NWS forecasts

## Relevance to Summit Intelligence

### HIGH VALUE — Primary observation data source
This should be the primary source for current conditions and recent observations:
1. Single API replaces MADIS, direct SNOTEL, direct RAWS, direct CAIC weather stations
2. 95 stations within 30 miles of Mt. Elbert, up to 12,700 ft
3. Combines complementary networks (SNOTEL snow + CAIC wind = complete picture)
4. Clean REST/JSON API with radius search, time series, unit conversion
5. QC'd data with flags
6. OpenSnow uses it — validates the mountain weather use case

### Key Advantages
- Radius search: "give me all stations within 20 miles of this peak"
- Multi-network: one call gets SNOTEL + CAIC + RAWS + CDOT + ASOS data
- Time series: hourly data for the last day/week/year
- 265 variables including snow, wind, precip, UV, air quality, fire weather, lightning
- Unit conversion built into API

### Limitations
- No forecasts (observations only) — still need NWS/meteoblue for forecasts
- Open Access is non-commercial — need commercial license for production
- 1 concurrent request on free tier
- 1 year historical data on free tier
- Community server = variable response times
- Some high-value stations may be in restricted/private networks

### Integration Strategy
For development/research: Open Access tier is sufficient
For production: Will need commercial license (quote-based pricing)
Architecture: Use Synoptic as the observation aggregation layer, NWS/meteoblue for forecasts, CAIC for avalanche-specific data
