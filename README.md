# WeatherTrack

A minimalist **Liquid Glass** Android weather application built with Kotlin and Jetpack Compose featuring live local weather, a 7-day forecast, global coverage across all countries, interactive animated skies, dark mode support, and Google Sign-In cloud sync.

## Public APK Download (Android)

Download and install **WeatherTrack** directly on any Android device using the public links below:

- **Latest Release Direct APK Download (`v1.0.0`):**
  https://github.com/cadetsaif11-lgtm/track-weathersaif-apk/releases/latest/download/WeatherTrack.apk

- **Pre-Release Direct APK Download (`v1.0.0-pre`):**
  https://github.com/cadetsaif11-lgtm/track-weathersaif-apk/releases/download/v1.0.0-pre/WeatherTrack.apk

- **Latest Release Portal:**
  https://github.com/cadetsaif11-lgtm/track-weathersaif-apk/releases/latest

- **All Releases (Stable & Pre-Releases):**
  https://github.com/cadetsaif11-lgtm/track-weathersaif-apk/releases

- **Repository:**
  https://github.com/cadetsaif11-lgtm/track-weathersaif-apk

> **Important:** Make sure the repository is set to **Public** and that `WeatherTrack.apk` is published on GitHub Releases (automatically created by `.github/workflows/release.yml` on push, or uploaded manually under **Releases → Create a new release**).

### How to Install on Android

1. Tap the direct download link above on your Android phone or tablet.
2. Open the downloaded **`WeatherTrack.apk`** file from your notifications or **Downloads** folder.
3. If prompted, allow **"Install unknown apps"** for your browser or file manager.
4. Tap **Install**, then launch **WeatherTrack**.

## Features

- **Local GPS Weather:** Automatically detects your current location (`ACCESS_COARSE_LOCATION`) for real-time conditions, temperature, feels-like, wind speed and direction, humidity, UV index, atmospheric pressure, cloud cover, and sunrise/sunset times.
- **7-Day & 24-Hour Forecasts:** Horizontal hourly outlook strip and expandable 7-day forecast with thermal range bars.
- **All Countries & Global Search:** Browse a curated directory of 195+ countries across all continents or search any city worldwide via Open-Meteo Geocoding.
- **Liquid Glass UI & Interactive Sky Animations:** Layered translucent cards with specular highlights and physics-driven animated weather states (clear sun, starry night, clouds, rain, thunderstorm lightning, snow, and fog) that react to taps and drags.
- **Light, Dark & System Themes:** Seamless theme switching with Celsius (`°C`) and Fahrenheit (`°F`) support.
- **Google Sign-In & Cloud Sync:** Authenticate via Jetpack Credential Manager and Firebase Auth to sync your saved global locations and preferences in Cloud Firestore.

## Automated Release Workflow

This repository includes `.github/workflows/release.yml`, which automatically builds and verifies `WeatherTrack.apk` (with SHA-256 checksum) and publishes both:

- **Pre-Release** (`v1.0.0-pre`, marked `prerelease: true`)
- **Latest Release** (`v1.0.0`, marked **Latest**)

on every push to any branch, `v*` tag, or manual **Run workflow** dispatch.

### Manual Release Option

1. Generate the APK (in Google AI Studio: **Settings → Generate APK**).
2. Rename the file to **`WeatherTrack.apk`**.
3. Open https://github.com/cadetsaif11-lgtm/track-weathersaif-apk/releases/new:
   - For the **Pre-Release**: tag `v1.0.0-pre`, attach `WeatherTrack.apk`, check **Set as a pre-release**, and click **Publish release**.
   - For the **Latest Release**: tag `v1.0.0`, attach `WeatherTrack.apk`, check **Set as the latest release**, and click **Publish release**.

## Developer Credits

- **Developer & UI Architect:** Abdullah Saif Bin Nazrul
- **Weather & Geocoding Data:** [Open-Meteo](https://open-meteo.com/)
