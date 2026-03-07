# AWS Terrain Tiles & Slope Analysis

**Source:** https://registry.opendata.aws/terrain-tiles/
**Reference implementation:** https://github.com/kylebarron/serverless-slope
**Reviewed:** 2026-03-06
**Category:** Terrain data / DEM / Slope analysis

## What It Is

A global bare-earth digital elevation model (DEM) dataset hosted as AWS Open Data on S3. Free to access, no authentication required. Managed by Mapzen (Linux Foundation project).

## Access

- S3 bucket: `s3://elevation-tiles-prod` (us-east-1)
- EU replica: `s3://elevation-tiles-prod-eu` (eu-central-1)
- No AWS account required for read access
- CLI: `aws s3 ls --no-sign-request s3://elevation-tiles-prod/`

## Data Formats Available

Multiple encoding formats in the same bucket, organized by zoom level (z/x/y tile coordinates):

- **Terrarium PNG** — elevation encoded in RGB channels (R×256 + G + B/256 − 32768 = meters)
- **Mapbox RGB** — similar encoding, different formula
- **GeoTIFF** — standard raster format, direct elevation values
- **Skadi HGT** — SRTM-compatible format

## Resolution

Resolution depends on zoom level. At zoom 15, tiles cover ~1km² with sub-meter pixel resolution. The underlying data blends multiple sources:
- SRTM (Shuttle Radar Topography Mission) — ~30m resolution globally
- NED (National Elevation Dataset) — ~10m resolution for US
- ETOPO1 — 1 arc-minute for ocean bathymetry

## Why This Matters for Summit Intelligence

### 1. Avalanche Terrain Assessment
CAIC provides avalanche *danger ratings* by zone (e.g., "Considerable" for Sawatch Range). But danger rating alone doesn't tell you if YOUR specific route crosses avalanche-prone terrain. That requires knowing the **slope angle** at each point along the route:
- < 25°: Generally safe from avalanche initiation
- 25-30°: Possible avalanche runout zone
- **30-45°: Prime avalanche starting zone** (most avalanches release on 35-45° slopes)
- > 45°: Too steep to hold significant snow accumulation (sluffs instead of slabs)

Combining CAIC zone forecast + slope angle along a route = actual avalanche risk for that specific trip.

### 2. Slope Aspect (Direction the Slope Faces)
Computed from the same DEM data as slope angle. Critical for:
- **Snow conditions:** North-facing slopes hold snow/ice much longer; south-facing slopes get solar radiation and melt earlier
- **Wind loading:** Leeward slopes accumulate wind-deposited snow (wind slabs)
- **Temperature:** South-facing slopes are warmer; north-facing slopes can be 10-15°F colder
- **Trail conditions in shoulder season:** A north-facing approach may have snow/ice when the south-facing route is clear

### 3. Trail Difficulty & Exposure
- Steep sections correlate with scrambling, fall risk, exposure
- Can classify route segments: gentle approach → steep scramble → exposed ridge
- Maps to Skurka's conditions checklist "terrain" category
- The 14ers MCP project has static difficulty ratings per route; DEM analysis could validate or refine these dynamically

### 4. Wind Exposure Modeling
- Ridgelines and exposed slopes vs. sheltered valleys
- Combined with wind forecast data (from NWS, meteoblue, Open-Meteo), can estimate actual wind exposure along a route
- Topographic sheltering is a major factor in perceived conditions

### 5. Elevation Profiles
- Given a GPX track, sample the DEM to generate accurate elevation profiles
- Calculate total gain/loss, identify the steepest sections
- Validate route descriptions ("1,000 ft gain in the last 0.5 miles")

## How Slope Is Computed

From the `serverless-slope` reference implementation:

1. Fetch elevation tile(s) covering the area of interest
2. Decode pixel values to elevation in meters
3. Compute gradient using neighboring cells (finite differences)
4. Slope angle = arctan(rise/run) where rise = elevation difference, run = cell size in meters
5. Aspect = direction of steepest descent (0-360°, north=0)

Standard GIS operation — `numpy.gradient()` or GDAL's `gdaldem slope` command.

**Known issue from the reference repo:** Z-scaling can produce lesser slopes than `gdaldem` precomputed tiles. Need to verify cell size calculations account for latitude-dependent meter-per-degree conversion.

## Cost

The data is free. Compute cost depends on approach:
- **Serverless (Lambda):** ~$5.70/1M tile requests (from reference repo analysis)
- **Pre-compute for Colorado:** Could pre-compute slope/aspect for all Colorado 14er/13er routes and cache results. Colorado's mountain terrain is a small subset of global data.
- **On-demand for GPX routes:** Fetch tiles along a route, compute slope/aspect, cache per-route. Minimal cost.
- **Cloudflare caching** in front of Lambda makes repeated requests nearly free.

## Related Tools & Resources

- **Caltopo** (https://caltopo.com) — the standard backcountry mapping tool, uses slope-angle shading with the color scheme this project replicates
- **GDAL `gdaldem`** — command-line tool for slope/aspect/hillshade from DEM data
- **Open-Meteo Elevation API** — returns elevation for coordinates (uses similar DEM data, 90m resolution). Already in our Open-Meteo research.
- **nst.guide** — referenced in the repo as having precomputed slope tiles via `gdaldem`

## Integration Priority

**Medium-term.** Not needed for MVP weather comparison, but becomes important when we add:
- Route-specific risk assessment (combining CAIC forecast + terrain analysis)
- GPX route analysis and visualization
- 3D terrain visualization with weather overlays
- "Is this route safe today?" recommendations that account for terrain, not just weather

## Relationship to Other Research

- **CAIC** (caic-api-reference.md): Provides avalanche danger ratings by zone; terrain tiles provide the slope angle to determine if a specific route is in avalanche terrain
- **Skurka practitioner perspectives** (practitioner-perspectives.md): Terrain is one of the 11 conditions categories; slope/aspect data enables automated terrain assessment
- **Open-Meteo** (pending): Elevation API uses similar DEM data; pressure level data at specific altitudes complements terrain-aware forecasting
- **14ers MCP prior art** (prior-art-14ers-mcp.md): Has static route difficulty ratings; DEM analysis could dynamically validate/refine these
