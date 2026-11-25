# Minijuegos y aprendizaje

RÍOVA incorpora **nueve minijuegos**, identificados en `GameId` y distribuidos en `lib/features/games/`. El centro de juegos muestra tarjetas, dificultades y requisitos de desbloqueo; `GameHost` abre el minijuego adecuado a partir de la ruta `/juego/:id`.

| Identificador en código | Archivo principal | Propósito aproximado de la mecánica |
|---|---|---|
| `rescata` | `rescata/rescue_river_game.dart` | Rescatar elementos o seres asociados al río |
| `quiz` | `quiz/loja_quiz_game.dart` | Preguntas sobre Loja y sus ríos |
| `detective` | `detective/flood_detective_game.dart` | Comprender situaciones vinculadas a inundaciones |
| `palabras` | `palabras/word_search_game.dart` | Encontrar palabras temáticas |
| `camino` | `camino/water_path_game.dart` | Juego de recorrido del agua |
| `guardianes` | `guardianes/nature_memory_game.dart` | Memoria de elementos naturales |
| `mitos` | `mitos/myths_game.dart` | Identificar afirmaciones sobre el río |
| `recicla` | `recicla/recycle_game.dart` | Clasificación o reciclaje |
| `rompecabezas` | `rompecabezas/river_puzzle_game.dart` | Rompecabezas relacionado con el río |

Los nombres de las mecánicas se resumen a partir de su código y rutas; los detalles de reglas, puntuación y animaciones de cada juego se documentarán individualmente si se modifican en futuras versiones.

## Catálogo y condiciones de acceso

`data/content/game_content.dart` centraliza el catálogo, el identificador `GameId`, los textos, el tipo de juego, la recompensa y la regla `UnlockRule`. Algunos minijuegos están disponibles desde el inicio y otros se desbloquean al conseguir un nivel, visitar una zona o escanear una cantidad de tótems. Las condiciones se evalúan de acuerdo al avance del explorador.

## Resultado y recompensas

Al finalizar un juego, la lógica se comunica con `ExplorerController.completeGame`. Se conserva el mejor puntaje y se decide la recompensa según se haya ganado por primera vez o repetido una actividad ya completada.

## Contenido complementario

Las fichas de sector tienen preguntas de repaso y la **Biblioteca del Agua** contiene historias y datos curiosos. El contenido está vinculado al contexto local de Loja y en ciertas partes puede actualizarse desde Firestore.

**Fuentes:** [`game_content.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/content/game_content.dart), [`game_host.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/features/games/game_host.dart), [`games_hub_screen.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/features/games/games_hub_screen.dart).
