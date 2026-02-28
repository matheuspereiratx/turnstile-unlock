# turnstile-unlock

Watches the live camera at the front turnstile and reports one decision per member per cooldown window.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

- [ ] The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- [ ] You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Plug in an arm64 phone and run the `app` configuration.
- [ ] Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

## Questions

### Can two people share one membership?

Not by design. Each enrolled face is its own record, and enrolment runs the SDK's duplicate check, so a second near-identical face gets flagged.

### Why does it sometimes take two seconds?

The frame gap, engine time and the liveness check add up. Raise the gap if the phone gets warm.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Usable as a starting point; not hardened for production.

## Files

- `App.kt`
- `FaceSdk.kt`
- `GateController.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
