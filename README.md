# Watch Together

A live screen-mirroring app: one phone (the **Host**) shares its exact screen
in real time to any number of other phones (**Clients**) on the same Wi-Fi
network, so everyone sees the same movie playing at the same time — including
scrubbing, pausing, or any taps the host makes.

## How it works
- **Host**: picks a local video file → grants Android's screen-capture
  permission (`MediaProjection`) → the video plays fullscreen on the host
  phone → that screen is captured, H.264-encoded (`MediaCodec`), and
  broadcast over a local TCP socket to every connected client.
- **Client**: auto-discovers the host on the LAN via Network Service
  Discovery (`NsdManager`, no typing IP addresses needed) and decodes/
  renders the incoming stream full-screen.

## Requirements
- Android Studio (Jellyfish or newer recommended)
- Physical Android devices, Android 8.0+ (API 26+), all on the **same
  Wi-Fi network** — this does not work over mobile data or across networks
- Android 10+ is recommended; some OEMs restrict background screen capture

## Build & run
1. Open this folder in Android Studio (`File > Open`) and let Gradle sync.
2. Build and install on each device: `Run > Run 'app'`, or
   `./gradlew installDebug` from a terminal once Android Studio has
   generated the Gradle wrapper (Android Studio does this automatically
   on first open — this project omits the wrapper binaries).
3. On the **host** phone: open the app → "Host" → select a movie file →
   "Start Sharing" → accept the screen-capture prompt.
4. On each **client** phone: open the app → "Join" → it auto-finds the
   host and starts playing within a couple seconds.

## Known limitations (v1)
- **Video only, no audio** — extending to audio means also capturing with
  `AudioPlaybackCapture` (Android 10+) and muxing/streaming an AAC track
  alongside the video track. Left out to keep the first version buildable
  and testable quickly; ask if you want this added.
- **One-way mirroring** — clients watch, they can't control playback. Only
  the host's taps affect what's shown.
- **LAN only** — no relay/signaling server, so it only works when everyone
  is on the same Wi-Fi (typical for "watch party in the same house").
  Extending across the internet would mean adding STUN/TURN or a relay
  server (e.g. moving to WebRTC).
- **Bandwidth scales with viewers** — the host encodes once and sends a
  full copy to every client (~6 Mbps each), so many simultaneous viewers on
  a weak router may see quality drop. Fine for a handful of devices.
- No reconnect-on-drop logic yet for clients; reopening the Join screen
  reconnects.

## Project structure
```
app/src/main/java/com/watchtogether/app/
  MainActivity.kt          Choose Host or Join
  HostActivity.kt          Pick movie, request capture permission
  PlaybackActivity.kt      Fullscreen VideoView (what gets mirrored)
  ClientActivity.kt        Discover host, render incoming stream
  ScreenCaptureService.kt  Foreground service: MediaProjection -> encoder -> server
  codec/ScreenEncoder.kt   MediaCodec H.264 encoder (Surface in, bytes out)
  codec/FrameDecoder.kt    MediaCodec H.264 decoder (bytes in, Surface out)
  network/StreamServer.kt  TCP broadcast server + NSD registration (host side)
  network/StreamClient.kt  NSD discovery + TCP client (client side)
```
