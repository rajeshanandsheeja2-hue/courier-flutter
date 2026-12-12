# courier handoff check for Flutter

Confirms the courier collecting a high-value parcel. Built for Flutter in Dart.

The courier scans at pickup, the match runs against the assigned driver, and the handoff is logged.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Worth knowing

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## See also

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Only tested on the hardware I had around, so your mileage may vary.
