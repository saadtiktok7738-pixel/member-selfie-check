# member-selfie-check — 1:1 verify for members

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![license](https://img.shields.io/badge/license-MIT-green)

Compares a live capture with one reference photo for the member and says pass or fail, with the reason. Members look at the tablet on the turnstile and the gate opens on a match.

> Still being filled in. The roadmap below is what I intend to do next.

## Features

- One reference photo against one live capture
- Liveness is checked before the match
- Clear reason when it fails
- No gallery, no database

## Quick start

- **SDK:** Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- **Licence:** Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- **Build:** Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- **Device:** Use a physical device; liveness needs a real camera.
- **Try it:** Pick a reference photo and a live photo; the result shows up under the buttons.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.80 | similarity needed to count as the same member |
| `Policy.LIVENESS` | 0.50 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 8 | seconds before the same member can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`
- `Verifier.kt`

## Roadmap

- [x] One reference photo against one live capture
- [ ] Show the reason as a coloured chip instead of plain text
- [ ] Optional second attempt before failing
- [ ] Export the last result as JSON
- [ ] Compare against the front-camera preview instead of a still

## Related

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

Part of a bigger verification flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).

## License

MIT. See `LICENSE`.
