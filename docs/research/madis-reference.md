# MADIS Research

> 🔓 **Auth:** LDM subscription or HTTPS access with NOAA approval. Not a simple REST API.

Research date: 2026-03-06
Sources: madis-data.ncep.noaa.gov, madis.ncep.noaa.gov, local MADIS API v4.7 package (~/Downloads/madis-4.7)

## Overview

NOAA's Meteorological Assimilation Data Ingest System. Ingests observational data from thousands of sources, applies quality control, distributes integrated datasets. This is the upstream system NWS API uses for observation QC — accessing MADIS directly bypasses the ~20 min NWS delay.

- Main site: https://madis.ncep.noaa.gov/
- Distribution services: https://madis-data.ncep.noaa.gov/
- Current version: 4.7 (May 2025)
- Archive goes back to July 1, 2001 for most datasets

## Data Processing

- Processed every 5 minutes (vs NWS API's ~20 min delay)
- Hourly file structure (HH00-HH59)
- Late-arriving data recovered daily at 1, 7, and 35 days back

## Colorado Mountain-Relevant Networks

- SNOTEL: 899 stations in Western US — snow depth, SWE, snowfall (public, Level 3)
- CAIC: 68 stations, 42 active — avalanche weather (NOAA-only, Level 4)
- Colorado DOT (CDOT): 162 stations via MesoWest — highway/pass conditions (public, Level 3)
- AVALANCHE: 86 stations via MesoWest (public, Level 3)
- RAWS: 2,408 stations nationwide — fire weather, often high-elevation remote (public, Level 3)
- HADS: 5,750 stations (snow subset) — hydrometeorological (public, Level 3)
- CoCoRaHS: 83,853 stations — community observers (public, Level 3)
- Colorado State AgMet: 91 stations, 79 active

Total snow provider sites: 112,067 (1,523 active as of March 2026)

## Access Methods

### Text/XML Web Service (simplest for prototyping)
- Guest surface dumps: https://madis-data.ncep.noaa.gov/public/sfcdumpguest.shtml
- Public surface dumps: https://madis-data.ncep.noaa.gov/public/sfcdump.shtml
- Hydro guest dumps: https://madis-data.ncep.noaa.gov/public/hydrodumpguest.shtml
- Surface observations only (not all datasets)
- Graphical displays also available for surface, aircraft, metadata

### Direct HTTPS netCDF Download (no registration needed)
- Snow: https://madis-data.ncep.noaa.gov/madisPublic1/data/LDAD/snow/netCDF
- Mesonet: https://madis-data.ncep.noaa.gov/madisPublic1/data/LDAD/mesonet/netCDF
- METAR: https://madis-data.ncep.noaa.gov/madisPublic1/data/point/metar/netcdf
- Hydro: https://madis-data.ncep.noaa.gov/madisPublic1/data/LDAD/hydro/netCDF
- Files: yyyymmdd_hhmm.gz (~60 GB/hour compressed, several GB uncompressed)
- Parse with Python xarray or netCDF4 library

### FTP/LDM
- Real-time data feeds in netCDF format
- Recommended for continuous/production access

### Fortran API (NOT a REST API)
- Subroutine library that reads netCDF files
- Workflow: MINIT (init dataset) → M*STA (get stations) → MGET* (get data + QC)
- Filtering: MSETWIN (time window), MSETDOM (spatial domain via lat/lon box or projection),
  MSETQC (QC level filter), MSETSNOWPVDR (filter by snow provider)
- Not practical for modern web apps — use Text/XML or HTTPS+netCDF instead
- Local reference: ~/Downloads/madis-4.7/

### Deprecated
- OPeNDAP — removed as of MADIS v3.9

## Authentication & Registration

- Guest access: limited data via Text/XML viewer, no registration
- Public HTTPS netCDF: no registration needed for current data
- Full access: formal Data Application Form required
  - https://madis.ncep.noaa.gov/data_application.shtml
  - Applications received by Thursday COB → processed following Monday
  - Requires: name, address, org info, IP address, dataset selection
- Restriction levels:
  - Level 2: government, research, education
  - Level 3: public, full distribution
  - Level 4: NOAA only

## Costs / Limits

- Free for public/research use
- No explicit rate limits documented for web services
- Web service not designed for high-frequency polling — use FTP/LDM for production
- No explicit SLA

## Data Redistribution Policy

- Cannot redistribute or display on web pages without notifying NOAA
- Restricted data (non-"full distribution") cannot be redistributed at all
- Attribution requested for publications/web pages using provider data

## Available Data Variables

### Snow
- `SD` — snow depth (mm), QC level 2
- `SF6` — snowfall last 6h (mm), QC level 2
- `SF24` — snowfall last 24h (mm), QC level 2
- `SWED` — snow water equivalent depth (mm), QC level 2
- `SWE24` — snow water equivalent 24h (mm), QC level 2
- `SWE6` — snow water equivalent 6h (mm), QC level 2
- `RMK` — snow report remarks (code: 0=none, 1=estimate, 2=melted during obs, 3=melted on landing)
- `SUBPVDR` — subprovider name (char, 11 chars) — identifies smaller network within a mesonet

### Mesonet Surface (highlights)
Standard weather: temperature, dewpoint, humidity, wind (direction/speed/gust), pressure, visibility, sky cover (up to 6 layers)

Precipitation:
- Accumulation at 5m/10m/15m/1h/3h/6h/12h/18h/24h intervals, plus since midnight and total
- Precipitation rate, intensity (none/light/moderate/heavy), type (rain/snow/mixed/freezing rain/sleet/hail/ice pellets)

Road conditions (from RWIS/DOT stations):
- Road temperature, subsurface temperature (up to 4 sensors)
- Road state: dry/moist/wet/ice/frost/snow/black ice/slush (coded)
- Road liquid depth, ice percentage, chemical treatment status
- Road snow depth, snowpack depth
- Black ice detection, visibility situation (fog/blowing snow/smoke/dust/sun glare)

Soil: moisture (tension + percent), temperature

Fire weather: fuel moisture, fuel temperature

Solar radiation: diffuse, direct, global — at instantaneous/5m/15m/1h/24h intervals

Other: GPS precipitable water vapor, sea surface temperature, mean lower low water

### Hydro
- Precipitation at 5m/1h/3h/6h/12h/24h intervals
- River stage (m) and river flow (m³/s)
- Station location, elevation, lat/lon

### Aircraft
- Wind: direction, speed, u/v components at flight altitude
- Temperature, dewpoint, relative humidity at altitude
- EDR (Eddy Dissipation Rate) — turbulence measurement
- Turbulence index (0-20 scale derived from EDR)
- Icing condition (present/not present)
- Pressure altitude / geometric height
- Phase of flight (level, ascending, descending)
- Airport profiles: vertical soundings (up to 200 levels) during takeoff/landing
- Real-time data is airline-proprietary; archived data is unrestricted

## QC System

Three levels:
- Level 1: validity checks, position consistency, provider QC
- Level 2: internal consistency, temporal consistency, time-height consistency, model consistency, statistical spatial consistency, hydrostatic, super adiabatic lapse rate, wind shear
- Level 3: spatial consistency check

Data descriptor codes:
- `Z` — preliminary, no QC applied
- `C` — coarse pass (passed level 1)
- `S` — screened (passed levels 1 and 2)
- `V` — verified (passed levels 1, 2, and 3)
- `X` — rejected/erroneous (failed level 1)
- `Q` — questioned (passed level 1, failed 2 or 3)
- `G`/`B` — subjective good/bad (manual intervention)

Detailed per-check results available via bitmask system.
Full QC documentation: ~/Downloads/madis-4.7/doc/qc_info.txt

## Gotchas

- CAIC data (most valuable for avalanche) is NOAA-only access (Level 4)
- Fortran API + netCDF format — needs library work for modern languages
- Complex QC flag system to understand (see ~/Downloads/madis-4.7/doc/qc_info.txt)
- Station reliability varies (volunteer networks have gaps)
- Documentation somewhat dated (web pages last updated ~2018, but API package is current)
- Hourly data files are massive (~60 GB compressed) — need to filter, not download everything

## What MADIS Provides That NWS API Does Not

- Real-time station observations (NWS API is primarily forecasts + limited observations)
- Snow-specific observations: snow depth, SWE, snowfall amounts from station networks
- Direct access to SNOTEL, RAWS, CDOT, CoCoRaHS, and other mesonet station data
- Faster observation freshness (5 min processing vs NWS API's ~20 min)
- Higher station density in mountain areas (mesonets, volunteer networks)
- Quality control flags and raw vs QC'd data options
- Aircraft observations: wind/temp/humidity at altitude, turbulence (EDR), icing conditions
- Hydrological surface data
- Vertical atmospheric profiles (radiosondes, profilers, aircraft profiles at airports)
- Historical archive back to July 2001
