# KG Recap Live Studio — Android WebView project

This project packages the supplied HTML/CSS/JS app in `app/src/main/assets/` and opens it inside Android WebView. The Android bridge now provides local file picking, persistent app storage, local audio playback, keep-screen-on, fullscreen, device information, and external URL opening.

## Open/build
1. Open this folder in Android Studio (a recent version with Android Gradle Plugin support).
2. Allow Gradle sync to finish.
3. Connect an Android device or choose an emulator.
4. Run the `app` configuration, or use **Build > Build APK(s)**.

## Android features wired
- `openFileDialog`, `openFilesDialog`, and `pickAudio`: Android document picker; selected `content://` URIs are returned to the web app.
- `storeGet` / `storeSet`: persistent `SharedPreferences` storage.
- `audioCommand`: Android `MediaPlayer` for main and ambient tracks, including play, pause, stop, restart, jump, looping, volume, and playback events.
- `setKeepAwake`: keep the display on during a live session.
- `setFullscreen`: immersive fullscreen mode.
- `systemInfo`: Android version/device information.
- `openExternal` and `exitStudio`.
- WebView HTML file input chooser is also enabled.

## Not implemented / needs service-side work
The supplied web ZIP does not include the native/service modules required for TikTok LIVE room resolution and event streaming, YouTube live integration, browser-source frame streaming, native selfie-camera capture, or Edge TTS. Those bridge calls return a clear unsupported error rather than pretending to connect. Camera/microphone WebView permission requests remain denied until a proper runtime permission and capture flow is added.

## Source assets note
The supplied ZIP did not include `app_font.ttf`, although `index.html` references it. Add the font at `app/src/main/assets/app_font.ttf` if you have the licensed font file. Built-in audio media folders were also not present in the supplied ZIP; audio selected through the Android picker is supported, while missing bundled audio assets must be supplied separately.

## Build status
Project source has been updated, but it has not been compiled with Android Gradle or tested on a physical device in this environment. Please run Gradle sync/build in Android Studio and share any build error for correction.
