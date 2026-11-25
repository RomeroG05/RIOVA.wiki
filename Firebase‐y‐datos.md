# Firebase, datos locales y sincronización

## Diseño general

La app utiliza una estrategia **local primero**. `main.dart` carga repositorios locales antes de mostrar la interfaz y después intenta iniciar Firebase. Si no hay Firebase, `Cloud.start()` devuelve `null` y el contenido educativo empaquetado y el progreso local siguen disponibles.

## Firebase

El proyecto configurado en código se denomina `appriova`. Se utilizan **Firebase Authentication** (sesión anónima) y **Cloud Firestore**. Una sesión anónima no solicita correo ni contraseña, pero sí puede generar un identificador único para la sincronización de un dispositivo.

## Colecciones de Firestore

| Colección / ruta | Función principal |
|---|---|
| `sectors/{id}` | Datos editables de sectores |
| `quizBank/{id}` | Preguntas para el juego/cuestionario |
| `games/{id}` | Catálogo de juegos |
| `medals/{id}` | Catálogo de medallas |
| `missions/{id}` | Catálogo de misiones |
| `sensors/{id}` | Líneas base y posibles lecturas ambientales reales |
| `users/{uid}` | Perfil y progreso por usuario anónimo |
| `users/{uid}/visits/{placeId}` | Visitas registradas |
| `users/{uid}/games/{gameId}` | Partidas registradas |
| `sectorStats/{id}` | Contadores agregados por sector |
| `gameStats/{id}` | Contadores agregados por juego |
| `meta/{id}` | Metadatos de contenido |

## Sincronización de contenido

`Cloud.syncContent()` intenta leer primero contenido de la caché de Firestore y posteriormente del servidor. `PlaceCodec` aplica los campos recibidos sobre la ficha local y conserva valores empaquetados si falta un dato o llega un tipo inválido. Las fotos y la escena son recursos locales, no elementos descargados libremente desde documentos remotos.

## Progreso local

`PrefsProgressRepository` guarda perfil y progreso en el dispositivo; `PrefsSettingsRepository` almacena preferencias. Las claves de progreso y perfil tienen versión (`riova.profile.v1`, `riova.progress.v1`). Los ajustes no se suben a la nube, según el propio código.

## Reglas de acceso

El archivo `firestore.rules` define contenido público de lectura, restringe la escritura de los catálogos y sensores desde clientes y limita los documentos de usuario al propietario autenticado. También incluye validaciones para los contadores. Estas reglas deben revisarse y probarse de nuevo antes de un despliegue real.

## Distinción fundamental sobre sensores

Las lecturas generadas por `SensorNetwork` **pueden ser simuladas**; solo deben considerarse provenientes de un sensor conectado si existe lectura remota reciente marcada como real. La documentación y la interfaz no deben confundirse con monitoreo ambiental oficial.

## Privacidad y mantenimiento

- No colocar claves de servicio privadas en Git ni en la wiki.
- Describir qué datos se registran, cuánto tiempo se guardan y cómo reiniciar la aventura.
- Verificar reglas de Firestore, permisos de la app y flujo de autenticación anónima al publicar.
- Recordar que borrar datos del dispositivo o restablecer el progreso puede afectar la continuidad de una cuenta anónima.

**Archivos:** [`cloud.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/remote/cloud.dart), [`firestore.rules`](https://github.com/RomeroG05/RIOVA/blob/main/firestore.rules), [`place_codec.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/remote/place_codec.dart), [`progress_repository.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/repositories/progress_repository.dart).
