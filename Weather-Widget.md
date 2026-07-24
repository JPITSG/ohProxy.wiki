# Weather Widget

The `/weather` endpoint renders a self-contained forecast widget designed to be embedded as a **Webview** in a sitemap (the dashboard appends the current theme automatically). It is served straight from the local Weatherbit cache - the page itself never calls the Weatherbit API.

```
☁☀  16°C  Few clouds                    [💧 79%] [🌬 13 km/h NW] [UV 8] [↑ 04:45] [↓ 20:37]
          H 20°  L 12°  ·  City

 Today    Sat     Sun     Mon     Tue     Wed     Thu
 [icon]  [icon]  [icon]  [icon]  [icon]  [icon]  [icon]
 💧50%           💧85%
 12° 20° 15° 24° 18° 28° 13° 21° 13° 21° 16° 25° 18° 28°
 ▂▄▆░░   ░▃▅▆░   ░░▄▆█   ▂▄▅░░   ▂▄▅░░   ░▃▅▇░   ░░▄▆█
```

## What it shows

| Area | Content |
|------|---------|
| Hero band | Current temperature and conditions (from the cached current-conditions pull), today's high/low, city name, and chips for humidity, wind speed + direction, UV index, sunrise and sunset |
| Hero scene | An animated icon matched to the current conditions - sun with slowly rotating rays, drifting clouds, falling rain, snow, fog, lightning; after sunset clear/partly skies switch to a moon (shaped by the real moon phase) with stars |
| Forecast strip | One card per forecast day: weekday, date, condition icon, chance of precipitation (droplet, or snowflake on snow days), low/high temperatures, and a temperature range bar |
| Range bars | Each day's low→high span is positioned inside the whole week's range on a shared cold→hot color gradient, so days are visually comparable at a glance (the style familiar from phone weather apps) |
| Background | A subtle atmospheric wash tinted by condition (warm gold for sun, deep indigo with stars at night, cool blue for rain, pale for snow/fog) that drifts very slowly; tuned separately for dark and light themes |
| Footer | Paging dots when not all days fit, and an "Updated N minutes ago" age label based on the cache file's timestamp |

All icons are inline vector graphics rendered by the server - the Weatherbit icon PNGs are no longer used by the page.

## Interaction

| Gesture | Action |
|---------|--------|
| Swipe left/right (touch) | Page through forecast days one step at a time |
| Tap/click a paging dot | Jump to that page |
| Hover a day card (mouse) | Card lifts with a highlight; the tooltip shows the day's full condition text |

## Layout behaviour

The widget adapts to whatever size its iframe is given:

- **Width** decides how many day cards are visible; the rest are reachable by swiping or the dots. Condition chips hide on narrow embeds.
- **Height** scales the hero and icons fluidly, then progressively drops detail on short embeds: chips → dates and full-size hero → hero band and precipitation row → range bars. The strip alone stays usable down to roughly 120 px.
- **Theme** follows the `?mode=dark|light` query parameter (the dashboard sets and live-switches this with its theme).
- **Slim mode** (`&slim=true`, added automatically for low-power displays) and the OS *reduce motion* preference disable all animation and transitions while keeping the full layout.

## Data and caching

- The background Weatherbit task fetches the daily forecast and current conditions on the configured interval and caches them on disk; the widget renders exclusively from that cache, so opening it costs no API calls.
- Current temperature and conditions text come from the current-conditions fetch (with the forecast as fallback), so the hero reflects "now" rather than the daily aggregate.
- Sunrise/sunset chips and the day/night scene use the forecast location's own timezone.
- If the cache is missing or invalid the endpoint returns a styled 503 page until the next successful refresh.

## Settings

Configured under **System Settings → WEATHERBIT** (server group) - unchanged by the redesign:

| Setting | Key | Default | Description |
|---------|-----|---------|-------------|
| Weatherbit API Key | `server.weatherbit.apiKey` | *(empty)* | API key from weatherbit.io; leave empty to disable the fetch task |
| Weather Latitude | `server.weatherbit.latitude` | *(empty)* | Location latitude (decimal) |
| Weather Longitude | `server.weatherbit.longitude` | *(empty)* | Location longitude (decimal) |
| Temperature Units | `server.weatherbit.units` | `metric` | `metric` (°C, km/h) or `imperial` (°F, mph) |
| Weather Refresh Interval (ms) | `server.weatherbit.refreshIntervalMs` | `3600000` | How often the server refreshes the cache |
