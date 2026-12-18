# Privacy

**Verification status: incomplete.** This page records design goals and questions that still require developer verification. It is not a complete privacy assurance.

## Design goals

The project brief describes on-device processing and local connectivity, with no developer-hosted video storage or compulsory app account as design goals. These claims have not yet been confirmed against the current application build and its network behavior.

## Data and permissions requiring verification

Before a release, the maintainer must document whether and when the app accesses or stores:

- **Camera:** whether video is captured and processed on the device, and which camera modes are used.
- **Microphone:** whether audio capture is implemented and optional.
- **Files and recordings:** storage location, export behavior, retention and deletion controls.
- **Network and local connectivity:** local discovery, streaming, telemetry, and any external connections or services.
- **Bluetooth:** whether it is used for pairing or communication.
- **Location and GPS:** whether location is accessed, attached to recordings or sent elsewhere.
- **Motion and environmental sensors:** which sensors are read, what values are recorded and where they are stored.
- **Paired devices:** what identifiers or connection details are retained and how users can remove them.
- **Diagnostics and analytics:** whether crash reports, usage analytics or diagnostic data leave the device.

Permissions may vary by Android version and app build. Review Android's permission prompts and grant only what you need.

## External services

Optional PayPal contributions, if added, open PayPal and are governed by PayPal's own privacy terms. Any future retailer or equipment links may expose information to those providers. No in-app payment or retailer integration is documented here as currently available.

## Retention and user control

The app's exact retention and deletion behavior still needs developer verification. Users should be able to manage Android permissions through system settings and back up recordings they want to keep. Do not share sensitive footage or diagnostic logs in public issues.

## Contact

For security reports, see [SECURITY.md](SECURITY.md). Public support is provided through [GitHub Issues](https://github.com/spindlescriptstudio/PhoneCam-Connect/issues). Do not post private contact details or sensitive records in an issue.
