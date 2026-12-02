---
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
snapshot: 315e06712d28e74455e5d366e11086a90866248e
status: draft_analytical_deliverable
---
# Matriz de procedencia y coherencia documental

## 1. Método y jerarquía

El snapshot se fija en commit `315e06712d28e74455e5d366e11086a90866248e`. El árbol recursivo fue recuperado y verificado con `truncated=false`, 261 entradas, 216 blobs. La matriz no usa el contenido de `main` posterior como sustituto del snapshot. El inventario path-by-path y los SHA están en [INVENTARIO-RUTAS.md](INVENTARIO-RUTAS.md).

Jerarquía usada para interpretar:
1. Mandatos y decisiones explícitas de gAto, incluidos dictámenes/adendas con precedencia declarada.
2. `SOFTLY.md` como fuente normativa del sistema.
3. `CHECKPOINT.md` como continuidad vigente, no reemplazo de la norma.
4. Contratos y schemas para sus campos/estados específicos.
5. Tareas, entregables, informes y registros: autoridad limitada a su mandato y estado.
6. README/índices: orientación, no prueba suficiente de cobertura o ejecución.
7. Investigación/propuestas: conocimiento no normativo hasta decisión.
8. Archivo/histórico: evidencia, no autoridad activa salvo ratificación.

## 2. Matriz de procedencia

| Afirmación / regla | Fuente primaria | Fuente de continuidad/implementación | Evaluación |
|---|---|---|---|
| gAto conserva autoridad de gobierno | `SOFTLY.md`; `docs/governance/human-director-identity.md` | `CHECKPOINT.md`; CORE-PROTECTION-001 | Coherente en documentos rectores revisados. |
| Tarea es unidad canónica | `SOFTLY.md`; `contracts/tarea.md` | `docs/operating-model.md`; `schemas/task.schema.json` | Alineación conceptual; la implementación documental y los handoffs no siempre reflejan ciclo completo de tarea. |
| Exactamente tres identidades operativas | RESET-CORE-2026-002, secciones 1, 5 y 11 | `CHECKPOINT.md`; `schemas/identity-capability-registry-v2.json` | Regla clara; el registro taxonómico 1.1.0 todavía muestra disponibilidad histórica incompatible. |
| Runtime fuera de norma | RESET-CORE-2026-002, adendas 12.1–12.2; `SOFTLY.md` | ADR-0002/0003, `decisions/README.md`, `logs/decisions.jsonl`, protocolos/resultados de experimentos | Evolución explícita, pero residuos no marcados generan contradicción material de estado. |
| Molde universal oficial en producción | Alineación de gAto en `archive/CHECKPOINT-1.8.0-2026-12-02.full.md` | `agents/templates/agent-generation-mold.md`; índices; `docs/operating-model.md` | Ratificación actual; cabeceras de obsolescencia heredadas requieren reconciliación documental. |
| Antiguo Lente de Perspectivas retirado y aceptado | tarea `934f859d-7223-4138-a28f-402affecbe51.md`; alineación de gAto en checkpoint 1.8 | `docs/changes/2026-12-01-retiro-lente-perspectivas.md`; perfil antiguo histórico | Evolución decidida e implementada; no confundir rastros históricos ni el lente propio de Katarina. |
| Protocolo universal de consola | `SOFTLY.md` y alineación posterior de gAto en checkpoint 1.8 | `docs/console-operation-protocol.md`, `agents/README.md` | Incorporado como obligatorio en el núcleo; índices y estado auxiliar conservan marca pending anterior. |
| Registro de identidad/capacidad | RESET-CORE-002 y propuesta v2 | `schemas/agent-taxonomy-registry.json` 1.1.0 y schema; v2 descrito como no canónico/NO-GO | Versiones con distinta función y madurez; el registro 1.1.0 no está suficientemente marcado como histórico en su ubicación/cabecera. |
| Experimentos y evaluación | `docs/research-method.md`; `experiments/README.md`; `evaluations/README.md` | protocolos/resultados Mini; ADRs | La documentación separa diseño, ejecución y auditoría; resultados reportados no equivalen a validación independiente. |
| GitHub persistente no activa sesiones | `SOFTLY.md`; `contracts/paquete.md`; `docs/architecture/operational-modes-and-autocoordination.md` | tareas/handoffs/checkpoints | Coherente en principio: publicación y ejecución/lectura/aceptación son estados distintos. |

## 3. Coherencia por función

- **Norma y autoridad:** el núcleo, la identidad de gAto y CORE-PROTECTION-001 establecen límites explícitos. Los documentos subordinados no pueden autorizar cambios de `SOFTLY.md`.
- **Continuidad:** CHECKPOINT v2.0 y la alineación archivada 1.8 recogen decisiones posteriores: retiro aceptado del antiguo Lente, ratificación del molde en producción y protocolo de consola incorporado. Las cabeceras de artefactos e índices heredados no siempre reflejan esa alineación.
- **Contratos:** las cuatro clases físicas y el UUID v4 se expresan en `contracts/README.md`; handoff es interfaz, no quinta clase. El schema handoff no obliga `task_id` aunque el texto lo describe como vínculo estable, por lo que la interoperabilidad task-centric no queda estructuralmente asegurada.
- **Investigación:** los informes de coordinación preservan el estado “recomendación/no implementado”, y la decisión de Dirección adopta B como dirección de investigación sin autorizar piloto. Es una distinción documental correcta.
- **Historia:** archivos de archive y documentos .old conservan procedencia. El problema no es preservar historia, sino mantener referencias activas que la presentan como vigente.
- **Registros:** JSONL guarda eventos y decisiones observables; la propuesta de schema está congelada/no normativa. Los registros son trazabilidad documental, no ledger criptográficamente inmutable.

