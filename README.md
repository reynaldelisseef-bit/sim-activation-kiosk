# sim-activation-kiosk

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

A full-screen kiosk for the agent phone that resets itself after every subscriber and has an operator fallback. A retail agent activates a SIM by confirming the buyer is the person on the ID they presented.

> Work in progress. Things move around between releases.

## Features

- Full-screen, keeps the screen on
- Timer-driven reset between people
- Operator PIN fallback
- Counts failures and hands over to a person

## Quick start

- [ ] Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- [ ] Deploy to a phone, not an emulator.
- [ ] Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.80 | similarity needed to count as the same subscriber |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 12 | seconds before the same subscriber can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `KioskController.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

## Roadmap

- [x] Full-screen, keeps the screen on
- [ ] Device-owner lock task mode
- [ ] Attract screen with rotating instructions
- [ ] Remote reset over MQTT
- [ ] Accessibility pass (large text, voice prompts)

## Related

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.

## License

MIT. See `LICENSE`.
