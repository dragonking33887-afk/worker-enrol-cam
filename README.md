# Construction site attendance: guided enrolment

A guided capture screen that coaches the worker into a good enrolment photo before saving them.

## When to use this

- Clocks workers in at the site gate and gives the safety officer a roll of who is on site.
- You want everything on the phone, with no server round trip
- You are happy to read and change about a dozen small Kotlin files

## When not to

- You need to check ID documents as well. Use https://github.com/faceonlive/idv-agent instead.
- You need central matching across many sites. This keeps its data on one device.
- You need a security-certified product. This is example code.

## Setup

- [ ] Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android (plus the capture module for the guided screen) and drop it in `app/libs/`.
- [ ] Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Deploy to a phone, not an emulator.
- [ ] Tap *Start enrolment*, follow the oval, then fill in the name and the crew id on the review panel.

## Under the hood

`EnrolActivity` extends the SDK's `FaceCaptureActivity`, which shows an oval overlay, coaches the person and auto-captures when the face is acceptable. The result panel asks for a name and a crew id, then `FaceGallery.enroll` applies the quality and duplicate checks.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android