## 4. Lecturas directas de mayor peso

Se leyeron directamente en el snapshot (no solo por referencia): `README.md`, `SOFTLY.md`, `CHECKPOINT.md`, `Ants/README.md`, `Ants/Ant-Briar/AGENT.md`, `TASK.md`, checkpoints de Briar, RESET-CORE-2026-001/002, CORE-PROTECTION-001, dictamen de destrabe, rectificación de handoff, protocolo de consola, comunicación/identidad humana, contratos, docs/operating-model y research-method, arquitectura task-centric y modelo individual especializado, molde y perfil histórico del lente, schemas de taxonomía/handoff/identidad v2, índices de investigación/experimentos/evaluación/logs y registros JSONL, ADR-0003, investigaciones y handoffs seleccionados.

**Cobertura de lectura:** se leyó el contenido de los 216 blobs del snapshot: 201 Markdown, 10 JSON, 4 JSONL y `.gitattributes`. En INVENTARIO, `R` designa contenido recuperado y leído; `M` en las 45 rutas de tipo tree designa directorios, no contenido pendiente. Esta cobertura no equivale a validación experimental, auditoría externa ni aceptación de gAto.

## 5. Síntesis

Softly tiene una base de gobernanza y contratos razonablemente explícita, con buena separación entre autoridad, propuesta, ejecución y evidencia. La principal debilidad observada no es ausencia de reglas, sino **desfase entre estados de artefactos, contratos e índices**: decisiones posteriores conviven con estados locales históricos, especialmente en Runtime, catálogos, tareas y schemas.

La acción de gobierno que corresponde no es que Briar “arregle” las fuentes. La auditoría identifica y documenta; el gAto decide correcciones normativas y los responsables autorizados las ejecutan.
| RESET-CORE-002 como orden vigente | docs/governance/RESET-CORE-2026-002.md, cabecera y precedencia | archive/v1.0-legacy/README.md | Conflicto de clasificación temporal: archivo legacy incluye la orden vigente dentro de materiales inactivos. |
| Versión normativa Softly | SOFTLY.md, cabecera v2.0.0 active | Sección “Estado de puente hacia Softly 2.0”; CHECKPOINT v2.0.0 | Residuo de transición: la norma declara 2.0 activa y aún se describe como 1.1 puente. |

| Cierre administrativo de Runtime | RESET-CORE-002, adendas 12.1–12.2 | tasks/KAT-SOFTLY-RUNTIME-001.md, status ready | Conflicto material de estado: la tarea sigue lista para ejecutar pese al cierre explícito de procesos dependientes. |

| Obligaciones de cierre/incidencia | agents/templates/agent-generation-mold.md, sección de capacidades universales obsoletas | logs/threads/README.md, sección de capacidades universales | Conflicto: índice activo de logs mantiene requisito universal retirado del molde. |


## 6. Contratos estructurales y expresividad

- `schemas/task.schema.json` limita el enum a `proposed`, `ready`, `in_progress`, `blocked`, `done`, `cancelled`; `contracts/tarea.md` usa vocabulario más amplio que incluye `delivered`, `accepted`, `accepted_by_requester` y `returned`. No hay mapeo formal para validar unívocamente entrega y aceptación.
- `schemas/handoff.schema.json` requiere `task_id`, pero `docs/architecture/task-centric-coordination.md` permite omitirlo en handoffs no asociados a tarea registrada. La discrepancia impide serializar esa excepción conceptual.
- `schemas/research-record.schema.json` requiere `url`; el modelo de datos de conocimiento prevé fuentes locales o adjuntas sin URI, representables mediante locator/hash. El schema no expresa ese caso.
- `schemas/operating-mode-state.example.json` enumera `laboratory` y `factory`, mientras la documentación histórica reconoce `design` como modo distinto. Su relación temporal/vigencia no queda resuelta en el propio schema.
- `schemas/identity-capability-registry-v2.json` separa identidades operativas, asignaciones temporales y paquetes de capacidad. Su condición no canónica/NO-GO convive con el registro 1.1.0, que conserva `active-standby`; disponibilidad declarada no implica proceso activo.

## 7. Evidencia reportada y evidencia primaria ausente

Los índices de `experiments/protocols/` y `experiments/results/` enlazan seis artefactos de Runtime Mini, pero esos blobs no aparecen en el árbol fijado: ambos directorios contienen solo sus README. ADR-0003 informa 6/6 casos exitosos para el corte descrito; sin protocolos/resultados originales en este snapshot, la auditoría no puede reproducir ni reexaminar ese dato. Existe `archive/RES-20261114-001.v1.old.md` como informe histórico, pero no sustituye toda la evidencia primaria. Clasificación: resultado históricamente reportado, evidencia primaria incompleta en este snapshot y sin validación independiente de producción.

El experimento 314/Ashe registra uso exploratorio comunicado por gAto, pero no contiene casos, condiciones ni datos brutos para reconstrucción independiente. Se conserva como experiencia reportada con evaluación pendiente, no como éxito probado ni como ausencia de uso.
