# Practitioner Perspectives on Backcountry Weather

Research date: 2026-03-06
This is not a data source — it's user research on how experienced hikers consume weather data.

## Andrew Skurka — "How to predict backcountry weather conditions"
Source: andrewskurka.com (professional backpacking guide, 30,000+ miles)

### What hikers care about most
1. Temperature: average high/low, extreme highs/lows
2. Precipitation: frequency, amounts, patterns
3. Humidity and wind are important but harder to find data for outside short-term forecasts

### The core problem Summit Intelligence should solve
"Accurate data for backcountry locations is more scarce, because:
- Fewer weather stations have been installed in remote locations
- Mountains make their own weather, causing conditions to vary significantly with elevation and geography"

Example given: Nederland CO vs Arapaho Peak — same area, 8 miles apart, 5,000 ft elevation difference, dramatically different weather. Also different from Winter Park at similar elevation but opposite side of Continental Divide.

### How trip length changes weather planning

Short trips (<5 days):
- Plan around seasonal averages + normal extremes
- Tweak last-minute based on actual forecast
- Forecasts trusted up to ~5 days

Medium trips (5-10 days):
- Forecasts "suggestive" but taken with grain of salt

Long trips (>10 days):
- Expect average conditions overall but more extremes
- "Weather becomes anybody's guess"

### Short-term planning workflow (what hikers actually do)
1. Night before departure: get NWS point forecast
2. Click specific location on NWS map (not nearest town — too different from backcountry)
3. May grab several forecasts: high points, low points, opposite sides of divides
4. Check Hourly Weather Forecast graph ("more useful than vague descriptions like 'chance of rain showers'")
5. Read Forecast Discussion for macro context

### Sources mentioned by Skurka and commenters

Short-term (forecast):
- NWS point forecast (primary) — specifically the hourly graph and forecast discussion
- mountain-forecast.com — mountain-specific forecasts
- OpenSnow — snow-focused forecasting
- CAIC (Colorado Avalanche Information Center)
- CalTopo weather forecast layers — interpolates between NWS 2.5km grid points, shows small-scale variability
- Windy compare tool (mentioned by 2025 commenter)
- Center for Western Weather Extremes (mentioned by 2025 commenter)
- NWS Weather Radio (NOAA) — real-time in-field weather
- inReach satellite communicator — in-field forecasts on longer trips
- US Navy FNMOC — 6-hour precipitation maps, long-range ensembles
- WeatherSpark — graphical climate variable representations
- NWS forecast tables (wrh.noaa.gov) — includes freezing level values

Long-term (seasonal planning):
- NCEI (National Centers for Environmental Information) — monthly climate normals, COOP stations, 1981-2010
- SNOTEL — temperature, precipitation, snowpack (western US)
- CalTopo SNOTEL layer — find stations near route
- SNOTEL Report Generator 2.0
- California DWR — state-specific weather/snowpack/river monitoring
- The Weather Scout (theweatherscout.com) — friendlier presentation of NCEI data

### Data adjustments hikers make manually
- Temperature lapse rate: 3°F per 1,000 ft (humid), 4°F (semi-arid), 5°F (arid)
- Precipitation increases exponentially with elevation
- Wet side vs rain shadow of divides matters enormously

### Key insight for Summit Intelligence
Skurka's workflow is exactly what Summit Intelligence should automate:
- He manually clicks multiple NWS point forecasts at different elevations
- He mentally adjusts for elevation and divide effects
- He cross-references hourly graphs with forecast discussions
- He checks multiple sources (NWS, mountain-forecast, OpenSnow, CAIC)

The app should do all of this automatically: multi-elevation forecasts along a route, divide-aware precipitation adjustments, source aggregation, and present it in a single view.

### CalTopo integration note (from Matt Jacobs comment)
CalTopo's creator commented on this post. CalTopo interpolates between NWS 2.5km grid points and visualizes the variability. He notes "clicking one grid square over on their point forecast tool can significantly change the forecasted wind, temperature or snowfall." This confirms the grid resolution issue we observed — Mt. Elbert's grid elevation was 3,144m vs the 4,401m summit.

### Additional sources to research
From this article and comments, sources not yet in our research:
- mountain-forecast.com — mountain-specific forecasts (need to investigate API/data access)
- OpenSnow — snow forecasting (need to investigate API)
- CalTopo weather layers — NWS grid interpolation
- WeatherSpark — climate visualization
- NCEI climate normals — historical averages
- The Weather Scout — NCEI data presentation
- US Navy FNMOC — precipitation maps, ensembles
- Center for Western Weather Extremes
- Windy — forecast comparison tool

---

