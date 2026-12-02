---
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
snapshot: 315e06712d28e74455e5d366e11086a90866248e
status: draft_analytical_deliverable
---
# Mapa de estados documentales

El estado de un documento no se infiere por su presencia, commit, nombre o referencia en un índice. El inventario completo por ruta, tipo, tamaño y SHA está en [INVENTARIO-RUTAS.md](INVENTARIO-RUTAS.md).

## Estados de gobernanza/continuidad

| Artefacto | Estado observado en snapshot | Función / cautela |
|---|---|---|
| SOFTLY.md | v2.0.0, active | Norma central. Contiene divergencias internas con checkpoint y decisiones recientes. |
| CHECKPOINT.md | v2.0.0, continuidad activa | Continuidad activa; consolida retiro aceptado del antiguo Lente, molde universal ratificado en producción, UUID implementado, consola incorporada y estados de tareas corregidos. |
| docs/governance/CORE-PROTECTION-001.md | v1.0.1, vigente/fundamental | Reserva cambios de núcleo exclusivamente a gAto; limita el poder de escritura de Briar. |
| docs/governance/RESET-CORE-2026-001.md | Orden histórica emitida | Reemplazada operativamente por RESET-CORE-002; preserva procedencia. |
| docs/governance/RESET-CORE-2026-002.md | v1.2.0 emitida; reset consolidado parcialmente | Orden coordinada con adendas de Runtime; los criterios globales no se deben declarar cumplidos sin evidencia por repositorio. |
| docs/console-operation-protocol.md | protocolo incorporado en el núcleo; frontmatter auxiliar conserva pending | `SOFTLY.md` y alineación posterior de gAto | La norma activa es obligatoria; el frontmatter/índice quedó desactualizado. |
| docs/changes/2026-12-01-retiro-lente-perspectivas.md | retiro implementado y aceptado con observaciones | tarea 934f...; checkpoint 1.8 y alineación de gAto | El antiguo Lente de Softly está retirado; no confundirlo con lentes propios de otras identidades ni con menciones históricas. |
| Ants/Ant-Briar/TASK.md | ready en el snapshot, mandato actualizado | Ordena recorrido completo, Git Trees API, análisis y entregables; no requiere detenerse por checkpoints. |
| Ants/Ant-Briar/TASK-CHECKPOINT.md | previo: blocked por acceso | Desactualizado frente a TASK.md; árbol recursivo ahora se verificó y el checkpoint se actualiza. |

## Estados de tareas y decisiones relevantes

| Artefacto | Estado documental | Interpretación |
|---|---|---|
| tasks/TASK-000.md | delivered; aceptación de gAto pendiente | Entrega no equivale a aceptación. |
| tasks/TASK-2026-003.md | ready | Deliberación de Handles, dependencias ESS-Lab; no iniciada por el estado alone. |
| tasks/934f859d-7223-4138-a28f-402affecbe51.md | delivered | Retiro del antiguo Lente implementado y aceptación confirmada posteriormente por gAto; el estado `delivered` conserva el estado de la tarea, no la aceptación final. |
| decisions/ADR-0003... | accepted, histórico de Mini 0.2 | Su estado local requiere nota de supersesión/retiro conforme reset 002; no activar Runtime. |
| research/coordination/2026-11-16-decision... | dirección adoptada para investigación/diseño | No autoriza piloto, migración ni implementación. |
| schemas/jsonl-event-schema-proposal.md | congelada, no normativa | No se presume validador ni enforcement. |
| schemas/identity-capability-registry-v2.json | referencia de trabajo no canónica; PR #8 NO-GO según índice | No reemplaza registry oficial por inferencia. |
| schemas/agent-taxonomy-registry.json | registry 1.1.0 | Entrada histórica/legacy; estados active-standby no implican sesión y no reflejan el reset final. |

| `tasks/KAT-SOFTLY-RUNTIME-001.md` | `ready` heredado | RESET-CORE-002, adendas 12.1–12.2, cierra administrativamente la vía Runtime; no ejecutar por el status local. |
| `tasks/TASK-LAB-2026-001.md` | `in_progress` | Continuidad heredada; el checkpoint 1.8 dice que el laboratorio no se presume operativo por su diseño. |
| `tasks/TASK-2026-003.md` | `ready` | Deliberación Handles que depende del gAto/Katarina; el estado no prueba notificación ni inicio. |
| `tasks/ZOE-SGR-SYNC-ENG-001.md` | `returned` | Propuesta duplicada; la ruta efectiva es ZOE-SIGRID-SYNC-001 en otro repo. |
| `tasks/LINA-SOFTLY-001.md` | `proposed` | Invitación de Lina, no asignación técnica. |
| `tasks/SOF-AUTH-001.md` | `ready` | Depende de relato del gAto; no prueba que exista o se haya entregado una respuesta. |

## Clases y categorías del árbol

- Norma y gobernanza: SOFTLY.md, docs/governance/, contracts/, schemas/ (algunos esquemas declarativos, no enforcement).
- Continuidad: raíz CHECKPOINT.md, checkpoints de agentes/tareas y checkpoints de experimentos; son síntesis y curso de trabajo, no prueba de ejecución.
- Tareas: tasks/ y Ants/*/TASK.md; los estados deben leerse junto a aceptación, dependencia y evidencia.
- Investigación: research/, docs/architecture/, docs/changes/; muchas fuentes declaran propuesta, exploratoria o no normativa.
- Experimentos/evaluación: experiments/ y evaluations/; los índices dicen que algunos subárboles solo tienen README de preparación, sin casos, planes o runs registrados.
- Registros: logs/*.jsonl y Markdown; capturan hechos declarados, pero no son ledger inmutable ni garantizan verificación externa.
- Archivo: archive/, .old.md, perfil del lens retirado; preservación no implica autoridad.
- Paquetes/perfiles: agents/; diseñado/propuesto no equivale a desplegado ni a runtime activo.
- Formatos no Markdown: 10 JSON, 4 JSONL y un `.gitattributes` fueron leídos directamente.

## Mapa de cobertura

- Árbol: 261 entradas verificadas, completo (truncated=false).
- Blobs: 216; 201 Markdown; 14 JSON/JSONL; 1 .gitattributes.
- Lectura de contenido: 216/216 blobs leídos directamente desde el snapshot fijado: 201 Markdown, 10 JSON, 4 JSONL y `.gitattributes`.
- Las 45 marcas `M` restantes corresponden a entradas `tree` (directorios) y no a archivos. La cobertura de contenido queda completa a nivel de blob; esto no certifica validación técnica, experimentos reproducibles, ejecución runtime ni aceptación de gAto.


## Estado adicional de tarea

| Artefacto | Estado documental | Interpretación |
|---|---|---|
| tasks/KAT-SOFTLY-RUNTIME-001.md | ready | Su estado local `ready` está superado por el cierre administrativo de RESET-CORE-002 adendas 12.1–12.2; no reactivar ni ejecutar por el estado local. |

| logs/threads/README.md | sección de capacidades universales | Conserva texto universal heredado de cierre/incidencia; interpretarlo según la versión y el alcance del modelo, no como un principio transversal aplicable automáticamente. |
