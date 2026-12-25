# Local Emulator Testing (Windows)

- Existing AVD: `medium_phone` (Android 35, `x86_64`). Check `adb devices` first; do not create a new AVD unless missing.
- Do NOT run `android run` directly from repo root (it resolves root project `:` instead of `:app`).
- Build & deploy:
  1. `.\gradlew.bat assembleDebug`
  2. `android run --apks app\build\outputs\apk\debug\app-debug.apk --device <serial>`
- Verify UI & crashes:
  - `android layout --device <serial> --pretty` (primary)
  - `android screen capture --device <serial> -o <path>` (when visual check is needed)
  - `adb -s <serial> logcat -d -s AndroidRuntime:E`
