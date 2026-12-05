---
document_type: audit-report
title: Auditoría documental y estructural de Softly
version: 1.0.0
status: draft_for_gAto_review
author: Katarina
authority: gAto
audit_snapshot: 0501d8973c81aefb73584f7405e062a7dab83547
audit_date: 2026-12-04
scope: structural_tree_and_focused_semantic_review
---

# Auditoría de Softly — Hallazgos y dictamen

**Estado del artefacto:** borrador para revisión de gAto.  
**Repositorio:** [gatoscientist/Softly](https://github.com/gatoscientist/Softly)  
**Rama examinada:** `main`  
**Snapshot de referencia:** `0501d8973c81aefb73584f7405e062a7dab83547`  
**Árbol Git:** `a4f9f4d25b6f9a1aae6fa4b7ab84425a8c83f373`  
**Resultado:** auditoría estructural completa del árbol en el snapshot y revisión semántica focalizada de fuentes principales, índices, contratos/propuestas y estados de tareas. No se presenta como lectura semántica línea por línea de los 256 blobs del snapshot.

## 1. Dictamen ejecutivo

La transición de Softly a **vacaciones operativas / responsabilidad intelectual y fundacional** está expresada con claridad en `SOFTLY.md` y `Softly-Checkpoint.md`. La estructura canónica mínima quedó definida en `SOFTLYb.md`, y el README principal fue actualizado recientemente para reflejar el paquete documental.

Sin embargo, persisten inconsistencias en índices y estados auxiliares: una nota de simplicidad del README contradice la estructura real y los documentos que el propio README presenta como principales; algunos enlaces documentales apuntan a un checkpoint inexistente; el catálogo de Ants conserva rutas de perfiles que no coinciden con la ubicación actual; y hay una tarea cuyo estado no concuerda con sus entregables.

**Dictamen:** el núcleo de gobernanza está definido; la navegación y la estigmergia documental todavía no reflejan de manera uniforme ese núcleo. Se recomienda corrección puntual, no limpieza masiva ni eliminación de historia.

## 2. Alcance y método

### Incluido
- Resolución de `main` a un commit y árbol concretos.
- Inventario estructural recursivo del árbol, con verificación de `truncated=false`.
- Lectura de fuentes de identidad, estructura canónica, arranque y checkpoint.
- Revisión focalizada de README e índices; referencias cruzadas; estados de tarea, entregable y checkpoint; propuesta canónica; propuesta de gobernanza Git.
- Contraste de los hallazgos de auditoría previa con el estado actual accesible.

### No incluido
- Revisión semántica exhaustiva, línea por línea, de todos los blobs.
- Ejecución de workflows, scripts, runtime o experimentos.
- Inspección de repositorios externos enlazados.
- Confirmación de reglas de protección de rama: la lectura del endpoint de branch protection no estuvo disponible para la integración.
- Aceptación de entregables de Ant-Briar por parte de gAto.

### Inventario del snapshot
En el snapshot `0501d897...` se observó un árbol de **306 entradas: 50 directorios y 256 blobs**, con `truncated=false`. La distribución reportada del inventario fue 241 Markdown, 10 JSON, 4 JSONL y un archivo `.gitattributes`.

Ant-Briar documenta una lectura integral de **216/216 blobs** en el snapshot anterior `315e067...` (261 entradas, 45 directorios, 216 blobs). Ese resultado es válido para su snapshot histórico, pero no debe extrapolarse como lectura semántica completa del snapshot más reciente.

## 3. Hallazgos

### AUD-01 — Nota de simplicidad del README contradice la estructura vigente
**Severidad:** P1 — incoherencia de orientación.

**Evidencia:** `README.md` enumera como entradas principales `SOFTLY.md`, `SOFTLYb.md`, `Softly-BOOT.md`, `Softly-Checkpoint.md` y el checkpoint histórico. Al final, la nota de simplicidad declara que solo `SOFTLY.md`, `Ants/` y `Contracts/` tienen vigencia operativa y que el resto está archivado o eliminado. Esto contradice el propio índice y la existencia/función actual de `SOFTLYb.md`, `Softly-BOOT.md`, `Softly-Checkpoint.md` y la ruta real `contracts/`.

**Impacto:** una lectura rápida puede clasificar documentos vigentes como no operativos y dirigir a una carpeta con capitalización incorrecta.

**Recomendación:** retirar o reescribir la nota para que describa la estructura canónica de lectura, no una afirmación falsa sobre vigencia y archivo.

### AUD-02 — Enlaces de entrada de Ants no corresponden al árbol actual
**Severidad:** P1 — navegación rota / mandato de entrada desactualizado.

**Evidencia:** `Ants/README.md` enlaza `Ants/Ant-Ashe/AGENT.md` y `Ants/Ant-Briar/AGENT.md`. En el árbol revisado, Ant-Ashe está preservada bajo `archive/Ants/Ant-Ashe/`; Ant-Briar mantiene sus artefactos de tarea/entrega bajo `Ants/Ant-Briar/`, pero no el perfil `AGENT.md` señalado. El README tampoco refleja de forma suficiente los espacios actuales de Sarina y Selene.

**Impacto:** el punto de entrada anuncia perfiles y recorridos que no se pueden seguir desde las rutas enlazadas.

**Recomendación:** actualizar el README de Ants a la estructura presente y distinguir agentes activos, recorridos concluidos y material archivado. Verificar cada enlace antes de publicar.

### AUD-03 — Canon de arranque y protocolo de lectura no están expresados como capas compatibles
**Severidad:** P1 — ambigüedad de gobernanza documental.

**Evidencia:**
- `SOFTLYb.md` define tres entradas canónicas mínimas: `SOFTLY.md`, `Ants/` y `contracts/`.
- `Softly-BOOT.md` exige cinco pasos, que incluyen ESS-Atlas, checkpoint y los últimos tres commits.
- `Ants/Selene/PROPOSAL-CANON-001.md` propone cuatro documentos como núcleo de lectura cotidiana y continúa con estado `proposed`.

La implementación conceptual fue materializada parcialmente en `SOFTLYb.md`, pero la propuesta no refleja esa decisión y los documentos mezclan estructura física, canon de lectura y protocolo de inicialización.

**Impacto:** distintas instancias pueden interpretar “arranque canónico” como una lista de archivos físicos o como un protocolo más amplio, con lecturas y expectativas divergentes.

**Recomendación:** separar explícitamente: (a) estructura física mínima; (b) protocolo obligatorio de BOOT; (c) contexto cargado por tarea. Luego actualizar el estado de la propuesta de Selene como aceptada, supersedida o pendiente, según decisión de gAto.

### AUD-04 — Estados incompatibles en la tarea integral de Ant-Briar
**Severidad:** P1 — estigmergia de estado inconsistente.

**Evidencia:**
- `Ants/Ant-Briar/TASK.md`: `status: ready`, recorrido declarado “no ejecutado” y siguiente acción “iniciar”.
- `Ants/Ant-Briar/ENTREGA.md`: `delivered_pending_gAto_acceptance`, afirma recorrido integral completado y artefactos publicados.
- `Ants/Ant-Briar/TASK-CHECKPOINT.md`: `delivered; awaiting explicit gAto acceptance`, documenta cobertura y entregables.

**Impacto:** el estado de la tarea puede hacer que un lector re-inicie trabajo ya entregado o interprete que no existe evidencia de cierre.

**Recomendación:** sincronizar la tarea con la entrega y checkpoint, preservando que la aceptación final corresponde a gAto. No presumir aceptación.

### AUD-05 — Índice de documentación conserva referencias y estados obsoletos
**Severidad:** P2 — mantenimiento de navegación.

**Evidencia:** `docs/README.md` enlaza `../CHECKPOINT.md`, que no existe en la raíz actual; el checkpoint vigente es `Softly-Checkpoint.md` y el histórico está nombrado `CHECKPOINT-HISTORICO-PRE-VACACIONES.md`. Además, indica que la referencia normativa del protocolo de consola en `SOFTLY.md` está pendiente, aunque `SOFTLY.md` contiene una sección explícita que lo establece como protocolo universal.

**Impacto:** enlaces rotos y estado normativo descrito de forma atrasada.

**Recomendación:** reparar el enlace al checkpoint vigente y actualizar la nota de incorporación normativa. Mantener la propuesta Git congelada claramente como no aprobada.

### AUD-06 — Catálogo de agentes conserva una afirmación normativa pendiente
**Severidad:** P2 — referencia auxiliar desfasada.

**Evidencia:** `agents/README.md` afirma que la activación normativa universal del protocolo de consola sigue pendiente de la referencia correspondiente en `SOFTLY.md`. La referencia ya está presente en la fuente normativa consultada.

**Impacto:** la misma regla aparece como vigente y pendiente según el índice leído.

**Recomendación:** corregir la afirmación auxiliar y mantener el enlace al protocolo como orientación, sin atribuir al README autoridad superior a `SOFTLY.md`.

### AUD-07 — Inventarios de snapshots antiguos pueden confundirse con el estado actual
**Severidad:** P2 — riesgo de procedencia.

**Evidencia:** la entrega de Briar fija el snapshot `315e067...` y reporta 261 entradas/216 blobs; la cartografía de Sarina cita un snapshot de 253 archivos. El árbol actual auditado tiene 306 entradas/256 blobs.

**Impacto:** los conteos históricos pueden circular como inventario actual, aunque describen revisiones distintas del repositorio.

**Recomendación:** conservar ambos como evidencia histórica, pero incluir siempre el commit y fecha del snapshot junto a cifras de cobertura. No invalidar el trabajo anterior: delimitar su versión.

### AUD-08 — Controles de gobernanza Git no están acreditados como implementados
**Severidad:** P2 — control no verificado.

**Evidencia:** `docs/security/git-governance-proposal.md` está congelada, no normativa, sin aprobación ni implementación. La lectura del endpoint de branch protection devolvió un error de permisos de integración (403), por lo que no se pudo verificar protección de `main`. Los commits consultados muestran `verification.verified=false` con motivo `unsigned`.

**Impacto:** el documento de propuesta no puede usarse como evidencia de controles activos. La firma no verificada tampoco demuestra por sí sola una alteración maliciosa.

**Recomendación:** mantener el estado de propuesta; solicitar una verificación autorizada de reglas y protección cuando corresponda. Separar “commit sin firma verificada” de “commit no confiable”.

## 4. Matriz resumida

| ID | Severidad | Área | Estado | Acción sugerida |
|---|---|---|---|---|
| AUD-01 | P1 | README raíz | Confirmado | Corregir nota de simplicidad |
| AUD-02 | P1 | Ants entrypoint | Confirmado | Reparar rutas e índice |
| AUD-03 | P1 | Canon/BOOT | Confirmado | Distinguir estructura y protocolo |
| AUD-04 | P1 | Estado Ant-Briar | Confirmado | Sincronizar tarea/entrega/checkpoint |
| AUD-05 | P2 | docs/README | Confirmado | Reparar enlace y nota normativa |
| AUD-06 | P2 | agents/README | Confirmado | Actualizar referencia de consola |
| AUD-07 | P2 | Inventarios | Confirmado | Etiquetar snapshots explícitamente |
| AUD-08 | P2 | Git governance | No verificable en controles | Verificación autorizada |

## 5. Secuencia recomendada de remediación

1. Corregir AUD-01 y AUD-02: README raíz y punto de entrada Ants.
2. Resolver AUD-03: dejar inequívoca la relación entre estructura física, BOOT y contexto de tarea.
3. Sincronizar AUD-04 sin cambiar la aceptación humana pendiente.
4. Corregir AUD-05 y AUD-06 en índices auxiliares.
5. Añadir una convención breve de snapshot a los informes de auditoría (AUD-07).
6. Verificar protección de rama y controles Git con permisos suficientes (AUD-08).

No se recomienda borrar archivos históricos, hacer una limpieza masiva ni modificar fuentes normativas para “resolver” hallazgos de navegación.

## 6. Registro de límites y trazabilidad

- Auditoría estructural del árbol: completa para el snapshot indicado.
- Auditoría semántica: focalizada; no lectura línea por línea de todos los blobs del snapshot actual.
- Ant-Briar: su recorrido de 216 blobs está documentado y entregado para el snapshot anterior; aceptación de gAto no se presume.
- Protección de rama: no verificada por limitación de permisos de la integración.
- Propuestas de gobernanza: se conservan como propuestas; no se interpretan como controles instalados.
- Cambios de repositorio durante la revisión: el snapshot queda fijado en el encabezado para evitar atribuir hallazgos a una revisión posterior.

## 7. Dictamen final

Softly tiene un núcleo de identidad y gobernanza claro, y la transición de responsabilidad operativa está bien representada en sus fuentes rectoras. La deuda remanente no requiere reconstruir el sistema: requiere alinear índices, enlaces y estados con las decisiones ya materializadas.

**Revisión solicitada:** gAto debe revisar este borrador y determinar si los hallazgos y la secuencia de remediación quedan aceptados antes de ejecutar correcciones.
