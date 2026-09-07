# Usage Guide

## URL Parameters

| Parameter | Values | Description |
|-----------|--------|-------------|
| `mode` | `dark`, `light` | Force theme mode |
| `slim` | `true` | Enable slim mode for minimal UI |
| `header` | `full`, `small`, `none` | Header display mode |
| `pause` | `true` | Show Pause/Resume button for polling |
| `fast` | `true` | Force fast mode (skip cache) and disable ping latency checks |

**Examples:**
```
https://your-proxy.com/?mode=dark
https://your-proxy.com/?slim=true&header=none
https://your-proxy.com/?mode=light&header=small
https://your-proxy.com/?pause=true
https://your-proxy.com/?fast=true
```

## Item Settings and Historical State Search

Administrators can open an item's settings with Ctrl/Cmd-click or right-click on a card. On a touch screen, hold two fingers on the card for two seconds. The **Historical Values** section shows the three most recent state transitions and can be paged backward and forward.

When a usable MySQL persistence connection is configured, the same section also includes **Search displayed states**. Enter a term and press Enter or **Search**. Results are case-insensitive, show three transitions per page, and can be continued with **Search older**; **Newer matches** returns to an already loaded page. The red clear button exits search and restores the ordinary recent-history view.

Search operates on the state text that users see rather than the raw database value. Sitemap command mappings, openHAB `MAP(...)` transformations, number/unit patterns, and DateTime patterns are applied before matching and before adjacent equal states are collapsed. Group-item searches apply each member's own display pattern and identify the member beside every result.

For groups, member labels are searchable too. A term that matches a member label (for example, **Utility Window**) searches those members directly, so an infrequently changing member's older history is not buried behind newer events from the rest of the group. If no member label matches, the search checks displayed states across all members. Matching uses the complete displayed `member · state` text, and repeated states are collapsed separately for each member.

The browser never receives MySQL connection settings. The search control is hidden unless the database name, username, and either an absolute socket path or a valid host are configured, the optional port is valid, the connection is live, and the item has a persistence mapping. Each search action scans a bounded window; if no result occurs in that window, **Search older** continues from an opaque cursor without rescanning newer rows.

## Proxy Endpoint

Proxy external images through ohProxy (http/https only, with domain allowlist):

```
/proxy?url=https://allowed-domain.com/image.jpg
```

Configure allowed domains in `proxyAllowlist`:
```javascript
proxyAllowlist: [
  'example.com',
  'camera.local:8080',
],
```

## MJPEG Streams

For MJPEG camera streams, use a normal http/https URL in your openHAB sitemap (ohProxy will stream it via `/proxy?url=`). Ensure the host is in `proxyAllowlist`.

```
Image url="http://camera.local/stream"
```

## RTSP Streaming

ohProxy can convert RTSP streams to browser-playable MP4 via FFmpeg. Use the Video widget in your sitemap:

```
Video url="rtsp://user:pass@camera-ip:554/stream"
```

The RTSP host must be in `proxyAllowlist`:
```javascript
proxyAllowlist: [
  '192.168.1.40:554',  // camera IP:port
],
```

**Features:**
- Low-latency streaming (~1-2s with 1s keyframes)
- No transcoding (H264 passthrough)
- Auto-reconnect on stream errors
- FFmpeg process auto-terminates when client disconnects

**Requirements:**
- FFmpeg must be installed on the server

While playing, video widgets keep an in-memory timeshift buffer so users can pause and scrub back through the live stream - see [[Video Timeshift DVR]].

## Classic UI

Legacy openHAB Classic UI is proxied at `/openhab.app`, with a convenience redirect at `/classic`.

## GPS Presence Map

The `/presence` endpoint displays a map showing recent GPS location history. This requires MySQL to be configured (see [[Configuration#mysql-configuration]]).

```
https://your-proxy.com/presence
```

**Features:**
- Displays last 20 GPS positions on an OpenLayers map with OSM tiles
- Most recent position marked with red marker, older positions in blue
- Consecutive duplicate coordinates are deduplicated
- Map centers on the most recent position at zoom level 15
- 10-second query timeout with graceful fallback

### History Playback

Below the search controls in the SEARCH HISTORY box, a row of VCR-style buttons replays the displayed day pin by pin, oldest to newest - a play-by-play of how the day went:

```
[⏮] [▶] [⏸] [⏹] [⏭]
```

| Control | Action |
|---------|--------|
| Play | Clears the map down to the day's oldest pin and reveals one pin every second; while paused, resumes |
| Pause | Freezes playback in place |
| Stop | Ends playback and restores the full set of pins (the map stays where it is) |
| Back / Forward | Step one pin backward or forward through the sequence (usable while playing or paused); greyed out unless playback is in progress |

During playback the newest revealed pin becomes the red marker and the anchored date/time tooltip travels with it, so you can read the time of day as the route replays. The camera fits the whole day's extent when playback starts and then stays put - you can pan and zoom freely while it runs. If you have moved away and the next pin would appear out of view, the map pans just enough to bring it into view.

Pins that moved less than 50 meters from the last displayed pin are skipped, so hours spent at one spot don't stall the replay on near-identical GPS jitter (the day's final pin is always shown). Reaching the end restores the full set of pins automatically, the same as pressing Stop - the map never jumps on the final pin drop. Play is available whenever the day has at least two pins; loading a different day ends any active playback.

**Database Schema:**

The endpoint queries a `log_gps` table with the following structure:

```sql
CREATE TABLE log_gps (
  id INT AUTO_INCREMENT PRIMARY KEY,
  lat DECIMAL(10, 7) NOT NULL,
  lon DECIMAL(10, 7) NOT NULL,
  -- Additional columns are ignored
);
```

| Column | Type | Description |
|--------|------|-------------|
| `id` | INT | Auto-increment primary key (used for ordering) |
| `lat` | DECIMAL(10,7) | Latitude coordinate |
| `lon` | DECIMAL(10,7) | Longitude coordinate |

**Error Responses:**
- `503` - Database connection unavailable (blank HTML page)
- `504` - Query timeout or failure (blank HTML page)

**Marker Images:**

The map expects marker images at:
- `/images/marker-red.png` - Current position
- `/images/marker-blue.png` - Historical positions
