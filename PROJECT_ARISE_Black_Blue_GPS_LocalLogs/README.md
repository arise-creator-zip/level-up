# PROJECT ARISE — Black & Electric Blue (GPS + Local Logs build)

Native Android app project for Pixel 8 / Android. Built with Kotlin and Jetpack Compose.

## Implemented in this source version
- Black + electric-blue theme and five bottom tabs: Home, Run, Gym, Quests, Profile.
- GPS run recording using Android's GPS provider while the app is open and the Run screen is active.
- Live distance, elapsed time, GPS point count and a route trace preview.
- Saves completed runs locally (runs shorter than 30 m are not saved).
- Gym exercise logger with sets, reps and optional load/note; workout history is saved locally.
- Quest completion toggles, XP and level progress saved locally.

## Not implemented / not verified yet
- Background GPS tracking when the app is closed or screen is off. Keep the app open during a run.
- Samsung Health / Health Connect data import, steps, heart rate, sleep or automatic watch sync.
- Cloud backup, account profiles / separate family profiles, server sync, route map tiles, or production release signing.
- APK build and physical-device testing have not been performed by this project generation step.

## Build APK with GitHub Actions
1. Create a GitHub repository for the Android app.
2. Upload the contents of this folder to the repository root (including `.github`).
3. Open **Actions** and run **Build PROJECT ARISE APK** (or push to `main`).
4. Download the `project-arise-debug-apk` artifact from the completed workflow run.
5. Extract `app-debug.apk`, transfer it to your Pixel 8, and install it. Only install APKs built from your own repository.

## GPS notes
- Android will request location permission when you press START GPS RUN.
- GPS accuracy depends on device settings, sky visibility and surroundings.
- This build records only while the app process is active; do not rely on it for background tracking.
- The route preview draws the GPS trace on a local grid; it is not a street map.

## Watch data path (future integration)
Galaxy Watch8 → Samsung Health → Health Connect → PROJECT ARISE. Samsung Health must share supported records with Health Connect, and ARISE must request the relevant Health Connect permissions before importing them.
