# WebView Lumbung Teknik (Java)

- WebView opens https://lumbungteknik.com/
- Sets localStorage.android = "true" (kept alive periodically)
- App icon placeholder + Splash Screen (Android 12+ compatible)

## Replace with your real logo
### App Icon
Android Studio:
Right click `app` -> New -> Image Asset -> Launcher Icons -> pilih file logo -> Finish.

### Splash Logo
Splash uses `@mipmap/ic_launcher_foreground`.
Ubah di `res/values/themes.xml` item `windowSplashScreenAnimatedIcon` kalau mau pakai drawable lain.

## Run
Open folder project di Android Studio -> Sync Gradle -> Run (▶)
