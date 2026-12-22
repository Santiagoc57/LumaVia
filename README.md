# Luma Vía

See trip speed and hear local road alerts.

**[Get started](#build)** · [Español](docs/README.es.md) · [Contact](https://github.com/Santiagoc57/LumaVia/issues/new?title=Contact%20%7C%20Luma%20V%C3%ADa) · [![CI](https://github.com/Santiagoc57/LumaVia/actions/workflows/build.yml/badge.svg)](https://github.com/Santiagoc57/LumaVia/actions/workflows/build.yml)

**Try it.** While parked, set up GPS and check the speed overlay. Coverage depends on local data for Medellín and the Aburrá Valley. Always follow posted signs.

<img src="docs/assets/social-preview.png" width="480" alt="Luma Vía · Android · Medellín">

Navigation apps warn about some cameras, sometimes. **Luma Vía** (package `com.lumacontrol.via`) starts on its own when
you drive, looks only at the cameras **ahead of you and in your direction**, and tells you where each one is and its
limit 300 m before in the city, or 2 km before on the open road, lowering Google Maps for a moment so you hear it.

> [!NOTE]
> The bundled camera data covers Medellín and the Aburrá Valley (Colombia). The interface and voice are in Spanish.
> This app is also part of the [Luma monorepo](https://github.com/Santiagoc57/LumaBright).

## Features

| Feature | Description |
| --- | --- |
| **Starts on its own** | When your car's Bluetooth connects, when Android detects you are in a vehicle, or when Maps, Zaxor or Waze start navigating; it stops when you get out, when the route ends or after 15 minutes standing still. |
| **Speed bubble** | A draggable bubble over the map: your speed in the circle and the camera's limit in a small red sign. Its position is remembered. |
| **Spoken warnings** | 300 m before in the city; 2 km and again 500 m before on the open road. You choose the distances. With an optional short chime and a calm or faster voice; it also warns if you are over the limit near a camera. |
| **Only what's ahead** | Cameras behind you or watching the other direction are ignored. Street names are normalized ("Cl. 10" = "Calle 10"). |
| **Picture of the spot** | The notification shows the city's photo of the camera or a small OpenStreetMap map with its direction arrow. |
| **Your own cameras** | Add a camera while driving; inactive cameras can be included or not. The nearest 20 are on the main screen; the full list has a search box. |
| **Trip log** | The last 120 trips and a weekly summary: km, average speed, cameras passed and times over the limit, plus a spoken summary when you arrive. |
| **Widget and tile** | Speed, next camera and its distance while driving, a start button otherwise; a Quick Settings tile. |
| **Welcome and help** | An animated first-run tour, how to use the app, what happens to your data, a way to share the app, and a button to erase everything. |

## How it works

```mermaid
flowchart LR
  bt["Car Bluetooth"] --> start
  ar["Activity recognition<br/>(in a vehicle)"] --> start
  nav["Maps · Zaxor · Waze<br/>navigation notification"] --> start
  tile["Tile / widget"] --> start
  start["DriveService<br/>GPS"] --> ahead["Cameras ahead<br/>and in your direction"]
  cams[("cams.kml (SIMM) + ansv.tsv<br/>+ your cameras<br/>refreshed weekly")] --> ahead
  ahead --> voice["Voice: 300 m in the city, 2 km on the road<br/>ducks Maps"]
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
gradle :app:testDebugUnitTest   # when a camera counts as ahead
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
  WelcomeActivity, HelpActivity   welcome, help and sharing
app/src/main/assets/         cams.kml, ansv.tsv, limits.txt
```

Code license: [MIT](LICENSE).

## Contact and contributions

Interested in Luma Vía or a collaboration? [Feel free to contact me on GitHub](https://github.com/Santiagoc57/LumaVia/issues/new?title=Contact%20%7C%20Luma%20V%C3%ADa).

[Report a bug](https://github.com/Santiagoc57/LumaVia/issues/new?template=bug.md) or [suggest a feature](https://github.com/Santiagoc57/LumaVia/issues/new?template=feature.md). For a first contribution, try the setup guide and send a correction for any step that was unclear.

Issues are public. Leave out personal data and credentials. If this helped, consider a star or [explore my other projects](https://github.com/Santiagoc57?tab=repositories).
