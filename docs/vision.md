# Vision

Where this project could go. Not a plan or commitment — a north star for foundation decisions. When designing data models, APIs, or architecture, check: "does this keep the door open?"

## Core: Outdoor Intelligence Platform

Multi-location weather comparison for Colorado peaks. Aggregates data from multiple sources, finds safe weather windows, recommends where and when to go.

## Who Is This For

Colorado-focused initially, architected for extensibility.

- **Serious peak-baggers** — tracking 14ers/13ers, planning around weather windows, care about conditions at altitude
- **Weekend hikers** — want a simple answer to "where should I go Saturday?"
- **Trail runners and endurance athletes** — training schedules, weather-sensitive workouts, performance tracking
- **Backcountry skiers** (future) — avalanche data, snowpack, different risk profile entirely
- **Casual outdoor enthusiasts** — lowest barrier to entry, just want good weather recommendations

The system should serve all of these eventually, but the first user is the serious Colorado hiker.

## Extended: Training-Aware Adventure Planning

Bridge the gap between training apps (Strava, TrainingPeaks, Garmin) and weather/conditions data. No product does this today.

- Schedule optimization — rearrange training plans around weather windows
- Goal tracking with weather awareness — "you want 10 thirteeners this summer, here are the windows"
- Progressive difficulty — suggest objectives matched to fitness progression
- Acclimatization tracking — flag when altitude exposure has decayed
- Weather-aware training plan adjustments — swap indoor/outdoor workouts based on forecast
- Post-activity reflection — performance normalized against conditions
- Seasonal planning — snowpack melt patterns, historical weather, peak window predictions

## Extended: AI-Native Interface

- Conversational interaction — "where should I hike Saturday?"
- Agentic workflows — multi-step planning that checks weather, evaluates routes, considers user context
- MCP server — weather data as tools for any AI assistant
- MCP Apps — interactive maps and dashboards rendered inside AI conversations

## Extended: Rich Visualization

- Interactive map with weather overlays, color-coded conditions
- 3D terrain rendering with weather data on slopes
- Topographic maps with slope angle visualization
- GPX route overlay with weather by elevation segment
- Elevation profile with conditions mapped to trail sections
- Time-lapse forecast — scrub a timeline, watch weather move across the map
- Risk heatmap — peaks × days, color-coded

## Extended: Social and Community

- Peak logging, trip reports, geotagged photos
- Crowd-sourced conditions reports feeding back into recommendations
- Training groups sharing weather windows
- Performance context — conditions-aware comparisons

## Extended: Adaptive Personalization

The system adapts to each user's flexibility, lifestyle, and interaction style — and evolves over time.

### Flexibility Spectrum
Users range from "wide open schedule, tell me what to do" to "I hike Saturday morning, just give me the briefing." The same intelligence powers all modes — what changes is how directive the system is, how much it initiates, and how much reasoning it shows.

### Configuration Layers (from explicit to inferred)
- Explicit settings — user states preferences, availability, goals directly
- Conversational context — "I'm on vacation next week" adjusts behavior without changing settings
- Learned patterns — system infers habits over time (always hikes Saturdays, prefers less crowded trails, ignores peaks below 13k)
- Aggregate intelligence — patterns across many users inform recommendations (collaborative filtering for outdoor adventure)

### Sensitivity
- Adapt when patterns change — don't push someone who's gone quiet
- Seasonal awareness — the system's tone and urgency should shift with the outdoor calendar
- Life context — retirement, injury recovery, new baby, job change all affect the relationship with the outdoors
- The system should feel like it understands you, not surveils you

### Interaction Styles
- Coach — "go here, do this, here's why"
- Advisor — "here are your options, here's what I'd suggest"
- Briefing — "here's what conditions look like for your usual plan"
- The style can be explicitly chosen, conversationally adjusted, or inferred from behavior

## Extended: Offline and In-the-Field

Colorado mountains don't have cell service. The most useful moment for weather and route data is when you're on the trail, which is exactly when you can't access it.

- Pre-trip briefing — downloadable summary of forecast, route, conditions, and decision points
- Offline map and route data — cached before departure
- "Go/no-go" decision framework — presented before you leave the trailhead, not at the summit

## Hard Problems

Honest notes about what makes this vision difficult:

- **Helpful vs. creepy** — personalization that feels like a thoughtful guide, not surveillance. This is a design problem, not a tech problem.
- **Forecast uncertainty** — weather forecasts are probabilistic. The system must communicate confidence levels, not just conditions. "70% chance of calm winds" is more honest than "calm winds."
- **Chicken-and-egg** — aggregate intelligence requires users, which requires a product worth using before the AI is smart. The core weather comparison must stand on its own.
- **Liability** — if the system says "go" and conditions are dangerous, that's a real concern. Recommendations need appropriate caveats and the system should err toward caution.
- **Data quality** — external APIs (NWS, CAIC) can be wrong, stale, or down. The system must surface data freshness and confidence, not hide it.

## Foundation Implications

Things to keep in mind during Phase 1 so we don't close doors:

### Data Model
- Store peak/trailhead locations as PostGIS geometry, not just lat/lon floats — enables spatial queries later
- User model should be extensible for profile, preferences, fitness data, goals, and interaction style — even if empty initially
- Activity/trip model should exist in the schema design thinking, even if not built yet
- Weather data should be stored with timestamps and location references that support historical queries
- Design for multiple data sources from the start — a source/provider abstraction, not NWS-specific fields
- User behavior events (what they searched, what they chose, what they ignored) should be storable — this feeds the learned patterns layer later

### API Design
- Response shapes should support both rich (web) and terse (SMS/conversational) consumers
- Endpoints should be composable — "get weather for peak X" is a building block that "compare peaks" and "recommend a hike" both use
- Design with tool use in mind — endpoints that an LLM can call need clean schemas, predictable inputs/outputs, and good error messages

### Architecture
- Keep the AI/agent layer separate from the data pipeline — the pipeline should work without AI, AI should be able to call the pipeline
- Event-driven patterns (Redis Streams) should support future subscribers — a training plan optimizer could subscribe to weather updates
- Auth should support user identity from the start, even if the first version is anonymous — retrofitting auth is painful
- Conversation memory is architecturally different from user profile storage — "you told me you're on vacation this week" needs session/context persistence, not just database fields

### Frontend
- Component architecture should support map views from the start — even if the first version is a simple data table
- Data visualization library choice matters — pick something that scales from simple charts to complex map overlays
