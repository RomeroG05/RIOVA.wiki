# Diseño, identidad visual y accesibilidad

## Identidad

RÍOVA utiliza una estética infantil y ambiental: agua, naturaleza, ilustraciones y una mascota llamada **Río**. La presentación se apoya en una paleta propia, tarjetas suaves, botones de gran tamaño y animaciones de entrada. La idea es ofrecer una experiencia amigable para exploradores jóvenes.

## Sistema visual

- `core/theme/app_colors.dart`: colores y compatibilidad claro/oscuro.
- `core/theme/app_theme.dart`: tema de Flutter.
- `core/theme/app_motion.dart`: duraciones y preferencias de movimiento.
- `core/widgets/`: componentes compartidos como `AppCard`, `ChunkyButton`, `RiovaHeader`, `ProfileBanner`, `RewardDialog`, `Pressable`.
- `core/illustrations/scene_painter.dart`: ilustraciones programáticas.
- `core/mascot/rio_mascot.dart`: mascota visual.
- `assets/fonts/`: Quicksand y Nunito.

## Configuración visual

`AppSettings` dispone de modo claro, oscuro y seguimiento del sistema. El tamaño del texto ofrece las opciones **Pequeña, Normal, Grande, Muy grande**. El código también permite reducir movimiento y elegir velocidad de lectura.

## Accesibilidad

`RiovaApp` combina la escala de fuente del sistema con la elección del usuario y limita factores extremos para reducir roturas del diseño. Si la persona ha solicitado menos animaciones, la app puede desactivarlas. Las opciones de voz se implementan con `flutter_tts`.

## Navegación y adaptación

El diseño se inicia en orientación vertical y utiliza una barra inferior de cuatro destinos. Existen pruebas para pantallas estrechas. Al documentar cambios visuales se recomienda conservar estados vacíos, indicadores de carga y mensajes de error comprensibles.

## Imágenes

Las fotos WebP de sectores se encuentran en `assets/places`. Las referencias de atribución del contenido están expresadas en `sectors_content.dart`; conservar esos créditos en cualquier documentación o distribución pertinente.

**Fuentes:** [`app_theme.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/core/theme/app_theme.dart), [`settings_controller.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/state/settings_controller.dart), [`app.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/app.dart).
