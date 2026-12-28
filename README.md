# Clips Kitty Mobile

Native Android client starter for the Clips Kitty video clipping engine.

## Current status

This is the first Android UI scaffold (v0.1.0), not a complete clipping app yet. The dashboard is a working Compose screen with placeholder actions. Network, authentication, upload, job polling, clip playback and editing are the next implementation steps.

## Open in Android Studio

1. Extract this folder.
2. Open the `ClipsKittyMobile` project in Android Studio.
3. Allow Gradle sync and install the Android SDK platform/build tools requested by the project.
4. Run the `app` configuration on an Android device or emulator.

The project targets API 36 and requires Java 17. If Android Studio proposes compatible Gradle/plugin updates, apply them together and sync again.

## Architecture

- `ui/`: Jetpack Compose screens and theme.
- `data/model/`: API DTOs.
- `data/remote/`: Retrofit services and auth client (next step).
- `domain/`: use cases and repository contracts (next step).
- `worker/`: WorkManager upload/retry jobs (next step).

## Backend warning

Do not expose the original Clips Kitty API directly. It binds to loopback and has no authentication. Build the authenticated mobile gateway described in `docs/MOBILE_BACKEND_CONTRACT.md` and keep the original engine private.

## Original project relationship

The uploaded Clips Kitty source is Apache-2.0 licensed. Preserve its license and notices when modifying or redistributing its engine. The original roadmap only proposes a lightweight Android companion for Vertical Live; this project intentionally expands that scope to full clipping, which requires additional backend, storage, security and product work.
