# Dot Launcher — a Nothing-OS-style home screen for Android

Black background, white dot-matrix clock with a red colon, and every app icon
redrawn as an original dot-matrix icon. It works on a Moto phone or any Android
phone (Android 8.0+).

## What it does
- Big dot-matrix clock and date on the home screen
- Dock with your Phone, Messages, Browser and Camera apps
- Swipe up (or tap ALL APPS) to open the app drawer, with search
- Long-press an app to open its App info page (uninstall from there)
- Apps with no special icon get their first letter drawn in dots

## How to build the app (you need a laptop/PC)
1. Install **Android Studio** (free): https://developer.android.com/studio
2. Open Android Studio -> **Open** -> choose this `DotLauncher` folder.
3. Wait for "Gradle sync" to finish (first time it downloads things; needs internet).
4. Menu: **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
5. When it finishes, click **locate** in the popup. You get `app-debug.apk`.

## How to install it on your phone
1. Copy `app-debug.apk` to your phone (USB cable, Google Drive, WhatsApp to yourself).
2. Tap the file. If Android asks, allow **Install unknown apps** for the app you used to open it.
3. Press the **Home** button. Android asks which home app to use -> choose **Dot Launcher** -> **Always**.

To go back to your normal home screen:
Settings -> Apps -> Default apps -> Home app -> pick your old launcher.

## Customising (good for learning!)
- Icons: edit the `#` / `.` patterns in `DotIcons.kt` (each icon is a 9x9 grid).
- Which app gets which icon: the `rules` list at the bottom of `DotIcons.kt`.
- Colours: `Palette.kt` (the red is `ACCENT`).
- Clock size / date: `MainActivity.kt`, in `buildUi()`.
- Letters and digits: `DotFont.kt` (5x7 grids).
