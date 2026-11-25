# Gamificación, progreso y personalización

## Identidad del explorador

`ExplorerProfile` almacena nombre, edad y avatar. Los avatares definidos son **oso de anteojos**, **cóndor andino**, **nutria de río** y **tortuga charapa**. El asistente de creación del perfil se encuentra en `features/onboarding/create_explorer_screen.dart`.

## Qué guarda el avance

`ExplorerProgress` registra gotitas, visitas, juegos terminados, mejores puntajes, repaso, listas de acciones, rachas y accesorios adquiridos/equipados. El estado se administra con Riverpod a través de `state/explorer_controller.dart`.

## Economía de gotitas

Las cantidades se centralizan en `data/content/economy.dart`:

| Acción | Recompensa de referencia |
|---|---:|
| Primera visita validada con QR | 30 |
| Pregunta correcta al primer intento | 10 |
| Pregunta en intento posterior | 3 |
| Lista de acciones completada una vez por sector | 5 |
| Repetir un minijuego ya ganado | 5 |
| Tope diario de repetición de juegos | 40 |
| Bono de misión diaria | 30 |

El valor final de un juego nuevo depende de su ficha `GameInfo`. Las gotitas obtenidas se usan para calcular el nivel, pero **gastar gotitas disponibles en la tienda no reduce el nivel**. La implementación distingue saldo y experiencia acumulada.

## Niveles, medallas y rachas

- La actividad diaria se registra para calcular la racha actual y la mejor racha.
- Se otorgan medallas por visitas o progreso, según el catálogo.
- La misión del día propone una actividad y concede un bono cuando se cumple.
- La pantalla de perfil reúne logros, nivel y personalización.

## Tienda

`features/profile/store_screen.dart` dispone de dos secciones: **sombreros** y **banners** para el perfil. Algunos requieren nivel mínimo; una compra se verifica contra el saldo disponible y se puede equipar el accesorio. Los catálogos están en `hat_content.dart` y `banner_content.dart`.

## Persistencia

El perfil y el progreso se convierten a JSON y se guardan con `shared_preferences` mediante `PrefsProgressRepository`. El usuario puede reiniciar su aventura desde las opciones de la app. La sincronización con la nube se hace mediante servicios opcionales, separados de la lógica de premios.

**Fuentes:** [`economy.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/content/economy.dart), [`explorer.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/models/explorer.dart), [`explorer_controller.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/state/explorer_controller.dart), [`store_screen.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/features/profile/store_screen.dart).
