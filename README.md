# Apex Racing 3D — v0.2.0 (Unity-free prototype foundation)

An offline-first Android racing-game starter using Flutter for the app shell and a locally bundled Three.js + Rapier 3D engine for gameplay. It does **not** require Unity.

## What is included

- Flutter Android host using `webview_flutter` to display local game assets.
- Three.js 3D scene with an oval circuit, grass infield, trees, road markings, a basic sports-car model and chase camera.
- Rapier 3D rigid-body physics with gravity, collision collider, acceleration impulse, braking, lateral tyre-grip approximation, drag and steering torque.
- Touchscreen throttle, brake and steering controls; keyboard controls are available for desktop browser testing.
- Speed, RPM, gear and elapsed-time HUD; reset-car control.
- Vite build pipeline that bundles Three.js and Rapier locally into Flutter assets. Gameplay does not load a remote CDN.
- Codemagic workflow for building the Android APK.

## Important status and limitations

This is a **playable prototype foundation**, not a finished commercial racing game. It currently has one prototype car and one simple oval track. Vehicle dynamics are a starting approximation using a rigid body and impulse-based tyre grip; it is not yet a calibrated four-wheel vehicle simulation. There are no AI opponents, career progression, garage upgrades, sound design, multiplayer, or production-quality vehicle/track art yet. Device performance and WebView compatibility must be tested on target Android phones.

## Requirements

- Flutter stable and Android SDK for local Flutter builds.
- Node.js 20+ and npm for bundling the 3D engine assets.
- Internet access during the first dependency install/build (`npm ci` and `flutter pub get`). Once bundled, the game assets run locally/offline.
- Android device with WebView and WebGL support.

## Build the game assets

From the project root:

```bash
./tool/build_game.sh
```

This installs the pinned npm dependencies, runs Vite, and copies the bundled output into `assets/game/`. Codemagic also generates the standard Flutter Android platform project if it is missing from the repository.

Then build the APK:

```bash
flutter pub get
flutter analyze
flutter build apk --release
```

APK output: `build/app/outputs/flutter-apk/app-release.apk`.

## GitHub + Codemagic workflow

1. Upload the entire project folder to a GitHub repository. The workflow creates the standard Android Gradle project automatically if the `android/` platform files are not present.
2. In Codemagic, add the repository and select `codemagic.yaml` workflow `apex-racing-android`.
3. Start a build. Codemagic installs npm dependencies, bundles the local 3D engine, gets Flutter dependencies, analyzes the Flutter app and builds the APK.
4. Download the APK from Codemagic artifacts and test on Android.

No Unity installation or Unity licence is needed for this architecture. Codemagic still needs network access to fetch npm and Flutter dependencies during builds.

## Controls

- Left / Right: steer.
- THROTTLE: accelerate.
- BRAKE: slow down.
- RESET CAR: reset position and velocity.
- Desktop testing: arrow keys or WASD; space/down arrow brakes.

## Next development milestones

1. Validate this APK on multiple Android devices and tune frame rate/input latency.
2. Replace the impulse approximation with a more complete four-wheel suspension/tyre model and add track boundaries.
3. Add AI racers and race rules (laps, checkpoints, countdown, finish results).
4. Add car selection, upgrades, garage, career progression and persistent local save data.
5. Add audio, graphics settings, accessibility and device-specific optimization.
6. Consider online multiplayer only after the offline simulation is stable.