## Andrew Skurka — "Be Prepared? But against what?"
Source: andrewskurka.com/be-prepared-but-against-what/

### The core philosophy
Two approaches to trip preparation:
1. "Catch-all kit" — pack your fears, carry too much, become a "Camper by Default" (bad)
2. "Know what you need to be prepared against" — assess conditions first, then select precisely the right gear/supplies/skills (good)

The second approach is what Summit Intelligence should enable: give users the data to be *precisely* prepared.

### Skurka's complete conditions checklist (the "~10 conditions")
This is effectively a product requirements list — every condition category a hiker needs to assess:

1. Climate/Weather
   - Average high/low and record high/low temperatures
   - Lapse rate adjustment: 3-5°F per 1,000 ft (humidity-dependent)
   - Average and record precipitation per month
   - Orographic lift effects on precipitation
   - Precipitation type (rain, snow, hail)
   - Precipitation frequency (constant vs sporadic)
   - Humidity
   - Wind
   - Cloud cover
   - Patterns: prevailing storm direction, seasonal patterns, ominous formations

2. Daylight
   - Hours between civil sunrise and civil sunset
   - Expect 30-60 min less with heavy cloud cover
   - Daily/weekly change rate
   - Moon cycle

3. Footing/Surface
   - Snow-covered vs snow-free
   - If snow: coverage amount, snowpack composition, daily/weekly changes
   - If snow-free: rocks, dirt, sand, vegetation, wet/dry/muddy, smooth/uneven

4. Vegetation
   - Types (trees, brush, none)
   - Thickness/density
   - Shifts by elevation, slope aspect, exposure
   - Allergens (poison ivy)
   - Combustibility for fires

5. Navigation aids
   - Visibility (open vs forested)
   - Topographical relief (subtle vs prominent features)
   - Trail tread quality
   - Signs, blazes, cairns, posts
   - Traffic level / social trails

6. Sun exposure
   - Altitude
   - Sun angle
   - Cloud or tree cover
   - Reflectivity (water, snow, ice)

7. Water availability
   - Distance, terrain, and time between sources
   - Reliability of sources

8. Problematic wildlife
   - Bears
   - "Mini bears" (mice, raccoons, marmots)
   - Food storage regulations

9. Insects
   - Types (mosquitoes, black flies, no-see-ums)
   - Peak intensity
   - Fluctuations by time of day, location, wind

10. Remoteness
    - Distance/time to closest trafficked road and town with services
    - Natural barriers to self-rescue (canyons, brush, rivers)
    - Cell reception

11. Natural hazards
    - Lingering snowfields
    - Avalanches
    - River fords
    - Flash floods
    - Tides
    - Lightning
    - High altitude

### Information sources Skurka recommends
- Climate atlas and historical weather data
- Landsat/satellite imagery (Google Maps satellite view)
- Geo-tagged photos (Google Maps)
- Topographical maps (CalTopo, GaiaGPS)
- Guidebooks, databooks, water charts
- Official info from land managers and trail associations
- Online communities and forums
- Local experts (backcountry rangers, lodge owners, experienced users)

### Product implications for Summit Intelligence

What Summit Intelligence can automate from this list:
- Climate/Weather: ✅ Core functionality (NWS, meteoblue, SNOTEL, etc.)
- Daylight: ✅ Calculable from lat/lon/date (sun/moon ephemeris)
- Footing/Surface: ⚠️ Partial — snowpack from SNOTEL/CAIC, trail surface from user reports
- Vegetation: ❌ Not from weather APIs — would need land cover data or user reports
- Navigation aids: ❌ Trail quality data — would need trail databases or user reports
- Sun exposure: ✅ Calculable from elevation + cloud cover forecasts + terrain analysis
- Water availability: ⚠️ Partial — stream gauge data exists, but backcountry source reliability is local knowledge
- Wildlife: ⚠️ Partial — bear activity reports from land managers, regulations from agency APIs
- Insects: ❌ No good programmatic source — community reports only
- Remoteness: ✅ Calculable from road/town databases + terrain analysis + cell coverage maps
- Natural hazards: ⚠️ Mixed — avalanche (CAIC), lightning (forecast), flash flood (NWS), snowfields (SNOTEL/satellite)

This gives us a clear picture of where Summit Intelligence adds the most value (weather, daylight, sun exposure, remoteness, hazards) vs where it would need community/crowdsourced data (footing, vegetation, navigation, insects, water).

---

## Andrew Skurka — Sample Conditions Assessment (Yosemite)
Source: andrewskurka.com/sample-environmental-and-route-condition-assessment/

