---
id: 7f7c1c75-2d79-4b83-bd8e-ec4c60b2f83d
version: 1.0.5
status: in_progress; deliverables materially updated; exhaustive content review pending
owner: Ant-Briar
updated_at: 2026-12-02T06:30:00-03:00
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
---
# Checkpoint de tarea — Ant-Briar

## Snapshot y acceso
- Repositorio: gatoscientist/Softly
- Ref/commit fijado: 315e06712d28e74455e5d366e11086a90866248e
- Git Trees API recursive: verificada; 261 entradas; truncated=false.
- 216 blobs: 201 Markdown, 14 JSON/JSONL, 1 .gitattributes.
- Inventario actual: 125 rutas R (contenido recuperado directamente) y 136 M (metadata-only o no leídas semánticamente en esta pasada; incluye directorios). No confundir recuperación de contenido con auditoría línea por línea.
- Cambios de entregables en main no alteran el snapshot fijado.

## Corrección de continuidad
El bloqueo anterior sobre el árbol fue un diagnóstico prematuro. La tarea actual incluye el procedimiento Git Trees API y se verificó que funciona. La barrera anterior queda registrada como incidencia de ejecución, no como bloqueo vigente.

## Entregables persistidos
- ENTREGA.md — índice parcial, commit 6f37f2f1fa41de8c69b2223dea66bf9e18c490a5.
- INVENTARIO-RUTAS.md — inventario completo, última actualización 8347aaab3dd44d46dce5a380d0fa3c2cc0aa4712.
- MATRIZ-PROCEDENCIA-COHERENCIA.md — última actualización 9173d9bbb506fb9013a8cdc48a53f166b9f07f30.
- DIVERGENCIAS-MATERIALES.md — última actualización 41a1e33b307243ace5c87a7cff0ba32c742be116.
- MAPA-ESTADOS-DOCUMENTALES.md — última actualización b24e800b9a3310b547004ddf7284bbe82e396701.
- SINTESIS-TRAZABLE.md — última actualización 45c603925d6ed6680dcbbe12a637b047b105c433.

## Divergencias materiales nuevas/confirmadas
- Runtime fuera de norma vs ADR/índices/experimentos con estado accepted/probado.
- Molde universal obsoleto vs operating-model/catálogos que lo declaran canónico.
- Lente retirado vs sección activa en SOFTLY.md.
- Protocolo de consola obligatorio en núcleo vs activación pendiente.
- Registro taxonómico 1.1.0 con active-standby vs tres identidades vigentes; v2 no canónico/NO-GO.
- Schema de handoff no obliga task_id.
- RESET-CORE-002 aparece como material inactivo en archive/v1.0-legacy.
- SOFTLY.md v2.0.0 contiene texto de Softly 1.1 como versión puente.
- KAT-SOFTLY-RUNTIME-001 permanece ready pese al cierre administrativo de tareas Runtime.
- logs/threads/README.md mantiene obligación universal de «Guarda esta incidencia»/«Cierra el Hilo» frente al molde que declara obsoleta esa herencia.

## Estado real
El árbol está inventariado completo; se han leído y contrastado fuentes normativas, contratos, tareas, schemas, índices, archivo, registros, investigación y respuestas seleccionadas. La lectura semántica de todos los blobs textuales no está terminada; 136 rutas continúan metadata-only o sin revisión semántica completa. Los informes se etiquetan como parciales y no certifican aceptación global.

## Continuación
Seguir recorriendo las rutas M y ampliar el análisis según evidencia. Actualizar entregables e inventario en límites naturales, sin detener el mandato por un checkpoint. No modificar fuentes ni resolver decisiones de gobierno. No declarar cierre hasta completar la cobertura exigida por TASK.md o dejar constancia de un impedimento real, específico y reproducible.
