# Video Timeshift (DVR)

Video widgets buffer their live stream **in browser memory** while they play, turning every camera card into a small DVR. A slim timeline bar appears over the video as soon as playback starts, letting you pause the feed, scrub back through everything you have watched this session, and jump back to live.

Nothing is written to disk - the buffer lives in the tab's RAM only and is gone the moment the page closes or reloads.

## Using the timeline

The bar sits at the bottom of the video, next to the mute/fullscreen buttons, and appears as soon as the stream starts playing (its controls unlock once ~5 seconds of history have buffered):

```
[⏸] [-0:42] ━━━━━━━━●━━━━━ [● LIVE]
```

| Control | Action |
|---------|--------|
| Play/pause button | Freeze the stream (buffering continues in the background) and resume from the same spot |
| Scrub track | The track represents everything buffered so far this session: the left end is the oldest footage, the right end is live, so the played fill spans the full bar while at the live edge. Touch or drag anywhere - the video freezes on the frame under the pointer while held and resumes playing where you release; a bubble shows the wall-clock time of that moment, and while you hold still both the bubble and the frame keep tracking the spot you will actually land on as new video stretches the timeline. With a mouse, simply hovering the track shows the same bubble - where you would land if you pressed - without touching playback. While behind live, the playhead glides smoothly to its new spot as incoming video stretches the timeline |
| Offset label | How far behind live you are (keeps counting while paused) |
| LIVE chip | Red with a pulsing dot while at the live edge (the playhead pins to the end of the track); tap it any time to snap back to live |

While you are behind live, the track fill turns from red to indigo and the stream clock (top right) switches to an indigo chip showing the **wall-clock time of the frame on screen**, so a scrubbed-back view is never mistaken for live.

Pinch/click zoom keeps working while paused or reviewing history. The timeline works in the normal card layout and in fullscreen. On phones where fullscreen rotates the video to fit the screen, the timeline rotates with it and stays on the video's visual bottom edge.

## What survives what

| Event | Buffered history |
|-------|------------------|
| Pause / scrub / return to live | Kept (buffering never stops) |
| Switching apps or tabs (stream pauses) | Kept - the stream reconnects and continues on the same timeline |
| Brief stream drops / camera reconnects | Kept - new data is stitched onto the live edge |
| Navigating to another sitemap page | Discarded (the stream stops) |
| Page reload / tab close | Discarded (memory only) |

Buffering starts when the video starts playing, so you can rewind to the moment the card appeared - not before.

## Settings

Admin users can tune the feature under **System Settings → VIDEO** (client group):

| Setting | Key | Default | Description |
|---------|-----|---------|-------------|
| Video Timeshift (DVR) | `client.videoDvr.enabled` | `true` | Enable/disable the in-browser timeshift buffer |
| Timeshift Window (s) | `client.videoDvr.windowSeconds` | `300` | Rolling history kept in memory per video (min 30) |

Memory note: browsers cap how much media a page may buffer (roughly 100-150 MB per video on desktop, less on mobile). If the cap is hit before the configured window is reached, the buffer automatically shrinks and the oldest footage is dropped first. Each video card on screen keeps its own buffer, so on pages with many cameras a smaller window is kinder to phones.

## Platform support

| Platform | Behaviour |
|----------|-----------|
| Desktop Chrome / Edge / Firefox / Safari | Full timeshift |
| Android (Chrome & co.) | Full timeshift |
| iPad | Full timeshift |
| iPhone iOS 17.1+ | Full timeshift (via ManagedMediaSource); the native fullscreen player also gets a scrubbable live range |
| iPhone before iOS 17.1 | Automatic fallback to plain live playback (no MSE support) |

The fallback is silent and per-widget: if MediaSource is unavailable, the stream is not fragmented MP4, or the codec is not supported by the browser, the widget behaves exactly like before this feature existed (live-only `<video>` playback).

## How it works

The server already transcodes camera sources (RTSP/MJPEG/HLS/MP4) into a live **fragmented MP4** stream (H.264 + AAC) - see [[Usage Guide]] → RTSP Streaming. That happens to be exactly the byte format the browser's Media Source Extensions API consumes, so the client can do all the work:

1. `video-dvr.js` fetches the stream and parses the MP4 init segment to derive the codec string (`avc1.xxxxxx`, `mp4a.40.x`).
2. Chunks are appended into a `MediaSource` SourceBuffer attached to the same `<video>` element; `video.buffered` grows into the scrubbable window.
3. A rolling eviction keeps the window at the configured size (and answers browser quota pressure by shrinking it).
4. Seeking is plain `video.currentTime` - no server round-trips, no extra bandwidth, still exactly one FFmpeg session per viewer.
5. On reconnects (network blips, tab switches) the new stream segment is stitched onto the live edge with a timestamp offset, and a media-time → wall-clock mapping keeps the displayed times truthful across the seam.

Server-side nothing changed about streaming; the only additions were serving the new script and a CSP `media-src 'self' blob:` directive (MediaSource attaches to the video element through a `blob:` object URL).

## Requirements

- The stream must reach the browser through ohProxy's video pipeline (the FFmpeg fMP4 output). Raw MJPEG `Image` widgets are not timeshifted.
- CSP: if you maintain a custom `securityHeaders.csp.policy`, it must include `media-src 'self' blob:` - without it the browser blocks the MediaSource URL and widgets silently fall back to live-only playback.
