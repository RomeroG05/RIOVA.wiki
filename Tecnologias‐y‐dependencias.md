# Tecnologías y dependencias

Se describen las dependencias **declaradas en `pubspec.yaml`**, no una lista genérica de tecnologías de Flutter.

| Tecnología | Uso dentro de RÍOVA |
|---|---|
| Flutter / Dart | Interfaz, reglas de los juegos y ejecución móvil |
| `flutter_riverpod` ^3.5.0 | Estado del explorador, preferencias, sensores y servicios |
| `go_router` ^18.1.4 | Navegación por rutas y cuatro pestañas persistentes |
| `shared_preferences` ^2.5.6 | Perfil, progreso y preferencias guardados en el dispositivo |
| `flutter_map` ^8.3.2 | Mapa interactivo a partir de teselas cartográficas |
| `latlong2` ^0.10.1 | Coordenadas y geometrías geográficas |
| `geolocator` ^14.1.2 | Acceso a la posición del dispositivo, sujeto a permisos |
| `mobile_scanner` ^7.5.0 | Lectura de códigos QR con cámara |
| `qr_flutter` ^4.1.0 | Representación de códigos QR para tótems |
| `flutter_tts` ^4.2.5 | Lectura en voz alta del contenido |
| `flutter_localizations` | Localización española de componentes de Flutter |
| `firebase_core` ^5.2.0 | Inicialización opcional de Firebase |
| `firebase_auth` ^7.1.0 | Sesión anónima para sincronización |
| `cloud_firestore` ^7.2.0 | Contenido, sensores, avance y métricas remotas |
| `flutter_test` | Pruebas automatizadas |
| `flutter_lints` ^6.0.0 | Reglas de análisis de Dart |
| `flutter_launcher_icons` ^0.14.4 | Generación de iconos de Android |

## Herramientas de desarrollo

El repositorio incluye archivos Flutter para Android y `tool/` con utilidades de apoyo. Un flujo habitual de desarrollo utiliza **Visual Studio Code**, extensiones Flutter/Dart, terminal y emulador o teléfono Android. Es una recomendación de entorno, no una dependencia que el código exija.

## Recursos de interfaz

- **Fuentes locales:** Quicksand (500, 600, 700) y Nunito (400, 600, 700, 800), declaradas en `pubspec.yaml`.
- **Fotografías:** directorios `assets/places/<sector>/`, imágenes WebP de los sectores.
- **Iconos:** `assets/icon/icon.png` y `icon_foreground.png`; iconos adaptativos de Android.
- **Ilustraciones:** `CustomPainter`, escenas y mascota dibujadas con Flutter.

## Plataforma y configuración

El paquete declara `version: 1.0.0+1` y `environment: sdk: ^3.13.5`. El archivo de iconos define `min_sdk_android: 24`, pero el mínimo efectivo de compilación debe revisarse también en `android/app/build.gradle.kts`. El punto de entrada fuerza orientación vertical (`portraitUp`).

**Fuente:** [`pubspec.yaml`](https://github.com/RomeroG05/RIOVA/blob/main/pubspec.yaml), [`lib/main.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/main.dart).
