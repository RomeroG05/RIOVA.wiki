# Mapa, sectores y contenido educativo

## Alcance territorial

El mapa se centra en **Loja, Ecuador**. La aplicación representa los ríos **Malacatos** y **Zamora** (incluyendo el tramo Zamora Huayco en su agrupación interna), zonas y **13 sectores** asociados a lugares y tótems. Su trazado se basa en geometrías de OpenStreetMap simplificadas, según los comentarios del código.

## Modelo de lugar

`Place` incluye `id`, nombre, nombre corto, zona, río, coordenadas, número de tótem, lema, descripción, dato curioso, etiquetas, pregunta de repaso, escena visual, código del sector, titular, relato, fotografías, testimonios, problemas ambientales, línea de tiempo y especies. Cada sector puede enlazarse con un QR de formato `riova://totem/NN`.

## Organización de contenidos

- `data/content/sectors_content.dart`: 13 sectores y contenido empaquetado.
- `data/content/places_content.dart`: punto central de mapa, trazados de ríos y búsqueda de lugares/códigos.
- `data/models/place.dart`: estructuras tipadas `Place`, `PlacePhoto`, `RiverProblem`, `Species`, `QuizQuestion` y otras.
- `assets/places/`: fotografías e ilustraciones WebP ordenadas por sector.
- `data/remote/place_codec.dart`: conversión de contenido a documentos de Firestore y actualización parcial conservando valores locales.

## Sectores y fuentes de contenido

El propio código atribuye los relatos y las fotografías al periódico **«Todo lo que necesita conocer sobre los afluentes que recorren nuestra ciudad»**, Taller de Proyectos Urbano Arquitectónicos II, Loja, enero de 2026. Las fichas reescriben el contenido para niños. Los sectores están organizados en Zona Sur, Centro y Zona Norte y utilizan códigos de la serie A, B y C.

## Mapa interactivo

`MapScreen` combina `flutter_map`, `latlong2` y `geolocator`. Incluye marcadores de sectores, representación del recorrido, filtros por río/zona, animación de cámara, posición del dispositivo y panel de semáforo fluvial. La disponibilidad de ubicación real depende de permisos y hardware.

## Semáforo y lecturas ambientales

`SensorNetwork` gestiona variables de calidad del agua, nivel, temperatura y pH. **Por defecto genera valores simulados** con variación periódica alrededor de una línea base; si Firestore entrega una lectura real reciente (`live` y `liveAt`), puede priorizarla. El programa marca el origen con `live`. No interpretar los valores simulados como mediciones oficiales.

## Consideraciones

Las coordenadas de algunos sectores son aproximaciones junto al cauce. Antes de instalar tótems físicos es necesario medir las ubicaciones reales. Los mapas usan datos de OpenStreetMap; mantener la atribución a sus colaboradores y verificar las condiciones del servicio de teselas.

**Referencias:** [`places_content.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/content/places_content.dart), [`sectors_content.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/content/sectors_content.dart), [`sensor_network.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/state/sensor_network.dart).
