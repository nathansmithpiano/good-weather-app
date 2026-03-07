# CAIC (Colorado Avalanche Information Center) API Reference

> 🔓 **Auth:** None. Undocumented API — no official docs, no key, no rate limits published. Be polite.

Research date: 2026-03-06
Source: Reverse-engineered from caic-python (github.com/gormaniac/caic-python) + live API testing
Status: Undocumented API — no official docs exist. Endpoints discovered by observing website traffic.

## Overview

CAIC has no official public API documentation, but the website uses several HTTP APIs that are publicly accessible without authentication. The `caic-python` project (v0.1.10) serves as pseudo-documentation for these endpoints.

The API spans multiple domains:
- `api.avalanche.state.co.us` — primary REST API (v2), observations and zones
- `avalanche.state.co.us` — main site, hosts proxy endpoints for authenticated APIs
- `m.avalanche.state.co.us` — mobile API, weather dispatches (currently unreachable in testing)
- `classic.avalanche.state.co.us` — legacy site, weather station plots and tables

No authentication required for most endpoints. The avalanche forecast (AVID) API requires auth but is accessible through a proxy on the main site that handles auth automatically.

## API Domains and Endpoints

### Primary API (api.avalanche.state.co.us)

#### Avalanche Observations
```
GET /api/v2/avalanche_observations
  ?observed_after=YYYY-MM-DD HH:mm:ss
  &observed_before=YYYY-MM-DD HH:mm:ss
  &per=1000
  &page=1
  &t={unix_timestamp}
```
Paginated. Returns list of `AvalancheObservation` objects. V2 does NOT return pagination metadata — client must guess when done (stop when results < per).

V1 endpoint also exists: `/api/avalanche_observations` — still used by website, returns proper pagination metadata (current_page, total_pages, total_count).

#### Field Reports (Observation Reports)
```
GET /api/v2/observation_reports
  ?page=1
  &per=250
  &r[observed_at_gteq]=2026-02-20T00:00:00.000Z
  &r[observed_at_lteq]=2026-03-06T23:59:59.999Z
  &r[sorts][]=observed_at+desc
  &r[sorts][]=created_at+desc
```
Optional filters:
- `r[backcountry_zone_title_in][]=Sawatch` — filter by zone
- `r[snowpack_observations_cracking_in][]=Shooting` — cracking observations
- `r[snowpack_observations_collapsing_in][]=Rumbling` — collapsing observations
- `r[saw_avalanche_eq]=true` — avalanche seen
- `q=bluebird` — text search

No pagination metadata returned. Must set page_limit to avoid infinite loops.

#### Individual Object Retrieval
```
GET /api/v2/observation_reports/{uuid}.json     — single field report
GET /api/v2/avalanche_observations/{uuid}.json  — single avy observation
GET /api/v2/snowpack_observations/{uuid}.json   — single snowpack observation
GET /api/v2/weather_observations/{uuid}.json    — single weather observation
```

#### Zones
```
GET /api/v2/zones          — all zones (139 total)
GET /api/v2/zones/{slug}.json  — single zone detail
GET /api/v2/zones/map      — zone map data
GET /api/v2/zones/map/{slug}.geojson  — zone GeoJSON boundary
```

### Proxy API (avalanche.state.co.us)

#### Avalanche Forecast (AVID)
```
GET /api-proxy/avid?_api_proxy_uri=/products/all?datetime=2026-03-06T12:00:00.000Z&includeExpired=true
```
Returns all forecast products for the given date. The proxy handles authentication to the underlying AVID API.

#### CAIC Data API Proxy
```
GET /api-proxy/caic_data_api?_api_proxy_uri={uri}
```
Purpose not fully documented in caic-python.

### Legacy/Classic API (classic.avalanche.state.co.us)

#### Weather Station Plots
```
GET /caic/obs_stns/hplot.php
  ?title=VailResort+CAVMM+(10303+ft)+-+Vail+&+Summit+County
  &st=CAVMM
  &date=2023-05-22-06
```
Returns weather station time series plot images.

#### Wind Rose
```
GET /caic/obs_stns/windrose.php
  ?st=UP396
  &date=2023-01-12+17
  &elev=6325
  &unit=e
  &area=caic
```

