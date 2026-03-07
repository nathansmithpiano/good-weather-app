# COtrip / CDOT Traveler Information Data Feeds — API Reference

> 🔑 **Auth:** API key via query param `apiKey=`. See `.env` → `COTRIP_API_KEY`

## Overview

COtrip is the Colorado Department of Transportation's (CDOT) traveler information platform. It provides a REST API with near real-time data about road conditions, weather stations, work zones, incidents, travel times, message signs, and snow plow locations across all CDOT-managed roadways in Colorado.

- Provider: Colorado Department of Transportation (CDOT)
- Base URL: `https://data.cotrip.org/api/v1`
- Format: GeoJSON (all endpoints return FeatureCollections)
- Auth: API key via query parameter `apiKey=`
- Documentation: User guide v1.6 (June 2025) — saved locally from `maps.cotrip.org/help/117`
- Subscription: https://manage-api.cotrip.org/subscriber/subscription
- Update frequency: Every 5 minutes
- No rate limit documented (but pagination defaults to 100 records per page, 10MB response limit)

## API Key

Key: See `.env` → `COTRIP_API_KEY`

## Endpoints

### 1. Road Conditions (`/roadConditions`)

Current road conditions as tracked by CDOT's traveler information system, updated by CDOT staff.

Live test: 198 road segments statewide

Parameters:
- `apiKey` (required)
- `id` — specific segment ID
- `limit` / `offset` — pagination
- `skipGeometry=true` — omit LineString geometry (dramatically reduces response size)

Each segment has:
- Route name, segment name, mile markers (primary/secondary)
- Start/end lat/lon coordinates
- LineString geometry (full road path — very large, hundreds of coordinate pairs)
- `currentConditions` array with multiple condition sources

Condition sources (`sourceType`):
- `OPERATOR` — human CDOT operator submitted (e.g., "4 - wet", "6 - snow", "6-8-10 snow, icy, snow packed")
- `NDFD` — imported from NWS National Digital Forecast Database (forecast text with snow accumulation, wind gusts)
- `MDSS` — imported from Maintenance Decision Support System

Condition IDs reference a separate conditions catalog (not in the public API). Observed values:
- 7 = "6 - snow"
- 9 = "4 - wet" or "9 - icy spots"
- 17 = "3 - dry"
- 47 = "forecast text included" (NDFD source, additionalData has the forecast)

Sample condition (live, 2026-03-06):
```
CO 14, Walden area
  [NDFD] forecast text included | Slight chance of Light Snow. Expect up to 2 inches of new snow accumulation. Wind gusts of up to 34 mph
  [OPERATOR] 6-8-10 snow, icy, snow packed
```

### 2. Weather Stations (`/weatherStations`)

CDOT's own roadside weather stations (RWIS — Road Weather Information Systems). Only the most recent observations are available.

Live test: 172 stations statewide, 27 within 50 miles of Mt. Elbert

Parameters:
- `apiKey` (required)
- `id` — specific station ID
- `limit` / `offset` — pagination

Each station has:
- Name, route, mile marker, direction, communication status
- Point geometry (lat/lon)
- `sensors` array with current readings

Sensor types (from user guide, all metric units):
- Atmospheric: temperature (°C), max/min temperature, dew point, relative humidity (%), atmospheric pressure (inHg), wet bulb temperature
- Wind: average wind speed/direction, gust speed/direction, spot wind speed/direction (m/s)
- Precipitation: present (y/n), rate (m/s), situation, start/end time, accumulation (1h/2h/3h/6h/12h/24h in meters)
- Visibility: meters
- Snow: snowfall accumulation rate, adjacent snow depth, roadway snow depth, roadway snow pack depth, ice thickness (all meters)
- Solar: radiation (W/m²), total sun (W/m²)
- Road surface: temperature, salinity, freeze point, status, friction index, water depth, conductivity, type, black ice signal
- Road subsurface: temperature, status, type

Nearest station to Mt. Elbert: Independence Pass (CO-82W MP 62) — 6.5 miles, elevation ~12,095 ft
Other nearby mountain stations: Fremont Pass (25 mi), Vail Pass Summit (34 mi), Dowd Junction (38 mi)

### 3. Incidents (`/incidents`)

Currently open/active incidents. Closed incidents are removed from the feed.

Live test: 59 active incidents statewide

Each incident has:
- Type (e.g., "Chain Law Code 18", "Disabled Vehicle", "1 Vehicle Crash", "Snow Removal Operations")
- Severity (minor/moderate/major)
- Status ("confirmed report", etc.)
- Route, mile marker, direction
- Lane impacts with closure details (IEEE 1512 hex-encoded lane configuration)
- Traveler information message (human-readable summary)
- Response agencies with dispatch/arrival/departure times
- Communication activity log
- Detours with WKT geometry
- Injury/fatality/vehicle counts
- Vehicle restrictions (height, length, width, weight)

