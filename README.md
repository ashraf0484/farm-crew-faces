# Enrol and identify for the packing shed

Keeps a small on-device gallery of workers: enrol someone once, then ask who is this for any photo.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

- [ ] Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- [ ] Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- [ ] Enrol one person from a photo, then use *Who is this?* with a different photo of them.

## Questions

### Can it run on a cheap phone?

It needs arm64 and a working front camera. Slower devices work if you raise the frame gap.

### How many people can it hold?

Thousands is normal. The limit is how long you will wait for a search on your slowest phone.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Early and small. The flow works end to end in the sample, but expect rough edges.

## Files

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `PeopleRepo.kt`
- `Policy.kt`
- `Ui.kt`

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