#### Weather Station Tables
```
GET /caic/obs_stns/zones.php
  ?date=2023-05-25+17
  &stnlink=hourly
  &unit=e
  &flag=on
  &area=caic
  &span=6
```
Returns HTML — would require scraping.

### Mobile API (m.avalanche.state.co.us)

#### Weather Dispatches
```
GET /api/dispatches/current?type=zone-weather-forecast
```
Note: This endpoint returned no response during testing (HTTP 000). May be deprecated or intermittently available.

## Zone System

139 total zones across 9 categories:

Category              Count  Description
us_state              51     US states (for national avy data?)
road                  27     Highway avalanche zones (CDOT)
weather               21     Weather station locations
pass                  19     Mountain pass zones
backcountry           10     Backcountry forecast zones
office                6      CAIC office locations
regional              3      Regional discussion areas
statewide-backcountry 1      Statewide backcountry aggregate
statewide-highway     1      Statewide highway aggregate

### 10 Backcountry Forecast Zones (Colorado)
- Aspen
- Front Range
- Grand Mesa
- Gunnison
- Northern San Juan
- Sangre de Cristo
- Sawatch (includes Mt. Elbert area)
- Southern San Juan
- Steamboat & Flat Tops
- Vail & Summit County

### 21 Weather Station Zones (with elevations)
- Berthoud Pass (11,300 ft)
- Bison Lake (11,000 ft)
- Buffalo Pass (10,300 ft)
- Cameron Pass (10,300 ft)
- Coal Bank Pass (10,600 ft)
- Elliot Ridge (11,500 ft)
- Flat Top Mountain (11,500 ft)
- Hayden Peak (11,500 ft)
- Independence Pass (12,100 ft)
- Lizard Head Pass (10,200 ft)
- Loveland Pass (12,100 ft)
- McClure Pass (8,700 ft)
- Monarch Pass (11,300 ft)
- Pikes Peak (11,800 ft)
- Red Mountain Pass (11,000 ft)
- Schofield Pass (10,700 ft)
- Skyway Point (10,600 ft)
- Slumgullion Pass (11,500 ft)
- South Colony (11,000 ft)
- Vail Pass (10,500 ft)
- Wolf Creek Pass (10,800 ft)

Note: These are high-elevation stations (8,700-12,100 ft) — much better coverage of alpine conditions than NWS stations which max out around 11,800 ft (KCCU at 3,666m). Independence Pass and Loveland Pass at 12,100 ft are among the highest automated weather stations in Colorado.

### 3 Regional Discussion Areas
- Central Mountains
- Northern Mountains
- Southern Mountains

Zone hierarchy: statewide → regional → backcountry (leaf nodes)

Each zone has:
- UUID id
- slug (URL-friendly name)
- title
- category
- GeoJSON boundary URL
- parent/child relationships

## Data Models (from live API responses)

### Avalanche Forecast
```
id: UUID
type: "avalancheforecast"
areaId: hash (maps to zone polygons)
publicName: polygon IDs (e.g., "21-24-38-39-9")
forecaster: name
issueDateTime / expiryDateTime: ISO 8601
timezone: "America/Denver"

dangerRatings:
  days[]:
    position: 1-3 (day number)
    alp: "considerable" | "moderate" | "low" | "noRating" | "noForecast"
    tln: same
    btl: same
    date: ISO 8601

avalancheProblems:
  days[][]:  (array of arrays — problems per day)
    type: "windSlab" | "persistentSlab" | "stormSlab" | "wetSlab" | "looseWet" | "looseDry" | "deepSlab" | "corniceFall" | "glide"
    aspectElevations[]: "s_alp" | "nw_tln" | "e_btl" etc. (aspect_elevation combos)
    likelihood: "likely" | "possible" | "unlikely" | "certain" | "almostCertain"
    expectedSize: { min: "1.0", max: "2.0" }  (D-scale)
    comment: text

avalancheSummary:
  days[]: { date, content (HTML) }

weatherSummary:
  days[]: { date, content (HTML) }

snowpackSummary:
  days[]: { date, content (HTML) }

confidence:
  days[]: { date, rating, statements[] }

media:
  Images[]: { id, url, width, height, credit, caption, tag }
```

