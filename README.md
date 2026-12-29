# Knife N Gun

A Flutter multiplayer social-deduction game with a browser target.

## Run in a browser

1. Install Flutter (the project currently requires Dart SDK `^3.9.2`).
2. From the repository root, run:

   ```bash
   flutter pub get
   flutter run -d chrome
   ```

3. To create a production web build:

   ```bash
   flutter build web --release
   ```

   The deployable site is written to `build/web`.

## Firebase

The web Firebase options are configured in `lib/firebase_options.dart`. Make sure the Firebase Realtime Database rules and web app configuration are active in the Firebase project before testing multiplayer. Do not use open database rules in production.

## Important project notes

- The browser entry point is `web/index.html`; the web app manifest is `web/manifest.json`.
- The app's Dart source is still Flutter. This is a Flutter Web build, not a separate React rewrite.
- The original repository currently has no tracked `assets/` directory, although `pubspec.yaml` and several screens reference image and audio files under `assets/`. Add the original media files before expecting the original splash, backgrounds, role art and sound effects to appear. Until then, some image widgets may show missing-asset errors at runtime.
- Multiplayer phase timing and game-state ownership should be moved to a trusted server-side coordinator before public production use. The current clients each run their own phase timer.
- The winner screen currently clears the root of the Realtime Database. Replace that with cleanup scoped to the current room/game before production use.

## Browser build status

The web metadata and a case-sensitive Dart import have been updated on the `web-browser-upgrade` branch. Run the commands above to validate the build in your local Flutter environment.