### 4. Planned Events (`/plannedEvents`)

Currently pending and open planned events (construction, paving, signal work, etc.).

Live test: 198 active planned events statewide

Each event has:
- Type (e.g., "Construction Work", "Paving Operations", "Traffic Signal Installation")
- Route, direction, mile markers
- Schedule with recurrence (days of week, start/end times)
- Lane impacts and closures
- Detours with WKT geometry
- Contact information
- Traveler information message

### 5. Connected Work Zones (`/cwz`)

CWZ v1.0 standard format. Generated from planned events.

Additional query parameters beyond standard pagination:
- `after` — ISO8601 datetime filter for updates
- `latitude`, `longitude`, `radius_m` — geospatial query
- `route_id`, `start_mm`, `end_mm` — route/milepost filter

### 6. WZDx Work Zones (`/wzdx`)

Work Zone Data Exchange v4.2 standard format. Same query parameters as CWZ.

Standard: https://github.com/usdot-jpo-ode/wzdx

### 7. Destinations / Travel Times (`/destinations`)

Estimated travel times for standard road segments (e.g., "Silverthorne to DEN/C-470").

Live test: 160 destination segments

Each destination has:
- Name (e.g., "070E201 Frisco (VMS) to DEN/C-470")
- Travel time in seconds (e.g., 7740 = 129 minutes)
- Segment parts with route and mile markers
- MultiLineString geometry

### 8. Message Signs (`/signs`)

CDOT traffic message signs (DMS — Dynamic Message Signs) with current displayed messages.

Live test: 1,134 signs statewide

Each sign has:
- Name, public name, route, mile marker, direction
- Communication status ("operational", "error", "disabled", "suspect")
- Display status ("on" = showing message, "off" = blank)
- Message text, NTCIP markup, and optional Base64 image preview

### 9. Snow Plows (`/snowPlows`)

Real-time snowplow positions, speed, bearing, and status.

Live test: 4,400 vehicles statewide (includes non-plow vehicles — fleet types: Heavy, Patrol, Passenger, Light, Unknown)

Each vehicle has:
- Vehicle ID, fleet type, vehicle type/subtype
- Position (lat/lon), bearing, speed (mph), odometer
- Status: Active/Inactive/Stopped/Unknown with info (e.g., "Driving", "Parked")
- Data source and collection timestamp

Note: Snow plow vehicles may be repurposed during non-winter months.

## Pagination

All endpoints use cursor-based pagination:
- `limit` parameter controls page size (default 100, subject to 10MB response limit)
- Response header `Next-Offset` contains the cursor for the next page
- When `Next-Offset` is `None`, there are no more records
- Response header `Page-Size` shows the number of items returned
- Response header `Timestamp` shows epoch time with subsecond precision

## Relevance to Summit Intelligence

### High Value
- Road conditions: Critical for approach road status to trailheads. CDOT operators report real conditions (wet, snow, icy) on mountain highways. NDFD forecasts embedded in condition data provide snow accumulation and wind gust forecasts for road segments.
- Weather stations: 172 RWIS stations with road surface conditions, temperature, wind, visibility, precipitation. Independence Pass station is 6.5 miles from Mt. Elbert. These complement Synoptic Data stations — CDOT stations have unique road surface sensors (friction, freeze point, black ice) not available elsewhere.
- Incidents: Chain law enforcement, road closures, crashes affecting access routes.
- Snow plows: Real-time plow activity indicates active snow removal — useful for "is the road being cleared?" intelligence.

### Moderate Value
- Planned events: Construction/paving on approach roads could affect access.
- Travel times: Estimated drive times to trailheads from common origins.
- Message signs: Active warnings (e.g., "CHAIN LAW IN EFFECT", "ROAD CLOSED AHEAD").

### Lower Value (for hiking use case)
- Work zones (CWZ/WZDx): Detailed lane closure data more relevant for commercial vehicles.

### Key Insight: Road Surface Intelligence
CDOT weather stations provide data no other source has — road surface temperature, friction index, freeze point, black ice detection, and snow pack depth ON THE ROAD. Combined with CDOT operator condition reports, this gives Summit Intelligence the ability to answer "can I actually drive to the trailhead?" — a question that weather forecasts alone can't answer.

### Integration Strategy
- Road conditions + incidents: Poll every 5 minutes for approach routes to active peaks
- Weather stations: Use as supplementary observation source alongside Synoptic Data (CDOT stations have road-specific sensors Synoptic doesn't)
- Snow plows: Real-time indicator of active road maintenance during storms
- No authentication complexity — simple API key in query string
- GeoJSON format makes spatial queries straightforward
- `skipGeometry=true` on road conditions is essential — geometry data is massive (hundreds of coordinate pairs per segment)