Live data observed (2026-03-06):
- 16 avalanche forecasts + 3 regional discussions = 19 products
- Danger ratings: 3-day outlook (today + 2 days)
- Problem types seen: windSlab, persistentSlab
- Danger levels seen: considerable, moderate, low, noRating, noForecast
- Forecasts issued daily at 23:30 UTC (4:30 PM MT), expire next day 23:30 UTC

### Regional Discussion Forecast
```
id: UUID
type: "regionaldiscussion"
title: "Central Mountains Regional Discussion"
areaId: hash
forecaster: name
issueDateTime / expiryDateTime
message: text (narrative discussion)
communications: { headline, sms }
media: { Images[] }
```

### Field Report (Observation Report)
```
id: UUID
type: "observation_report"
backcountry_zone: { full zone object }
highway_zone_id: nullable
observed_at: ISO 8601
url: API URL
related_report_links:
  canonical_report: API URL
  external_canonical_report: website URL

creator/updater: { id, type, full_name, given_name, family_name }

avalanche_observations_count: int
avalanche_observations[]: (inline)
avalanche_detail: { id, type, description, classic_id }

weather_observations_count: int
weather_observations[]: (inline)
weather_detail: { id, type, description, classic_id }

snowpack_observations_count: int
snowpack_observations[]: (inline)
snowpack_detail: { id, type, description, classic_id }

assets_count: int
assets[]:
  id, type ("image_asset" | "video_asset" | "snowpit_asset")
  caption, tags[], status
  full_url, reduced_url, thumb_url (Cloudinary CDN)
  observed_at, position
  zone: { full zone object }
  firstname, lastname, full_name, organization

firstname, lastname, full_name, organization
status, is_locked, is_anonymous
date_known, time_known
area, route, landmark, state
latitude, longitude
objective, description
saw_avalanche, triggered_avalanche, caught_in_avalanche
```

### Weather Observation (within Field Report)
```
id: UUID
type: "weather_observation"
backcountry_zone: { zone object }
observed_at, created_at, updated_at
latitude, longitude
location: text
comments: text

Temperature:
  temperature, temperature_maximum, temperature_minimum
  temperature_units
  temperature_at_negative_20cm (snow temp)
  temperature_at_negative_20cm_units

Humidity:
  relative_humidity

Precipitation:
  precipitation_rate
  precipitation_type

Sky:
  sky_cover

Snow:
  height_of_snow, height_of_snow_units
  height_of_new_snow_12_hours, height_of_new_snow_24_hours
  height_of_new_snow_units
  height_of_new_snow_water_equivalent_12_hours
  height_of_new_snow_water_equivalent_24_hours
  height_of_new_snow_water_equivalent_units

Wind:
  windspeed, wind_direction, windspeed_units
  windspeed_ridgeline, wind_direction_ridgeline
  maximum_gust_speed, maximum_gust_direction
  maximum_gust_duration_seconds
  blowing_snow
  windloading
```

### Snowpack Observation
```
id: UUID
type: "snowpack_observation"
backcountry_zone: { zone object }
observed_at, latitude, longitude
water_year: int
cracking: "None" | "Minor" | "Moderate" | "Shooting" | "Unknown"
collapsing: "None" | "Minor" | "Moderate" | "Rumbling" | "Unknown"
weak_layers: text
rose: text (stability rose data?)
comments: text
snowpack_detail: { description }
```

### Avalanche Observation
```
id: UUID
type: "avalanche_observation"
backcountry_zone: { zone object }
observed_at, latitude, longitude
location, area, landmark, path

Classification:
  type_code: L|WL|SS|HS|WS|G|I|SF|C|R (Loose, Wet Loose, Soft Slab, Hard Slab, etc.)
  problem_type: text
  aspect: N|NE|E|SE|S|SW|W|NW|All
  elevation: ">TL" | "TL" | "<TL" (above/near/below treeline)
  elevation_feet: int

Size:
  relative_size: R1-R5 (relative to path)
  destructive_size: D1-D5 (with half values D1.5, D2.5, etc.)

Trigger:
  primary_trigger: N(natural)|AS(skier)|AR(snowboarder)|AI(snowshoer)|AM(snowmobile)|etc.
  secondary_trigger: u(unintentional)|c(controlled)|r(remote)|y(sympathy)

Dimensions:
  crown_average, crown_maximum, crown_units
  width_average, width_maximum, width_units
  vertical_average, vertical_maximum, vertical_units
  angle_average, angle_maximum

Surface/Layers:
  surface, weak_layer, grain_type

Road impact:
  road_status, road_depth, road_units, road_length, road_length_units

Metadata:
  is_incident: bool
  number: int
  date_known, time_known
  observation_report: { id, status, url }
```

