# Prior Art: 14ers MCP OpenAI Apps

**Source:** https://github.com/jjjulllesss/14ers-mcp-openai-apps
**Reviewed:** 2026-03-06
**Purpose:** Analyze a similar project for lessons learned and gap identification

## What It Is

A ChatGPT Apps MCP server providing Colorado 14er information through interactive widgets. Users ask natural language questions about mountains, routes, and weather; the server returns structured data rendered as Leaflet maps, info cards, route lists, and weather carousels.

## Tech Stack

- Python FastMCP server + PostgreSQL (Supabase-hosted)
- React + TypeScript + Vite for widget rendering (OpenAI Apps SDK UI components)
- Tailwind CSS, Leaflet.js (maps), Embla Carousel (weather)
- Supabase Storage for static assets (mountain images)
- Deployed on Alpic (MCP hosting)
- 1,527 lines in a single `server.py` file

## Data Sources

### Mountain & Route Data (Static Database)
- Pre-loaded PostgreSQL tables: `mountains` and `routes`
- Mountains: name, rank, elevation, range, county, lat/lon, nearby towns, image, URL, description
- Routes: name, difficulty (Class 1-5), roundtrip distance, elevation gain, snow/standard flags, risk factors (exposure, rockfall, route finding, commitment), URL
- 7 mountain ranges enumerated: Elk, Front, Mosquito, San Juan, Sangre de Cristo, Sawatch, Tenmile
- Data appears sourced from 14ers.com (fields include `mountain_url` and `route_url`)

### Weather (NWS API Only)
- Single source: NWS `/points/{lat},{lon}` → `/gridpoints/.../forecast`
- Standard forecast endpoint (not hourly) — returns ~7 day/night period pairs
- Extracts: temperature, wind speed/direction, short forecast, detailed forecast, precipitation probability, icon URL
- No elevation correction — passes raw summit coordinates to NWS
- No fallback weather source

## 4 MCP Tools Exposed

1. `get_mountains` — search/filter mountains by elevation, range, county, name, rank
2. `get_mountain_info` — detailed info for a specific peak + route count
3. `get_mountain_routes` — search/filter routes by difficulty, distance, elevation gain, risk
4. `get_mountain_weather` — NWS forecast for a peak by name (looks up coordinates from DB)

## Architecture Patterns Worth Noting

### Structured Content + Formatting Instructions
Each tool returns both `content` (text for the LLM) and `structuredContent` (JSON for the widget). The structured content includes a `formatting_instructions` field that tells the LLM how to behave:
- "Don't repeat data already shown in the widget"
- "Focus on insights, patterns, recommendations"
- "Suggest next actions (check routes, check weather)"

This is a clever pattern — the MCP server controls LLM behavior per-tool without prompt engineering on the client side.

### Widget Registration
Widgets are registered as MCP resources with template URIs (`ui://widget/mountains.html`). HTML is loaded from an `assets/` directory, built by Vite, and uploaded to Supabase Storage with version hashing.

### Input Validation
Pydantic models validate all tool inputs with field validators, enums for mountain ranges, and range constraints. Defaults are applied server-side (e.g., `order_by="elevation"`, `order_direction="DESC"`).

## Gaps Relative to Summit Intelligence

### Elevation-Corrected Forecasts
**Their approach:** Raw NWS grid forecast at summit coordinates.
**The problem:** NWS grid elevation for Mt. Elbert is ~3,144m (10,315 ft), not the actual summit at 4,401m (14,440 ft). The forecast they show for a 14er summit is actually for ~10,300 ft — off by 4,000+ feet.
**Our solution:** meteoblue `&asl=4401` override, Open-Meteo `&elevation=4401` parameter, and pressure level data at 600 hPa (~4.2 km). Our live testing showed a 6.4°C temperature difference and 9.3°C wind chill difference between grid elevation and summit.

### Hourly Data
**Their approach:** Standard NWS forecast (day/night periods only, ~3.5 days).
**Our solution:** NWS hourly (156 periods, ~6.5 days), meteoblue hourly (169 points, 7 days), Open-Meteo 15-minutely via HRRR.

### Multi-Source Weather
**Their approach:** NWS only, with ~300 lines of error handling and no fallback.
**Our solution:** NWS, meteoblue, Open-Meteo, Synoptic Data (170,000+ stations) — redundancy and cross-validation.

### Avalanche Data
**Their approach:** None.
**Our solution:** CAIC API (10 backcountry zones, 21 weather stations, field reports).

### Snowpack & Station Observations
**Their approach:** None.
**Our solution:** Synoptic Data (95 stations within 30 mi of Elbert, highest at 12,704 ft), AWDB/SNOTEL (SWE, snow depth, temperature), CAIC weather stations.

