# Roadmap

This is a high-level public plan, not a release schedule. It records the project's past development milestones and the current validation work.

## Version history and completed development

**History note:** The archived project handover contains source-package records through 0.15.7. The GitHub repository's public tag history currently shows v0.19.2 as its only tag. The entries below describe development milestones; they do not mean that every numbered version was distributed as a public APK.

### Early project and 0.9 baseline

The project began as LocalCam and developed into PhoneCam Connect. By the documented 0.9.0 baseline, the Android app supported camera and viewer roles, local Wi-Fi live viewing, manual clip recording, saved clip review, and camera modes for security monitoring and dashcam use.

### 0.10.0–0.10.2 — local connectivity

Added GPS displacement-speed reporting and improved local camera discovery and address recovery. Later 0.10 work added an app-managed local-only hotspot and Wi-Fi Direct pairing, while keeping manual address and QR pairing available. These connections were designed to work without upstream internet when the phones and Android versions support them.

### 0.11.0–0.11.5 — monitoring, access and reports

Added remote manual-save requests, foreground event updates, configurable motion zones, camera lens and torch settings, and weekly automatic-save schedules. Viewer access became individually grantable and revocable. The release line also added sensor summaries, charts and privacy-reduced report exports.

### 0.12.0–0.12.2 — Bluetooth viewing

Added authenticated Bluetooth connections, QR pairing, lower-bandwidth image previews, clip listing and transfer, and nearby-device discovery. An optional Wi-Fi-to-Bluetooth fallback was added for sustained connection loss. Bluetooth still depends on device pairing and radio support.

### 0.13.0–0.13.5 — experimental internet viewing

Added an opt-in, self-hosted relay path for internet video and separate remote controls, clip checks and downloads. Sessions use explicit viewer permissions, network consent and bounded time or data allowances. This work was marked experimental; it did not establish a general public relay service or production-level compatibility.

### 0.14.0–0.14.3 — video, overlays, audio and continuous recording

Added selectable camera video profiles and independent lower-bandwidth previews, sensor overlays for local and remote viewing, optional live listening and push-to-talk, recorded AAC audio, continuous segmented recording and historical date/time search. Much of this work remained subject to Android-device acceptance.

### 0.15.0–0.15.7 — archive, viewer and camera controls

Improved continuous-archive retention and historical playback; added resumable, verified clip downloads, remote camera status and torch controls, custom overlays and SRT export, snapshots, picture-in-picture, and a two-camera LAN dashboard. Later milestones added camera-side zoom and exposure controls, a second daily save window, compact internet voice, and sensor overlays for compact previews and Bluetooth.

### 0.19.2 — first public GitHub distribution

Published the first public PhoneCam Connect APK on GitHub on 18 December 2026. The accompanying release record describes packaging and signing normalization; it reports no application-code changes from 0.19.1. The latest app functionality is summarized in the README.

The handover archive ends at 0.15.7 and does not provide feature-by-feature release notes for 0.16–0.19.1. This roadmap does not infer when individual features were added in that interval.

## Current validation and planned work

- Verify installation, recording, playback, sensor and connection behavior on a representative range of Android phones. Publish compatibility results and known limits.
- Measure reliability, heat, battery use, storage behavior and connection recovery during longer sessions; address device-specific failures.
- Keep experimental internet viewing clearly identified until its relay, network and device behavior has been validated for the intended release.
- Evaluate Google Play distribution after testing, funding and store review requirements are understood.

No dates are promised. Priorities may change as device testing and user feedback come in.
