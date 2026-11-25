# Instalación y ejecución

## Requisitos

- Flutter SDK compatible con las restricciones de Dart declaradas en `pubspec.yaml` (`sdk: ^3.13.5`).
- Dart y editor de desarrollo (VS Code o Android Studio).
- Android SDK, teléfono Android o emulador para funciones de cámara y ubicación.
- Conexión a internet si se desean mapas en línea y sincronización con Firebase.

## Obtener el código

```bash
git clone https://github.com/RomeroG05/RIOVA.git
cd RIOVA
flutter doctor
flutter pub get
```

## Comprobar el proyecto

```bash
flutter analyze
flutter test
```

**Nota:** estos comandos están documentados como procedimiento. Su ejecución exitosa no ha sido certificada en esta revisión; conviene guardar las salidas de terminal de la versión final.

## Ejecutar en Android

```bash
flutter devices
flutter run -d <ID_DEL_DISPOSITIVO>
```

En Windows, si al pulsar F5 intenta compilar para escritorio sin tener Visual Studio C++ instalado, elige explícitamente el dispositivo Android. La interfaz de RÍOVA está diseñada principalmente para uso vertical en teléfono.

## Empaquetar

```bash
flutter build apk --release
```

Antes de distribuir: comprobar identificador de paquete, firma de publicación, permisos de cámara y ubicación, políticas de privacidad y acceso a Firebase. No se debe describir una compilación como publicada solo por existir una configuración `android/`.

## Firebase

La configuración Android se encuentra en `android/app/google-services.json`, `lib/firebase_options.dart` y `firebase.json`. El proyecto Firebase se identifica como `appriova` en el código. Para utilizar sincronización, revisar que el proyecto esté activo, la autenticación anónima esté habilitada y las reglas sean las esperadas. **No copiar ni publicar credenciales privadas de servicio.** La app está diseñada para continuar con contenido local si Firebase no inicia.

## Archivos de soporte

- `firebase/seed.json`: datos para poblar colecciones.
- `tool/seed_firestore.py`: utilidad de inicialización; revisar sus opciones y credenciales antes de usarla.
- `tool/render_icon_test.dart`: ayuda para generar recursos de iconos.
- `pubspec.yaml`: dependencias, fuentes, assets e iconos.

## Problemas habituales

- **No encuentra imágenes:** comprobar rutas en `assets/places/` y su declaración en `pubspec.yaml`.
- **No aparecen mapas:** revisar internet y acceso a teselas cartográficas.
- **No funciona QR:** comprobar cámara/permisos, dispositivo compatible y código válido de tótem.
- **No sincroniza:** comprobar Firebase, reglas y autenticación anónima. La app puede continuar localmente.
- **Los cambios de clase fallan en Hot Reload:** detener y realizar Hot Restart o reiniciar la ejecución.

**Referencia:** [`pubspec.yaml`](https://github.com/RomeroG05/RIOVA/blob/main/pubspec.yaml), [`lib/main.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/main.dart).