### Road Conditions
**Their approach:** None.
**Our solution:** COtrip/CDOT API (road conditions, RWIS stations with surface temp/friction/black ice, incidents, snow plows). Independence Pass RWIS is 6.5 mi from Elbert.

### Historical Data & Climate Normals
**Their approach:** None — can't answer "what's typical weather on Elbert in July?"
**Our solution:** Open-Meteo Historical Weather API (ERA5 back to 1940, IFS 9km from 2017), Open-Meteo Historical Forecast API (archived model runs from 2022).

### Weather Window Optimization
**Their approach:** LLM picks "best day" from raw forecast data via prompt instructions.
**Our solution:** Algorithmic weather window scoring across multiple variables (temperature, wind, precipitation probability, cloud cover, lightning risk) with time-window optimization.

### Conditions Checklist
**Their approach:** Route risk factors (exposure, rockfall, route finding, commitment) — static, per-route.
**Our solution:** Skurka's 11-category dynamic conditions assessment mapped to real-time data sources (precipitation, wind, temperature, visibility, lightning, UV, air quality, snow conditions, water crossings, daylight, wildlife).

## Lessons Learned

1. **MCP + widget delivery is validated** — the pattern works in production with ChatGPT
2. **14ers.com is a data source** for route-level metadata (difficulty, risk factors, distances)
3. **NWS API alone is insufficient** for mountain weather — no elevation correction, no hourly granularity, no apparent temperature
4. **Single-source weather is fragile** — their extensive error handling (~300 lines) suggests reliability issues
5. **Static route risk data is useful** but needs to be combined with dynamic conditions
6. **LLM-side "best day" selection** works for demos but isn't rigorous enough for safety-critical recommendations
7. **Supabase as a hosting pattern** for both database and static assets is simple and effective for a small project

---

## Author Blog Post

**Source:** https://medium.com/@j.mermethusson/climbing-high-with-ai-building-a-14ers-guide-with-chatgpt-apps-and-mcp-b482efe9602e
**Author:** Jules Mermet-Husson — Cloud Solution Architect at Ateme, Denver-based, French expat, mountain enthusiast
**Published:** 2025-11-26

### Development Process Insights

**Design-first approach emphasized.** Author stresses not jumping into code — define use cases first, then tools, then components. References OpenAI's planning docs:
- https://developers.openai.com/apps-sdk/plan/use-case
- https://developers.openai.com/blog/what-makes-a-great-chatgpt-app

**Self-described "not a developer"** — used AI code editor with 4 MCP servers to assist:
- Supabase MCP (database interaction from editor)
- Alpic MCP repo via gitmcp.io (deployment templates)
- ChatGPT Apps SDK examples via gitmcp.io (reference implementation)
- UI Toolkit repo via gitmcp.io (widget building)

This is notable — the entire project was built with heavy AI assistance by a cloud architect, not a software engineer. Explains the single 1,527-line server.py and some of the architectural choices.

### Testing Insights

**Ngrok required for testing** — MCP server must be publicly accessible to OpenAI's servers. Two tunnels needed: one for MCP server, one for UI assets. Testing phase described as "long but instructive."

**LLM output formatting was a problem.** Raw weather data returned as a bulleted list was "hard to read." The fix was adding `formatting_instructions` to the structured content to guide the LLM toward tables and emojis. This evolved from a bad experience into the pattern we see in the final code.

**MCPJam recommended for debugging** (https://www.mcpjam.com/) — visualizes MCP request/response flow.

### Deployment

**Alpic** (https://alpic.ai/) — MCP-native hosting platform. Deploys from GitHub, manages environments (dev/staging/prod), provides MCP-specific metrics and logs. Worth knowing about for our MCP server deployment.

**ChatGPT Plus required** — users need Plus plan, enable "Developer Mode" in Settings > Apps and Connectors, then add the Alpic URL as a new application.

### Key Takeaway for Summit Intelligence

The author's journey validates that the MCP + ChatGPT Apps pattern is accessible even to non-developers, but the result is a thin wrapper around static data + raw NWS. The "hard parts" we're tackling — elevation correction, multi-source fusion, algorithmic weather windows, safety-critical recommendations — are exactly what separates a demo from a useful tool. The blog also confirms that MCP protocol will officially support UI components (linked to https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/), which means our MCP server plan has long-term protocol support.

### Referenced Tools & Resources
- **Alpic** (https://alpic.ai/) — MCP-native hosting platform
- **MCPJam** (https://www.mcpjam.com/) — MCP debugging/visualization tool
- **gitmcp.io** — turns GitHub repos into MCP-accessible references for AI editors
- **14ers.com** — the canonical Colorado 14er resource (route data source)
- **OpenAI Apps SDK examples** — https://github.com/openai/openai-apps-sdk-examples
- **MCP Apps announcement** — https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/
