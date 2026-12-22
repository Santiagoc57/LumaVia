# Luma Vía

Consulta la velocidad del trayecto y escucha avisos locales.

**[Cómo empezar](#compilar)** · [English](../README.md) · [Contacto](https://github.com/Santiagoc57/LumaVia/issues/new?title=Contacto%20%7C%20Luma%20V%C3%ADa) · [![CI](https://github.com/Santiagoc57/LumaVia/actions/workflows/build.yml/badge.svg)](https://github.com/Santiagoc57/LumaVia/actions/workflows/build.yml)

**Primera prueba.** Con el vehículo estacionado, configura el GPS y revisa la velocidad en pantalla. La cobertura depende de los datos de Medellín y el Valle de Aburrá. Respeta siempre la señalización.

<img src="assets/social-preview.png" width="480" alt="Luma Vía · Android · Medellín">

Las apps de navegación avisan de algunas cámaras, a veces. **Luma Vía** (paquete `com.lumacontrol.via`) arranca sola
cuando manejas, mira solo las cámaras **delante de ti y en tu sentido**, y te dice dónde está cada una y su límite
300 m antes en ciudad o 2 km antes en carretera, bajando Google Maps un momento para que la oigas.

> [!NOTE]
> Los datos de cámaras incluidos cubren Medellín y el Valle de Aburrá. También es parte del
> [monorepo Luma](https://github.com/Santiagoc57/LumaBright).

## Funciones

| Función | Descripción |
| --- | --- |
| **Arranca sola** | Cuando se conecta el Bluetooth del carro, cuando Android detecta que vas en un vehículo o cuando Maps, Zaxor o Waze empiezan a navegar; se detiene al bajarte, al acabar la ruta o tras 15 minutos sin moverte. |
| **Burbuja de velocidad** | Una burbuja que se arrastra sobre el mapa: tu velocidad en el círculo y el límite de la cámara en una señal roja. Recuerda su posición. |
| **Avisos hablados** | A 300 m en ciudad; en carretera a 2 km y otra vez a 500 m. Tú eliges las distancias. Con un sonido corto opcional y voz calmada o más rápida; también avisa si vas por encima del límite cerca de una cámara. |
| **Solo lo que viene** | Ignora las cámaras que quedaron atrás o que miran el otro sentido. Normaliza calles («Cl. 10» = «Calle 10»). |
| **Imagen del punto** | La notificación muestra la foto de la cámara o un mapa pequeño de OpenStreetMap con la flecha del sentido. |
| **Tus cámaras** | Agrega una cámara mientras manejas; las inactivas se pueden incluir o no. Las 20 más cercanas salen en el inicio; la lista completa tiene buscador. |
| **Registro de viajes** | Los últimos 120 viajes y un resumen semanal: km, velocidad media, cámaras y excesos, más un resumen hablado al llegar. |
| **Widget y botón** | Velocidad, próxima cámara y distancia mientras manejas, botón para empezar si no; botón en Ajustes rápidos. |
| **Bienvenida y ayuda** | Un recorrido animado la primera vez, cómo se usa, qué pasa con tus datos, pasarle la app a alguien y un botón para borrar todo. |

## Cómo funciona

```mermaid
flowchart LR
  bt["Bluetooth del carro"] --> start
  ar["Reconocimiento de actividad<br/>(en vehículo)"] --> start
  nav["Maps · Zaxor · Waze<br/>notificación de navegación"] --> start
  tile["Botón / widget"] --> start
  start["DriveService<br/>GPS"] --> ahead["Cámaras adelante<br/>y en tu sentido"]
  cams[("cams.kml (SIMM) + ansv.tsv<br/>+ tus cámaras<br/>actualizado cada semana")] --> ahead
  ahead --> voice["Voz: 300 m en ciudad, 2 km en carretera<br/>baja Maps"]
  ahead --> bubble["Burbuja de velocidad<br/>sobre el mapa"]
  start --> trips[("Viajes<br/>últimos 120 + resumen semanal")]
```

## Fuentes de datos

| Fuente | Uso |
| --- | --- |
| Mapa de fotodetección de Medellín (SIMM), KML público | cámaras y límites, incluido y actualizado cada semana |
| Listado público de cámaras de la ANSV | cámaras del área metropolitana |
| Teselas de [OpenStreetMap](https://www.openstreetmap.org/copyright) | mapa pequeño del punto (© colaboradores de OpenStreetMap) |

No se guardan ni se extraen datos de Google, Waze ni Street View; las apps de navegación solo sirven como señal de que
empezó un viaje.

## Compilar

Necesitas JDK 21, el SDK de Android 34 y Gradle 8.7.

```bash
git clone https://github.com/Santiagoc57/LumaVia.git
cd LumaVia
gradle :app:testDebugUnitTest   # cuándo una cámara queda adelante
gradle :app:assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`. Cada push compila en GitHub Actions (artefacto
`LumaVia-APK`). Para firmar siempre con la misma clave, guarda los secretos `LUMA_KEYSTORE_B64` y
`LUMA_KEYSTORE_PASSWORD`; sin ellos se usa la clave de depuración. La clave **nunca** se guarda en el repositorio.

## Permisos

- **Ubicación** (precisa, mientras manejas): velocidad y cámaras adelante.
- **Mostrar sobre otras apps:** la burbuja.
- **Acceso a notificaciones** (opcional): arrancar con la navegación de Maps / Waze.
- **Actividad física** (opcional): arrancar cuando vas en un vehículo.
- **Bluetooth** (opcional): arrancar con tu carro.

## Estructura

```text
app/src/main/java/com/lumacontrol/via/
  DriveService               modo manejo: GPS, cámaras adelante, voz
  Cams, Roads                datos de cámaras y normalización de calles
  Bubble, ViaWidget, DriveTile   burbuja, widget y botón
  CarReceiver, MotionReceiver, NavListener   arranque y parada automáticos
  Trips, MapShot             registro de viajes e imagen de cada punto
  WelcomeActivity, HelpActivity   bienvenida, ayuda y compartir
app/src/main/assets/         cams.kml, ansv.tsv, limits.txt
```

Licencia del código: [MIT](../LICENSE).

## Contacto y colaboración

¿Te interesa Luma Vía o quieres colaborar? [No dudes en contactarme por GitHub](https://github.com/Santiagoc57/LumaVia/issues/new?title=Contacto%20%7C%20Luma%20V%C3%ADa).

[Reporta un error](https://github.com/Santiagoc57/LumaVia/issues/new?template=bug.md) o [propón una mejora](https://github.com/Santiagoc57/LumaVia/issues/new?template=feature.md). Para empezar, prueba la guía y envía una corrección con el paso que te generó dudas.

Los reportes son públicos. Omite datos personales y credenciales. Si te resultó útil, puedes dejar una estrella o [ver mis otros proyectos](https://github.com/Santiagoc57?tab=repositories).
