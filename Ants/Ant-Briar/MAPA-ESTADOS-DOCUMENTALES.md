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
| CHECKPOINT.md | v2.0.0, continuidad activa | Síntesis actual; incluye retiro de lente y molde obsoleto, y protocolo console pendiente. |
| docs/governance/CORE-PROTECTION-001.md | v1.0.1, vigente/fundamental | Reserva cambios de núcleo exclusivamente a gAto; limita el poder de escritura de Briar. |
| docs/governance/RESET-CORE-2026-001.md | Orden histórica emitida | Reemplazada operativamente por RESET-CORE-002; preserva procedencia. |
| docs/governance/RESET-CORE-2026-002.md | v1.2.0 emitida; reset consolidado parcialmente | Orden coordinada con adendas de Runtime; los criterios globales no se deben declarar cumplidos sin evidencia por repositorio. |
| docs/console-operation-protocol.md | proposed_pending_core_reference | Contradice el carácter obligatorio ya expresado en SOFTLY.md; decisión de gAto pendiente. |
| docs/changes/2026-12-01-retiro-lente-perspectivas.md | cambio/decisión de retiro | La fuente normativa conserva una sección operativa residual. |
| Ants/Ant-Briar/TASK.md | ready en el snapshot, mandato actualizado | Ordena recorrido completo, Git Trees API, análisis y entregables; no requiere detenerse por checkpoints. |
| Ants/Ant-Briar/TASK-CHECKPOINT.md | previo: blocked por acceso | Desactualizado frente a TASK.md; árbol recursivo ahora se verificó y el checkpoint se actualiza. |

## Estados de tareas y decisiones relevantes

| Artefacto | Estado documental | Interpretación |
|---|---|---|
| tasks/TASK-000.md | delivered; aceptación de gAto pendiente | Entrega no equivale a aceptación. |
| tasks/TASK-2026-003.md | ready | Deliberación de Handles, dependencias ESS-Lab; no iniciada por el estado alone. |
| tasks/934f859d-7223-4138-a28f-402affecbe51.md | delivered | Retiro de lente, decisión ya reflejada en checkpoint; revisar enlaces residuales. |
| decisions/ADR-0003... | accepted, histórico de Mini 0.2 | Su estado local requiere nota de supersesión/retiro conforme reset 002; no activar Runtime. |
| research/coordination/2026-11-16-decision... | dirección adoptada para investigación/diseño | No autoriza piloto, migración ni implementación. |
| schemas/jsonl-event-schema-proposal.md | congelada, no normativa | Sin aprobación ni validador declarado. |
| schemas/identity-capability-registry-v2.json | referencia de trabajo no canónica; PR #8 NO-GO según índice | No reemplaza registry oficial por inferencia. |
| schemas/agent-taxonomy-registry.json | registry 1.1.0 | Entrada histórica/legacy; estados active-standby no implican sesión y no reflejan el reset final. |

## Clases y categorías del árbol

- Norma y gobernanza: SOFTLY.md, docs/governance/, contracts/, schemas/ (algunos esquemas declarativos, no enforcement).
- Continuidad: raíz CHECKPOINT.md, checkpoints de agentes/tareas y checkpoints de experimentos; son síntesis y curso de trabajo, no prueba de ejecución.
- Tareas: tasks/ y Ants/*/TASK.md; los estados deben leerse junto a aceptación, dependencia y evidencia.
- Investigación: research/, docs/architecture/, docs/changes/; muchas fuentes declaran propuesta, exploratoria o no normativa.
- Experimentos/evaluación: experiments/ y evaluations/; los índices dicen que algunos subárboles solo tienen README de preparación, sin casos, planes o runs registrados.
- Registros: logs/*.jsonl y Markdown; capturan hechos declarados, pero no son ledger inmutable ni garantizan verificación externa.
- Archivo: archive/, .old.md, perfil del lens retirado; preservación no implica autoridad.
- Paquetes/perfiles: agents/; diseñado/propuesto no equivale a desplegado ni a runtime activo.
- Formatos no Markdown: 14 JSON/JSONL y un .gitattributes fueron inventariados; su lectura semántica fue selectiva.

## Mapa de cobertura

- Árbol: 261 entradas verificadas, completo (truncated=false).
- Blobs: 216; 201 Markdown; 14 JSON/JSONL; 1 .gitattributes.
- Lectura de contenido: selectiva, con foco en fuentes normativas, contratos, reset, checkpoints, schemas, índices y artefactos de investigación seleccionados.
- Lectura exhaustiva de todos los 201 Markdown y 14 JSON/JSONL: no completada. Las rutas restantes están individualizadas como metadata-only en inventario. Por tanto, este mapa es trazable pero no acredita aceptación de cobertura semántica completa.


## Estado adicional de tarea

| Artefacto | Estado documental | Interpretación |
|---|---|---|
| tasks/KAT-SOFTLY-RUNTIME-001.md | ready | Contradice el cierre administrativo inmediato de RESET-CORE-002 adendas 12.1–12.2; no reactivar ni ejecutar por inferencia. |

| logs/threads/README.md | sección de capacidades universales | Regla histórica aún presentada como obligación para agentes nuevos/migrados; molde actual la declara obsoleta. |
