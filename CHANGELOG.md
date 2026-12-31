# Changelog

All notable changes to Keluno Cam are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
uses [Semantic Versioning](https://semver.org/) for release versions.

## 1.7.0 - 2027-01-01

### Added

- **View Counter** floating overlay panel in Studio: shows the total live viewers inline with an
  eye icon, followed by each platform's icon and count from TikTok (`tiktok-roomUser`) and
  Streamer.bot (`sb-viewers` for YouTube, Twitch and Kick). The panel supports drag, resize,
  position lock, shared panel transparency, reset layout and reset counts, with its own toggle
  and lock controls in Overlays & HUD.

### Fixed

- Floating chat and event panels keep auto-scrolling after the 80-row cap, pause while scrolled
  up, and automatically resume following new rows once scrolled back to the bottom instead of
  requiring manual scrolling for each new message.

## 1.6.1 - 2026-12-31

### Changed

- The Update Available dialog now renders release notes as Markdown: headings, paragraphs,
  bold / italic / strikethrough, inline code, fenced code blocks, bullet and numbered lists,
  block quotes, horizontal rules and clickable links. Unknown syntax stays visible as plain text.

## 1.6.0 - 2026-12-31

### Added

- **Ghost Reference** overlay in Studio: pick a single framing reference from the gallery as a
  photo, or choose a gallery video and freeze one frame with a lightweight scrub picker. The
  video is decoded only while the picker is open, one downscaled still is saved, and the retriever
  is released on close. Choosing a new source replaces the existing ghost.
- Ghost controls inside the Framing Guides sheet (opened from the Studio header): opacity, scale,
  rotation, fit / fill, horizontal flip, reset transform, transform lock (unlock to drag, pinch
  and rotate directly on the preview), show/hide and remove. While LIVE or REC a Ghost On/Off
  toggle stays on the preview.
- The ghost image and its settings persist locally across restarts and are hidden automatically
  whenever the preview is hidden. The overlay is preview-only and never enters the stream,
  recordings, LUT or custom overlays.

## 1.5.0 - 2026-12-30

### Added

- **Streaming Reliability** settings page: toggle auto reconnect, tune retry attempts (1-60),
  delay between retries (1-15 s), the resulting retry window, and the RTMP connect timeout
  (3-60 s). SRT / SRTLA keep their per-target socket timeout. A connection preflight now warns
  before going live without a network and blocks starting a broadcast when no active network
  exists; authentication errors still never retry.
- **Recording Settings** page: separate recording encoder toggle with resolution and bitrate,
  gallery save location with a configurable folder inside Movies (default `Movies/KelunoCam`),
  free-space and estimated recording time readout, low-storage warnings, a 100 MB minimum
  free-space guard before recording starts, a shortcut to open recordings, and auto-delete
  retention (Off / 7 / 14 / 30 / 60 / 90 days) that prunes old `KelunoCam_*.mp4` clips from the
  current folder after each saved recording or on demand.
- **Network & Bonding** settings page: live active link, internet availability, local IPv4
  addresses, bonding mode and discovered links, a global transport preference (Automatic,
  Wi-Fi only, Mobile data only) that overrides per-destination network modes and SRTLA link
  weights, plus a mobile-data video bitrate cap (Off or 500-12000 kbps) applied when streaming
  over cellular.
- **Presets & Profiles** settings page: save up to 12 named snapshots of the current encoder,
  audio, overlay, HUD, automation and recording preferences; apply, rename or delete them.
  Applying is blocked while live. Profiles are included in local Export / Import and Keluno
  Cloud settings sync.
- **Diagnostics & Support** settings page: device / encoder / stream summary, one-tap plain-text
  support report export (device info, permissions, current settings, masked destinations and
  recent logs, never stream keys or SRT passphrases), buffered log count with Clear Logs,
  permission status shortcuts to Android app settings, and a confirmed Reset All Settings action.
- **Appearance & Language** settings page: theme selection (Auto following the system, Light, and
  Dark; default Dark) plus English / Bahasa Indonesia switching for the Settings menu, the new
  preference pages and bottom navigation. Light theme covers Settings, Destinations, Encoder,
  Connection, Overlays & HUD and the Studio chrome (pills, dock, sidebars, logs, dialogs, chat
  and event feeds), while the camera preview, LUT and overlay-editing workspaces stay dark for
  an accurate preview backdrop.
- **About Keluno Cam** settings page: version info, Privacy Policy, Terms of Service, open-source
  license notices, Help & FAQ and Support & Contact links.
- Settings backups and Keluno Cloud sync now carry a schema v3 snapshot with reliability,
  network, recording, profiles, language and theme. Older v1/v2 backups still import with
  defaults.

### Fixed

- Stream reconnect now uses the configured retry budget and delay instead of hardcoded values,
  respects the auto-reconnect toggle, and keeps a small in-memory log buffer for diagnostics even
  when the on-screen log panel is off.

## 1.4.3 - 2026-12-30

### Added

- **Login with Keluno** on the Connection page: opens the Keluno website login/pairing page in the
  browser, lets the signed-in Keluno account approve the phone, then automatically saves the
  account's private key and connects realtime chat, OBS relay, and Keluno Cloud settings sync. The
  page shows the linked account with a Logout action, and manual private-key entry still works.
  The private key is delivered once through a short-lived pairing request and never appears in the
  login URL.
- Keluno Cloud settings sync in Settings: **Upload to Keluno Cloud** backs up the current settings
  snapshot (encoder, overlays, HUD, custom overlays, destinations, automation) to the signed-in
  Keluno account using the private key from Connection, and **Download from Keluno Cloud** fetches
  it on another device after confirmation. Local Export / Import is unchanged. The cloud copy is
  private to the account and includes stream keys and SRT passphrases. The Keluno web Account page
  shows the synced backup metadata without rendering those secrets.
- UVC auto-open: attaching a USB video-class camera now lets Android offer Keluno Cam directly. The
  activity is `singleTop`, so an existing session is reused instead of opening a second screen. The
  system USB confirmation prompt still appears as required by Android.
- Privacy scene now automatically mutes the microphone while active and restores the previous mute
  state when switching to another scene. The mute button refuses to unmute during Privacy, the
  camera slate reads **CAMERA PAUSED • MIC MUTED**, and the scene subtitle says it hides the camera
  and mutes the mic. Microphone source changes and audio pipeline restarts keep the current mute
  state instead of resetting it.
- OBS **LIVE** and **REC** indicators in the OBS scene section header and program preview. Status
  follows OBS `GetStreamStatus` / `GetRecordStatus` and `StreamStateChanged` / `RecordStateChanged`
  events, and clears when OBS goes offline.

### Changed

- Settings is now a full page instead of a bottom sheet. The Settings home groups categories, and
  each category opens its own page: Camera Lenses & Sensors, Encoder & Video, Color & LUTs, Stream
  Targets, Connection, Overlays & HUD, Custom Overlays, Photoolex Light Control, Preview & Power,
  Automation, Backup & Transfer, and Updates. Export/Import, Keluno Cloud sync, lens selection and
  the update dialog keep their behaviour without any drawer or bottom sheet. The custom overlay
  manager also opens as its own page from the studio dock and Overlays & HUD page.
- The Add / Edit Stream Destination form is now a full page instead of a bottom sheet, so tapping
  outside the form no longer dismisses it or resets everything typed. Back and Cancel explicitly
  return to the destination list.
- SRT destinations now have an expandable **SRT Advanced Options** section with AES key length
  (AES-128 / AES-192 / AES-256, sent as `pbkeylen`), latency buffer, stream ID, passphrase, and a
  configurable connect/handshake socket timeout (3–60 seconds). These options also apply to the
  loopback publisher used by SRTLA and are included in settings backups and Keluno Cloud sync.
  Invalid passphrases now block saving instead of failing only when going live.

### Fixed

- Remote camera frames are no longer double-rotated: the shared camera is laid out upright inside
  its encoded frame without asking RootEncoder to rotate it again.

## 1.4.0 - 2026-12-24

### Added

- Camera Share over LAN WebRTC (Connection → Camera Share): host this phone's camera to up to 4
  clients on the same Wi-Fi or hotspot with a 4-digit PIN and optional host microphone; clients
  discover hosts on the LAN automatically or enter the address and PIN manually. The received
  remote camera can be used as the main source, PiP, or Split, and forwarded to RTMP/RTSP/SRT/UDP.
  Defaults to 720p30 and needs no internet connection.

### Fixed

- Display rotation and floating feed layout now follow orientation and configuration changes.
- Live streams reconnect after switching between Wi-Fi and cellular data instead of staying
  offline.

## 1.3.0 - 2026-12-23

### Added

- Screen capture (MediaProjection) as a selectable live video source: full-screen main source
  (streams in the background), draggable PiP over the camera, or Split next to the camera.
  Video-only, with a fresh Android consent prompt for every screen-capture selection.
- Auto update from a JSON manifest on the Keluno website (`keluno.chrono.web.id`): automatic
  check on launch, update dialog with release notes and download progress, direct APK download
  and Android installer handoff, plus a `Settings → Check for Updates` row for manual checks.
- Settings → Automation: **Stop Live When App Is Closed** (on by default). Swiping the app away
  from Recents, or closing it with Back, ends the broadcast, local recording and screen capture.
  When off, closing the app no longer triggers this shutdown. Sending the app to the background
  never does. The choice is persisted and included in settings backups.

### Fixed

- A non-fatal error (preview/GL, camera or USB switch, recording, encoder) no longer replaces the
  live status while a broadcast is on air or reconnecting. Previously the header could fall back to
  Standby and **END** turn into **LIVE** while the stream kept running, with no way to stop it from
  that button. These errors are now only written to the diagnostics log while on air.
- The preview surface is now detached when it is destroyed during a live stream or recording, so
  GL no longer draws into a dead surface.

## 1.2.0 - 2026-12-14

### Added

- Settings → Automation: **Auto Live if UVC Connected**. When enabled, attaching a USB / UVC
  camera starts the active stream target automatically once the pipeline is idle. Auto live needs
  an active destination, ignores a broadcast the user stopped by hand until the camera is
  replugged or the toggle is switched again, and never stops a running stream when the cable is
  unplugged (the engine still falls back to the phone camera).
- Settings → Automation: **Auto Select UVC Camera**. Plugging in a webcam switches the main camera
  to the USB source automatically (one attempt per attachment, so a manual phone-camera pick is
  never overridden in a loop).
- Settings → Automation: **Auto Record When Live**. Each broadcast starts one local recording and
  stops it when the stream ends; short reconnects keep the same clip. A manual stop stays stopped
  for the rest of that session.
- Dual Split: drag the divider to choose which camera gets more of the frame (15%–85%, landscape
  left/right, portrait top/bottom). The divider and handle stay invisible until you drag, and
  Camera Lenses has a **Split 50/50** reset.
- The header battery pill now shows the exact percentage and charging state (green while charging,
  amber at 30% or less, red at 15% or less) next to the battery temperature.

## 1.1.1 - 2026-12-11

### Added

- A note in the encoder screen when 4K is selected: platforms usually downscale 4K and re-encode
  it, so 1080p + H.264 is often cleaner for live output.

### Fixed

- Front-camera 4K stretch: 4K is now gated by the active lens instead of "any camera". A front
  sensor without a 3840x2160 mode automatically falls back to the best same-aspect size (for
  example 1080p), and the Camera2 buffer is re-applied when switching cameras so the HAL can no
  longer substitute a 4:3 buffer that GL stretches into 16:9.
- 1080p no longer gets misdetected as unsupported on MediaTek encoders that report a 16-pixel
  height alignment (1080 is not divisible by 16). This affected the automatic resolution fallback.
- Stream quality: the encoder now requests the H.264 High (or HEVC Main) profile, validated
  against the device encoder, instead of leaving the profile at the encoder default. This keeps
  more detail at the same bitrate and reduces blocking/noise.
- Adaptive bitrate now steps down gently (10% instead of 20%) and is clamped to at least 50% of
  the target bitrate, so a short network dip no longer leaves the stream permanently soft.

## 1.1.0 - 2026-12-11

### Added

- 4K UHD (3840x2160) streaming and recording at up to 30 fps. The option is gated on the camera
  sensor and hardware encoder actually supporting 3840x2160 so it cannot be selected on phones
  where it would leave the preview black.
- The video and recording bitrate sliders now scale with the selected resolution (up to 60 Mbps
  for 4K), and picking a resolution raises the bitrate to a sensible starting value.

## 1.0.0 - 2026-12-10

First signed release (`com.truenapsh.kelunocam`, versionName `1.0`).

### Added

- Live streaming to RTMP, RTSP, SRT and UDP destinations with saved server profiles.
- Local recording with pause/resume, plus share-last-clip.
- Adaptive bitrate, Wi-Fi + cellular network bonding and automatic failover.
- Foreground service so a live stream keeps running when the app is in the background.
- Camera2 sources with front/back switching, camera-id cycling, physical sensors (ultra-wide,
  tele) and zoom presets.
- USB UVC webcam support over OTG, including USB + phone dual-camera (PiP and split screen) modes.
- Studio overlays: image, video, browser and text overlays with drag, resize, z-order and
  enable/disable.
- Overlay position lock with tap-to-focus passthrough and no selection frame while locked.
- LUT import with intensity control and split-compare preview.
- Telemetry header (stream state, resolution, bitrate, battery/temperature) and HUD guides
  (thirds, centre cross, safe area, horizon, preview mirroring).
- Audio tools: USB/phone mic selection, live audio meter, gain and mic monitoring.
- Photoolex Tofu BLE light control: power, brightness, CCT, HSI colour and built-in effects.
- Light automation sequences (steps with hold time, loop).
- Per-light state persistence keyed by BLE address, restored and pushed when the light reconnects.
- Automatic reconnection to the last connected light when the app opens.
- Auto light with luminance sampling from the GL preview:
  - One two-handle range slider sets the hysteresis band (`ON < x%` / `OFF > y%`).
  - Minimum 5% gap and settle time prevent the light from chasing its own illumination.
  - Settings are persisted and survive restarts.
- Settings backup: export/import encoder, overlay, HUD, destination and custom-overlay settings.

### Changed

- Application ID is now `com.truenapsh.kelunocam` (Kotlin namespace remains `com.example`).
- Overlay lock toggle moved next to the edit button in the Custom Overlays Manager.
- README rewritten with build, signing, permission and troubleshooting instructions.

### Fixed

- Unplugging a USB UVC camera now falls back to the last phone camera and restarts the preview
  pipeline instead of leaving a black screen.
- Switching back to a built-in camera (manually or automatically) works even when the UVC source
  had already stopped.
- Overlay taps no longer steal focus; unlocked overlays forward taps to tap-to-focus.
- Browser overlay rendering, PiP/split camera layouts and per-lens camera settings restore.
