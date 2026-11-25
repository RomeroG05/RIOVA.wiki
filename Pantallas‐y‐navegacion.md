# Pantallas y navegación

La navegación está definida en `lib/core/router/app_router.dart` con **GoRouter**. Utiliza cuatro pestañas principales dentro de `StatefulShellRoute.indexedStack`, que conserva la navegación y el desplazamiento de cada pestaña.

| Pantalla / módulo | Ruta | Archivo de referencia |
|---|---|---|
| Bienvenida | `/` | `features/onboarding/welcome_screen.dart` |
| Crear explorador | `/crear` | `features/onboarding/create_explorer_screen.dart` |
| Inicio | `/inicio` | `features/home/home_screen.dart` |
| Biblioteca del Agua | `/inicio/biblioteca` | `features/library/library_screen.dart` |
| Mapa | `/mapa` | `features/map/map_screen.dart` |
| Detalle de sector | `/mapa/lugar/:id` | `features/place/place_screen.dart` |
| Centro de juegos | `/juegos` | `features/games/games_hub_screen.dart` |
| Perfil | `/perfil` | `features/profile/profile_screen.dart` |
| Tienda | `/perfil/tienda` | `features/profile/store_screen.dart` |
| Ajustes | `/perfil/ajustes` | `features/profile/settings_screen.dart` |
| Escáner QR | `/escanear` | `features/qr/scan_qr_screen.dart` |
| Juego individual | `/juego/:id` | `features/games/game_host.dart` |
| Códigos de tótem | `/codigos` | `features/qr/qr_codes_screen.dart` |

## Navegación inferior

`MainShell` implementa cuatro destinos: **Inicio, Mapa, Juegos y Perfil**. La biblioteca se abre desde Inicio; los detalles se abren desde Mapa. Las pantallas de escaneo y juegos se presentan fuera de la barra inferior.

## Primer uso

El usuario llega a la bienvenida y puede crear un explorador con nombre, edad y avatar. El router controla el acceso a las pestañas principales cuando no existe un perfil. El perfil local se conserva entre sesiones según las preferencias del dispositivo.

## Pantallas educativas

**Inicio:** presentación, accesos al mapa, minijuegos, biblioteca y logros; muestra el nivel.  
**Mapa:** ríos, sectores, filtros y lectura ambiental; admite centrar el mapa en un lugar.  
**Sector:** fotografías, textos, problema ambiental, relatos y acciones educativas.  
**Biblioteca:** historias, cuentos y datos curiosos; opción de lectura en voz alta.  
**Juegos:** catálogo, bloqueos y progreso por minijuego.  
**Perfil:** avatar, nivel, gotitas, logros, racha y accesorios.  
**Ajustes:** tema, letras, reducción del movimiento y voz.

## Fragmento clave

```dart
StatefulShellRoute.indexedStack(
  builder: (context, state, shell) => MainShell(shell: shell),
  branches: [ /* Inicio, Mapa, Juegos y Perfil */ ],
)
```

Esta estructura permite navegar entre secciones principales sin destruir automáticamente el estado de las otras pestañas.

**Referencia:** [`app_router.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/core/router/app_router.dart), [`main_shell.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/features/shell/main_shell.dart).
