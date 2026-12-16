# Contributing to OpenRouter Widget

Contributions are welcome — the roadmap items (per-widget display mode, sparkline history, multiple keys) are the highest-impact places to help, but bug fixes are welcome too.

## How to contribute

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with a clear message in English.
4. Open a Pull Request describing what changed and how it was tested.

For bugs or feature ideas, open an [Issue](https://github.com/mirconegri/openrouter-widget/issues). When reporting a widget rendering issue, include your device model, Android version, and launcher — `RemoteViews` behavior varies significantly across OEM skins.

## Building

You need JDK 17 and the Android SDK (platform 34). Gradle comes from the included wrapper:

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

On Windows, use `.\gradlew.bat assembleDebug`. Point the build at your SDK with `ANDROID_HOME` or a `local.properties` file (`sdk.dir=<path to SDK>`). The GitHub Actions workflow runs the same command on every push to `main`.

## Guidelines

- Never commit an OpenRouter API key or any credential. Keys live only in `EncryptedSharedPreferences` on the device, never in the repository.
- Keep the widget dependency-free at the UI layer: classic `RemoteViews` and XML layouts, no Jetpack Glance, no Compose — see the Design Decisions section in the README.
- Background refresh stays on `WorkManager` with the 45-minute interval; do not switch to a foreground service or a shorter interval without discussing it in an issue first.
- Test on a real device or emulator (Android 8.0+) and check both display modes (ACCOUNT and KEY) and the red-dot threshold behaviour in each. To test a different API key, tap LOGOUT first — the key field only appears while logged out, and logging out resets mode and threshold to the defaults.
- Screenshots in `assets/` are referenced by the README — if you change the widget's look, update the matching screenshot.
