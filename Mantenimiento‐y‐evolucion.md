# Mantenimiento y evolución de la documentación

## Objetivo

Esta wiki está diseñada como documentación **viva**. Debe actualizarse cuando cambie una característica relevante, sin incorporar capturas provisionales antes de cerrar el diseño final.

## Convenciones sugeridas

- Describir el estado que existe en `main`, no funcionalidades imaginadas.
- Enlazar el archivo fuente que implementa cada característica.
- Separar: **implementado**, **en pruebas**, **planeado**.
- En cambios sustanciales, actualizar la página del módulo afectado y añadir la referencia al commit o PR.
- Mantener `README.md` fuera de esta labor, por petición del colaborador.

## Posibles áreas a revisar antes de una publicación

1. Verificar en Android real el flujo de cámara, ubicación y permisos.
2. Confirmar que el contenido de sectores y las coordenadas coinciden con ubicaciones físicas.
3. Distinguir visualmente sensores simulados y lecturas IoT en vivo.
4. Comprobar políticas de uso de OpenStreetMap, fuentes y fotografías.
5. Ejecutar pruebas automatizadas y añadir resultados reproducibles.
6. Verificar reglas de Firestore y funcionamiento offline/online.
7. Documentar política de datos para perfiles anónimos.
8. Revisar icono, firma de publicación, versiones y requisitos del dispositivo.

La enumeración anterior son **recomendaciones de revisión**, no afirmaciones de defectos detectados.

## Protocolo de actualización

- Para una pantalla nueva: agregarla a [[Pantallas-y-navegacion]].
- Para un paquete nuevo: actualizar [[Tecnologias-y-dependencias]].
- Para nuevas reglas de premios: modificar [[Gamificacion-y-progreso]].
- Para nuevos campos en Firestore: actualizar [[Firebase-y-datos]].
- Para nuevas imágenes definitivas: completar [[Capturas-pendientes]].

## Control de versiones editorial

Fecha de primera elaboración de esta wiki: **24 de noviembre de 2026**. Basada en la rama **`main`** del repositorio `RomeroG05/RIOVA`, con su árbol de código revisado ese día. La documentación debe revisarse nuevamente si hay nuevos commits.
