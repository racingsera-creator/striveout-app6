# StriveOut v2.0.0 — Your outdoor Edge

## Struttura del repository
- `android/` — Progetto nativo Android completo (`build.gradle`, `settings.gradle`, `variables.gradle`, `app/src/main/AndroidManifest.xml`, `MainActivity.java`, risorse XML/icone e `capacitor-cordova-android-plugins/`).
- `www/index.html` — Applicazione StriveOut v2.0.0 con mappe topografiche OpenTopoMap/OSM/Satellite senza watermark, telemetria live, pianificazione percorsi, profilo altimetrico SVG e analisi terreni.
- `.github/workflows/build-apk.yml` — Workflow GitHub Actions per sincronizzare, compilare e firmare l'APK (`StriveOut-v2.0.0-signed.apk`).