## Avalanche Classification Codes

### Type Codes
L=Loose, WL=Wet Loose, SS=Soft Slab, HS=Hard Slab, WS=Wet Slab, G=Glide, I=Ice Fall, SF=Slush Flow, C=Cornice Fall, R=Roof

### Destructive Size (D-Scale)
D1=Relatively harmless to people
D2=Could bury, injure, or kill a person
D3=Could destroy a car, damage a truck, destroy a wood frame house
D4=Could destroy a railway car, large truck, several buildings
D5=Could gouge the landscape, largest snow avalanche known

### Relative Size (R-Scale)
R1-R5: Very small to Major/maximum, relative to the path

### Primary Triggers
N=Natural, AS=Skier, AR=Snowboarder, AI=Snowshoer, AF=Foot penetration, AM=Snowmobile, AK=Snowcat, AA=Artillery, AE=Explosive (hand), AL=Avalauncher, AH=Helicopter explosive, AW=Wildlife

## Live Data Observations (2026-03-06)

### Avalanche Forecasts
- 19 products returned (16 zone forecasts + 3 regional discussions)
- Active conditions: wind slab and persistent slab problems across most zones
- Danger levels: considerable at alpine/treeline, moderate below treeline in most zones
- Some zones showing "noForecast" (likely seasonal — lower-elevation zones)
- 3-day outlook provided per forecast
- Forecasts issued daily ~4:30 PM MT

### Field Reports
- Rich data with inline observations (weather, snowpack, avalanche)
- Geo-located (lat/lon)
- Photos hosted on Cloudinary CDN with full/reduced/thumb sizes
- Professional reports from CAIC forecasters + public submissions
- Detailed snowpack analysis narratives

Example from Vail & Summit County (2026-03-05):
- Snowpack observation at 12,000 ft: "persistent slab problem still active and slow to heal"
- Cracking: Minor, Collapsing: Moderate
- 11 attached images with captions
- Detailed crown/flank analysis

## Access Characteristics

Authentication: None required (except AVID forecast, which uses proxy)
Rate limiting: Not documented, no evidence of limits in testing
Pagination: V2 endpoints use page/per params, no metadata returned
Data format: JSON
CORS: Not tested
User-Agent: caic-python uses standard aiohttp UA + version string

## Relevance to Summit Intelligence

### High Value
- Avalanche forecasts: 3-day danger ratings by elevation band (alpine/treeline/below treeline) — critical safety data for Colorado peak hiking
- Avalanche problems: type, likelihood, expected size, affected aspects/elevations
- Field reports: crowdsourced conditions from backcountry users — exactly the kind of community data Skurka says is essential
- Zone GeoJSON boundaries: can map peaks to forecast zones
- Weather observations from field reports: high-elevation weather data from actual backcountry locations

### Moderate Value
- Snowpack observations: cracking/collapsing indicators, weak layer analysis
- Regional discussions: broader weather/snowpack narrative context
- Weather station plots (classic site): visual time series for specific stations

### Considerations
- Undocumented API — could change without notice (design for flexibility, as steering docs recommend)
- V2 pagination lacks metadata — need careful implementation to avoid infinite loops
- Field report data quality varies (professional CAIC staff vs public submissions)
- Zone-based forecasts, not point-based — a single zone covers a large area
- Forecast products use polygon IDs (publicName) that need mapping to named zones
- Images on Cloudinary CDN — could hotlink or cache

### Integration Priority
HIGH — CAIC is the authoritative source for Colorado avalanche conditions. Every serious Colorado alpine hiker checks CAIC before a trip. This is non-negotiable for a Colorado-focused hiking app, especially for winter/spring shoulder season when avalanche danger is highest.

## Future Research (from caic-python roadmap)
The caic-python author notes these are not yet implemented:
- Weather forecast information (beyond what's in field reports)
- Weather station information and observation graphics
- Accident report details
- Further coverage of static reporting terms/abbreviations
