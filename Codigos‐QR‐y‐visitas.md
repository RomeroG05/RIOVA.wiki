# Códigos QR y registro de visitas

## Finalidad

Los códigos QR representan tótems o paradas fluviales. Su propósito es relacionar una visita presencial con el sector educativo correspondiente y otorgar recompensas la primera vez que se registra correctamente.

## Formato

El modelo `Place` genera:

```dart
String get qrPayload => 'riova://totem/${totem.toString().padLeft(2, '0')}';
```

El código también contempla variantes de entrada como `RIOVA-T04`, `T04`, `T4` y `04`, interpretadas por la función `placeFromCode` del contenido del mapa.

## Flujo de lectura

1. El usuario entra a la pantalla de escaneo desde la app.
2. `MobileScanner` utiliza la cámara y detecta códigos QR.
3. La cadena leída se transforma en un `Place` conocido; se rechazan códigos ajenos a RÍOVA.
4. El usuario valida la visita.
5. `ExplorerController.registerVisit(place)` comprueba si ya fue registrada.
6. Si es una primera visita, se añade al progreso, se otorgan gotitas y se presenta un aviso de recompensa.
7. El avance se guarda localmente y se envía a Firebase en la medida de lo posible.

## Códigos para impresión

`features/qr/qr_codes_screen.dart` ofrece un catálogo de **13 códigos oficiales** para docentes y guías, usando `qr_flutter`. Se pueden visualizar en grande para imprimir o escanear desde otro dispositivo. Esta utilidad no demuestra por sí sola que los tótems físicos estén instalados.

## Seguridad y validación

El registro es una mecánica educativa en el dispositivo: comprueba que el QR corresponde a un sector definido. No debe describirse como prueba criptográfica de presencia física. Cuando se use en actividades reales, se recomienda controlar la impresión, distribución y exposición de los códigos.

**Archivos:** [`scan_qr_screen.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/features/qr/scan_qr_screen.dart), [`qr_codes_screen.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/features/qr/qr_codes_screen.dart), [`places_content.dart`](https://github.com/RomeroG05/RIOVA/blob/main/lib/data/content/places_content.dart).
