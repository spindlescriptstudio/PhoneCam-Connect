# Roadmap

We use this page to record completed development milestones and the work ahead. It is not a release schedule.

## Development history

Our archived development records cover versions 0.4.0 through 0.15.7. We began publishing APKs on GitHub with v0.19.2. Earlier version numbers below describe development milestones, not public APK releases.

### Early project and 0.9.0 baseline

The project began as LocalCam and became PhoneCam Connect. By the 0.9.0 baseline, the Android app supported camera and viewer roles, local Wi-Fi live viewing, manual clip recording, saved clip review, and security-camera and dashcam modes.

### 0.10.0–0.10.2 — local connectivity

We added GPS displacement-speed reporting and improved local camera discovery and address recovery. Later 0.10 work added an app-managed local-only hotspot and Wi-Fi Direct pairing, while keeping manual address and QR pairing available. These local connections work without upstream internet when the phones and Android support them.

### 0.11.0–0.11.5 — monitoring, access and reports

We added remote manual-save requests, foreground event updates, configurable motion zones, lens and torch settings, and weekly automatic-save schedules. Viewer access became individually grantable and revocable. Sensor summaries, charts and privacy-reduced report exports followed.

### 0.12.0–0.12.2 — Bluetooth viewing

We added authenticated Bluetooth connections, QR pairing, lower-bandwidth image previews, clip listing and transfer, and nearby-device discovery. An optional Wi-Fi-to-Bluetooth fallback followed for sustained connection loss. Bluetooth still requires compatible radios and Android pairing.

### 0.13.0–0.13.5 — experimental internet viewing

We added an opt-in relay path for internet video, remote controls, clip checks and downloads. Sessions use viewer permissions, network consent and bounded time or data allowances. Internet viewing remains experimental; this work did not establish a public relay service or broad device compatibility.

### 0.14.0–0.14.3 — video, overlays, audio and continuous recording

We added selectable camera video profiles and independent lower-bandwidth previews, sensor overlays for local and remote viewing, optional live listening and push-to-talk, recorded AAC audio, continuous segmented recording and historical date/time search. These features still need Android-device validation.

### 0.15.0–0.15.7 — archive, viewer and camera controls

We improved continuous-archive retention and historical playback, and added resumable verified clip downloads, remote camera status and torch controls, custom overlays and SRT export, snapshots, picture-in-picture, and a two-camera LAN dashboard. Later milestones added camera-side zoom and exposure controls, a second daily save window, compact internet voice, and sensor overlays for compact previews and Bluetooth.

### 0.19.2 — first public GitHub release

We published the first public PhoneCam Connect APK on GitHub on 18 December 2026. We normalized release archive metadata and signing. The Android application code was unchanged from v0.19.1. See the [release notes](CHANGELOG.md).

Our release-by-release notes do not cover v0.16–0.19.1. We list the v0.19.2 packaging changes here without assigning unrecorded features to individual versions.

## Current validation and next work

- Validate installation, recording, playback, sensor and connection behavior across a representative range of Android phones. Publish compatibility results and known limits.
- Measure reliability, heat, battery use, storage behavior and connection recovery during longer sessions. Fix device-specific problems.
- Keep internet viewing marked experimental until we validate its relay, network and device behavior for the intended release.
- Evaluate Google Play distribution after we understand testing, funding and store-review requirements.

We do not promise release dates. We adjust priorities as device testing and user feedback come in.
