---
id: 2f4f90b7-9a41-4a20-8e8b-5f7d9c3a6b20
type: deliverable
status: delivered_partial
owner: Ant-Briar
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
snapshot: 315e06712d28e74455e5d366e11086a90866248e
---
# Entrega documental — Ant-Briar

## Resultado a la fecha

El árbol del snapshot se obtuvo de Git Trees API, se verificó como recursivo completo (`truncated=false`) y se produjo un inventario de todas las rutas con tipo, tamaño y SHA. Se examinaron fuentes de autoridad, continuidad, reset, contratos, schemas y muestras representativas de investigación, logs, decisiones y archivo. Se documentaron divergencias materiales sustentadas.

**La entrega es parcial, no un cierre integral aceptado.** El mandato exige lectura y contraste semántico de todo el contenido textual; el inventario diferencia rutas con lectura directa de las que solo tienen metadata. No se afirma que el nombre de un archivo o su presencia en un índice equivalga a lectura.

## Artefactos

- [Inventario completo de rutas](INVENTARIO-RUTAS.md) — commit de última actualización: `22359503903861c8db0a8599dd0c87d148b88890`.
- [Matriz de procedencia y coherencia](MATRIZ-PROCEDENCIA-COHERENCIA.md) — última actualización: `583730fcd9571b9bb32f17f4972406ec9b3d911f`.
- [Divergencias materiales](DIVERGENCIAS-MATERIALES.md) — última actualización: `cba941d823ee6f61b54f77a185b5ac9574d8e22a`.
- [Mapa de estados documentales](MAPA-ESTADOS-DOCUMENTALES.md) — commit: `ea047cfe78a13641803172a4b8a74ffca5c9396b`.
- [Síntesis trazable](SINTESIS-TRAZABLE.md) — commit: `2078f5353de112b96b875db3e052c3d0397a06eb`.

## Divergencias de mayor materialidad

1. Retiro de Runtime por RESET-CORE-002 vs ADR/índices/experimentos con estado accepted o probado preliminarmente.
2. Molde universal marcado obsoleto vs operating-model y catálogo que lo nombran canónico.
3. Lente retirado vs sección operativa aún incluida en SOFTLY.md.
4. Protocolo de consola obligatorio en el núcleo vs activación declarada pendiente.
5. Registro de taxonomía 1.1.0 con active-standby vs reset de tres identidades.
6. Schema de handoff no requiere task_id, pese a la tarea como unidad canónica.
7. RESET-CORE-002 aparece incluido en archive/v1.0-legacy como material inactivo.
8. SOFTLY.md v2.0.0 todavía contiene un bloque que describe Softly 1.1 como versión puente.
9. KAT-SOFTLY-RUNTIME-001 permanece ready pese al cierre administrativo de tareas Runtime en RESET-CORE-002.
10. logs/threads/README.md conserva obligaciones universales de cierre/incidencia que el molde actualizado declara obsoletas.

## Límites y continuación

- Snapshot fijado: commit `315e06712d28e74455e5d366e11086a90866248e`.
- Árbol: 261 entradas, 216 blobs, 201 Markdown, 14 JSON/JSONL y 1 .gitattributes.
- No se modificaron fuentes examinadas, decisiones de gobierno ni SOFTLY.md.
- El diagnóstico inicial de bloqueo de árbol fue corregido: la API recursiva sí funcionó.
- Continuar la lectura de las rutas metadata-only, seguir referencias pertinentes y actualizar los análisis. No declarar tarea completa hasta satisfacer cobertura exigida o documentar un límite de ejecución real, concreto y reproducible.
- Aceptación final: gAto.
