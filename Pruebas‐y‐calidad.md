# Pruebas y calidad

El repositorio contiene pruebas automatizadas en el directorio `test/`. La presencia de pruebas no garantiza que todas pasen en el estado actual: **no se ejecutaron durante esta revisión documental**.

| Archivo | Cobertura prevista por nombre y estructura |
|---|---|
| `logic_test.dart` | Reglas de progreso y lógica de la app |
| `cloud_logic_test.dart` | Lógica relacionada con sincronización/remoto |
| `narrow_screens_test.dart` | Comportamiento en pantallas estrechas |
| `new_games_test.dart` | Nuevos minijuegos |
| `onboarding_flow_test.dart` | Flujo de bienvenida y creación de perfil |
| `sequential_swap_test.dart` | Comportamiento secuencial de estados/interacciones |
| `settings_test.dart` | Configuración y preferencias |
| `store_test.dart` | Compras, equipamiento y condiciones de tienda |

## Comandos

```bash
flutter pub get
flutter analyze
flutter test
flutter test test/settings_test.dart
flutter test test/store_test.dart
```

## Plan de comprobación manual

1. Abrir app sin perfil y crear un explorador.
2. Cambiar de Inicio a Mapa, Juegos y Perfil y regresar.
3. Abrir una ficha de sector desde el mapa.
4. Probar filtros, acercamiento y geolocalización con permiso concedido y denegado.
5. Escanear QR válido, inválido y repetido.
6. Completar una pregunta o un minijuego; revisar recompensa y progreso.
7. Reiniciar la aplicación y verificar persistencia local.
8. Probar sin internet y comprobar qué se mantiene disponible.
9. Probar modo claro/oscuro, tamaño de texto y reducción de movimiento.
10. Si Firebase está habilitado, verificar sincronización y permisos de acceso.

## Registro de incidencias

Para cada error guardar: versión/commit, equipo, Android o emulador, pasos, resultado esperado, resultado real y, cuando convenga, registro de terminal. No publicar información privada de usuarios ni claves de acceso.

## Estado de esta wiki

Revisión **estática del código** de la rama `main`; no corresponde a una certificación de rendimiento, seguridad o ausencia de errores.

**Referencias:** [`test/`](https://github.com/RomeroG05/RIOVA/tree/main/test), [`analysis_options.yaml`](https://github.com/RomeroG05/RIOVA/blob/main/analysis_options.yaml).
