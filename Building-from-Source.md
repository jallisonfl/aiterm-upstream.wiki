# Building from Source

## Desktop
```bash
npm install
npm run tauri dev                              # hot reload
npm run tauri build -- --bundles appimage,deb  # release bundles
```
Prerequisites: Rust toolchain, Node 22+, and the Tauri 2 Linux packages: `libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf libssl-dev libsqlite3-dev`.

Re-run `npm install` after pulling a commit that adds packages; otherwise Vite shows a "Failed to resolve import" overlay instead of the app.

## Phone app
```bash
cd mobile && ./gradlew assembleDebug           # app/build/outputs/apk/debug/app-debug.apk
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
Needs JDK 21 and the Android SDK. Kotlin + Jetpack Compose, min SDK 26.

## Relay stack
```
relay/server/          the blind transport relay (Rust) + systemd unit
relay/protocol/        the crate the desktop, server, and gateway client share
relay/gateway-android/ the Gateway listener's Android client (optional)
```

## Tests
```bash
npx tsc --noEmit && npm run test:ui
cd src-tauri && cargo test --lib -- --test-threads=1   # serial: some tests set HOME
```
