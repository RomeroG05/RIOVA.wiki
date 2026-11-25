# Arquitectura y estructura del proyecto

La organización actual separa aplicación, componentes visuales, datos, lógica de estado y pantallas. No utiliza una carpeta plana con todas las pantallas.

```text
RIOVA/
├── lib/
│   ├── main.dart                  # inicialización, repositorios, Firebase
│   ├── app.dart                   # MaterialApp.router, idioma y tema
│   ├── firebase_options.dart      # opciones de Firebase por plataforma
│   ├── core/
│   │   ├── router/app_router.dart # GoRouter y nombres de rutas
│   │   ├── theme/                 # colores, tema y animación
│   │   ├── mascot/                # mascota Río
│   │   ├── illustrations/         # escenas dibujadas
│   │   ├── widgets/              # componentes reutilizables
│   │   └── utils/                # utilidades de fechas
│   ├── data/
│   │   ├── models/               # lugar, explorador y progreso
│   │   ├── content/              # sectores, juegos, economía y tienda
│   │   ├── repositories/         # guardado local
│   │   └── remote/               # Firebase, sensores y conversores
│   ├── features/
│   │   ├── onboarding/           # bienvenida y perfil inicial
│   │   ├── shell/                # navegación inferior
│   │   ├── home/                 # inicio
│   │   ├── map/                  # mapa, filtros, marcadores y semáforo
│   │   ├── place/                # ficha del sector
│   │   ├── library/              # biblioteca del agua
│   │   ├── games/                # centro y nueve minijuegos
│   │   ├── qr/                   # escaneo y códigos para imprimir
│   │   └── profile/              # perfil, tienda y ajustes
│   └── state/                    # controllers, proveedores y TTS
├── assets/
│   ├── fonts/
│   ├── icon/
│   └── places/                   # imágenes sectoriales WebP
├── firebase/seed.json            # datos de inicialización remota
├── firestore.rules               # permisos de Firestore
├── tool/                         # utilidades de desarrollo
├── test/                         # pruebas automatizadas
├── android/                      # proyecto Android
├── pubspec.yaml
└── README.md                     # fuera del alcance de esta wiki
```

## Flujo al abrir la aplicación

1. `main.dart` prepara Flutter, orientación vertical y estado de sistema.
2. Inicializa `PrefsProgressRepository` y `PrefsSettingsRepository`.
3. Intenta iniciar Firebase. Si no está disponible, continúa con datos locales.
4. Registra los repositorios y servicios dentro de `ProviderContainer` (Riverpod).
5. Si existe conexión remota, intenta actualizar sectores y preguntas.
6. Lanza `RiovaApp`, que configura `MaterialApp.router`, el tema y las opciones accesibles.
7. `app_router.dart` elige bienvenida, creación de perfil o pestañas principales.

## Responsabilidades principales

**`core`** implementa la presentación común: cabecera, botones, tarjeta, colores, escenas, movimiento y mascota. **`data`** define qué es un lugar, qué se guarda y qué contenido se presenta. **`state`** administra el progreso, los sensores y ajustes compartidos. **`features`** reúne las pantallas y las interacciones de cada módulo.

## Diagrama lógico

```mermaid
flowchart TD
    A[main.dart] --> B[Repositorios locales]
    A --> C[Firebase opcional]
    A --> D[ProviderContainer]
    D --> E[RiovaApp]
    E --> F[GoRouter]
    F --> G[Bienvenida y perfil]
    F --> H[Inicio / Mapa / Juegos / Perfil]
    H --> I[Estado Riverpod]
    I --> B
    I --> C
    H --> J[Datos empaquetados]
```

**Fuentes:** [`lib/main.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/main.dart), [`lib/app.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/app.dart), [`lib/core/router/app_router.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/core/router/app_router.dart).
