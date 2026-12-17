<div align="center">
  <img src="docs/banner.svg" alt="Luma Vía" width="880">
  <p><sub><strong>🇺🇸 English</strong> · <a href="docs/README.es.md">🇪🇸 Español</a></sub></p>
  <p>
    <a href="https://github.com/Santiagoc57/LumaVia/actions"><img src="https://github.com/Santiagoc57/LumaVia/actions/workflows/build.yml/badge.svg" alt="Build"></a>
    <img src="https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white" alt="Android 8.0+">
    <img src="https://img.shields.io/badge/Java-plain-f89820?logo=openjdk&logoColor=white" alt="Java">
    <img src="https://img.shields.io/badge/data-open%20%26%20bundled-16a34a" alt="Open data">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT"></a>
  </p>
  <p><strong>A driving co-pilot for Android: your speed floating over Maps, a spoken warning before every photo-radar camera ahead of you, and a log of every trip. No accounts, no ads.</strong></p>
</div>

Navigation apps warn about some cameras, sometimes. **Luma Vía** (package `com.lumacontrol.via`) starts on its own when
you drive, looks only at the cameras **ahead of you and in your direction**, and tells you where each one is and its
limit at about 1 km and again at 300 m, lowering Google Maps for a moment so you hear it.

> [!NOTE]
> The bundled camera data covers Medellín and the Aburrá Valley (Colombia). The interface and voice are in Spanish.
> This app is also part of the [Luma monorepo](https://github.com/Santiagoc57/LumaBright).

## Features

| Feature | Description |
| --- | --- |
| **Starts on its own** | When your car's Bluetooth connects, when Android detects you are in a vehicle, or when Maps, Zaxor or Waze start navigating; it stops when you get out or the route ends. |
| **Speed bubble** | A draggable bubble over the map: your speed in the circle and the camera's limit in a small red sign. Its position is remembered. |
| **Spoken warnings** | At ~1 km and ~300 m, with an optional short chime and a calm or faster voice; it also warns if you are over the limit near a camera. |
| **Only what's ahead** | Cameras behind you or watching the other direction are ignored. Street names are normalized ("Cl. 10" = "Calle 10"). |
| **Picture of the spot** | The notification shows the city's photo of the camera or a small OpenStreetMap map with its direction arrow. |
| **Your own cameras** | Add a camera while driving; inactive cameras can be included or not. |
| **Trip log** | The last 120 trips and a weekly summary: km, average speed, cameras passed and times over the limit, plus a spoken summary when you arrive. |
| **Widget and tile** | Speed, next camera and its distance while driving, a start button otherwise; a Quick Settings tile. |

## How it works

```mermaid
flowchart LR
  bt["Car Bluetooth"] --> start
  ar["Activity recognition<br/>(in a vehicle)"] --> start
  nav["Maps · Zaxor · Waze<br/>navigation notification"] --> start
  tile["Tile / widget"] --> start
  start["DriveService<br/>GPS"] --> ahead["Cameras ahead<br/>and in your direction"]
  cams[("cams.kml (SIMM) + ansv.tsv<br/>+ your cameras<br/>refreshed weekly")] --> ahead
  ahead --> voice["Voice at 1 km and 300 m<br/>ducks Maps"]
  ahead --> bubble["Speed bubble<br/>over the map"]
  start --> trips[("Trips<br/>last 120 + weekly summary")]
```

## Data sources

| Source | Used for |
| --- | --- |
| Medellín photo-detection map (SIMM), public KML | cameras and limits, bundled and refreshed weekly |
| Colombia's road-safety agency (ANSV) public camera list | cameras in the metro area |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) tiles | small map of the spot (© OpenStreetMap contributors) |

No Google, Waze or Street View data is stored or scraped; navigation apps are only used as a signal that a trip started.

## Build

You need JDK 21, the Android SDK 34 and Gradle 8.7.

```bash
git clone https://github.com/Santiagoc57/LumaVia.git
cd LumaVia
gradle :app:assembleDebug
```

The APK ends up in `app/build/outputs/apk/debug/app-debug.apk`. Every push is built in GitHub Actions (artifact
`LumaVia-APK`). To always sign with the same key, set the secrets `LUMA_KEYSTORE_B64` and `LUMA_KEYSTORE_PASSWORD`;
without them the debug key is used. The key is **never** stored in the repository.

## Permissions

- **Location** (precise, while driving): speed and the cameras ahead.
- **Display over other apps:** the speed bubble.
- **Notification access** (optional): start with Maps / Waze navigation.
- **Physical activity** (optional): start when you are in a vehicle.
- **Bluetooth** (optional): start with your car.

## Project structure

```text
app/src/main/java/com/lumacontrol/via/
  DriveService               driving mode: GPS, cameras ahead, voice
  Cams, Roads                camera data and street-name normalization
  Bubble, ViaWidget, DriveTile   bubble over Maps, widget and tile
  CarReceiver, MotionReceiver, NavListener   automatic start and stop
  Trips, MapShot             trip log and the picture of each spot
app/src/main/assets/         cams.kml, ansv.tsv, limits.txt
```

Code license: [MIT](LICENSE).
