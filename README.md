# eKYC Customer Onboarding on Flutter Dart

Verify new customers during digital onboarding by matching a live selfie against the ID document photo.

This repository shows one way to add ekyc customer onboarding to a Flutter (Dart) project with FaceOnLive.

## What you need

- Flutter SDK
- An Android or iOS test device
- The FaceOnLive Flutter plugin from its repository

## Where this fits

Digital onboarding has to prove that the person on camera is the person on the document. The live selfie is the capture and the document photo is the reference, so the match step can be added once your backend is in place.

## What's inside

```
flutter-ekyc-onboarding/
├── README.md
├── .gitignore
├── lib/main.dart
├── lib/verification_service.dart
└── pubspec.yaml
```

## Key features

- Remote account opening with a live selfie check
- Matching the selfie against the ID card or passport photo
- Blocking printed photos, screen replays and masks
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter), written in Dart
- Includes starter Dart source files for the app

## Getting started

1. Download the SDK files from [Face-Recognition-SDK-Flutter releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter).
4. Open the project in VS Code or Android Studio with the Flutter extension and run it on a test device.

Tip: Run `flutter doctor` before you start so missing toolchains show up early.

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Reference: [Face-Recognition-SDK-Flutter on GitHub](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) for the engine, and the [FaceOnLive organization](https://github.com/FaceOnLive) for other SDKs.
