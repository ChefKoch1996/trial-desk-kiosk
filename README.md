# trial-desk-kiosk

A full-screen kiosk for the site visit desk that resets itself after every participant and has an operator fallback.

## Decisions

**Everything runs on the device.** Confirms the same participant attends each visit of a trial. A phone at the site visit desk should keep working when the network does not, and biometric images should not travel for a simple check.

**Liveness before the match.** A spoof should never get a similarity score to argue about.

**One thing per project.** `KioskController` is a small state machine (attract, capturing, result, back to attract) driven by timers. The activity takes a still with CameraX `ImageCapture`, runs identify on the engine worker, and a long press opens an operator PIN prompt for the manual path.

**Thresholds live in one file.** `Policy.kt`, because the right numbers depend on your cameras: 0.85 for matching and 0.60 for liveness are where I started.

**Protocols forbid storing identifiable data you do not need. Store the result and the subject id, not the image.**

## Setup

`app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`). Sync Gradle in Android Studio (JDK 17). Plug in an arm64 phone and run the `app` configuration. Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## Credit and related

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.