This is a worked example of Skurka applying his conditions framework to a real 3-day Yosemite backpacking trip in mid-May. It shows exactly how an expert thinks through each condition category — and reveals the manual workflow Summit Intelligence should automate.

### How Skurka actually uses data (the manual workflow)

Climate/Temperature:
1. Look up average high/low for nearest weather station (Yosemite Valley, 4,018 ft) → 73°F / 42°F in June
2. Calculate elevation difference to route (7,000-8,000 ft → 3,000-4,000 ft higher)
3. Apply lapse rate (4°F per 1,000 ft for semi-arid) → subtract 12-16°F
4. Result: expect ~60°F highs, ~32°F lows at route elevation
- Source used: wrcc.dri.edu (Western Regional Climate Center — NCEI data)

Precipitation:
1. Look up monthly average for station (1.48 inches in June at valley floor)
2. Mentally adjust upward for higher elevation ("probably twice as much")
3. Assess likelihood: "possible but unlikely" for a 3-day window
4. Assess type: "nasty late-winter storm with rain/snow mix" if it does happen

Daylight:
- Source: timeanddate.com — civil twilight, sunrise/sunset, moon phase
- Key output: "more than 15 hours" → no headlamp hiking needed

Footing:
- Source: geo-tagged photos on Google Maps near the route
- Assessment: dirt, loose cobbles, rock slabs; early season = less dust

Vegetation:
- Sources: NPS website (vegetation zones by elevation), topo maps, geo-tagged photos
- Key output: Upper Montane Forest (6,000-8,000 ft), red fir/ponderosa, open floor, some chaparral

Water:
- Sources: topo maps (stream crossings), National Snow Analyses (NOHRSC — nohrsc.noaa.gov/nsa/)
- Key insight: seasonal sources reliable because "winter snow just recently melted off"

Wildlife:
- Source: NPS website — bear canister requirement, "mini bear" warnings

Insects:
- Source: backcountry ranger (Brian Robinson) + National Snow Analyses
- Reasoning: bugs worst after snowmelt + warm temps; snow just melted so "likely ahead of first hatch"

Natural hazards:
- Sources: topo maps (cliff exposure), ranger intel, SNOTEL data
- Assessed: cliff exposure at overlooks, Yosemite Creek swollen but low snow year, no avalanche terrain

Remoteness:
- Assessment: popular trailhead/trails but no cell reception even near Valley rim

### Key data sources from this example
- wrcc.dri.edu (Western Regional Climate Center) — historical climate normals by station
- timeanddate.com — sunrise/sunset/twilight/moon phase calculator
- Google Maps satellite view + geo-tagged photos — visual terrain/vegetation assessment
- nohrsc.noaa.gov/nsa/ (National Snow Analyses) — snowpack coverage maps
- NPS websites — regulations, vegetation info, wildlife warnings
- Topo maps (CalTopo/GaiaGPS) — water sources, terrain, hazard identification
- Local rangers — insect timing, current conditions, hazard intel

### What Summit Intelligence should generate automatically

This sample assessment is essentially the output format Summit Intelligence should produce. For a given route + date range, auto-generate:

1. Temperature forecast adjusted for route elevation (not just nearest station)
   - We already know NWS grid averages terrain (3,144m vs 4,401m for Elbert)
   - meteoblue's `&asl=` parameter could help, or apply lapse rate correction
2. Precipitation probability and type for the trip window
3. Daylight hours and moon phase (pure calculation)
4. Snow coverage status from SNOTEL + NOHRSC snow analyses
5. Water source reliability based on snowpack/streamflow data
6. Active wildlife warnings and food storage regulations
7. Hazard alerts: avalanche (CAIC), lightning forecast, flood risk
8. Remoteness score: distance to road, cell coverage

Things that still need human/community input:
- Trail surface condition (dusty? muddy? washed out?)
- Insect intensity (timing relative to snowmelt — could partially model this)
- Vegetation density for off-trail travel
- Social trail confusion at popular areas

### Additional sources to research
From all three Skurka articles combined:
- mountain-forecast.com — mountain-specific forecasts (need to investigate API/data access)
- OpenSnow — snow forecasting (need to investigate API)
- CalTopo weather layers — NWS grid interpolation
- WeatherSpark — climate visualization
- NCEI / WRCC climate normals — historical averages (wrcc.dri.edu)
- The Weather Scout — NCEI data presentation
- US Navy FNMOC — precipitation maps, ensembles
- Center for Western Weather Extremes
- Windy — forecast comparison tool
- NOHRSC National Snow Analyses — snow coverage maps (nohrsc.noaa.gov/nsa/)
- timeanddate.com — sunrise/sunset/moon phase API
- NPS APIs — regulations, closures, wildlife warnings
