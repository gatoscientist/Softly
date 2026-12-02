---
id: "6d4c9e3f-9267-4188-8621-87a9c7daa57e"
type: deliverable
status: draft
owner: Ant-Ashe
task_id: "8cf41047-a837-47c9-8225-c04182e6e8fd"
created_under: "Cartografía estructural integral de Softly"
---
# Relaciones y dependencias estructurales — Ant-Ashe

**Snapshot base:** `315e06712d28e74455e5d366e11086a90866248e`  
**Estado:** mapa de relaciones parcial; no representa todavía el grafo completo de 216 archivos.

## Criterio de lectura
Se distinguen referencias explícitas leídas, dependencias contractuales descritas por documentos y relaciones inferidas de organización. Una referencia en un índice acredita navegación declarada, no que el destino esté implementado ni validado. No se infiere ejecución automática a partir de enlaces o commits.

## Relaciones verificadas

| Origen | Relación | Destino | Tipo / significado |
|---|---|---|---|
| `README.md` | enlaza | `SOFTLY.md` | fuente normativa |
| `README.md` | enlaza | `CHECKPOINT.md` | continuidad operativa |
| `SOFTLY.md` | define/enumera | `contracts/` | cuatro clases físicas: paquete, tarea, entregable, checkpoint |
| `contracts/README.md` | indexa | `paquete.md`, `tarea.md`, `entregable.md`, `checkpoint.md` | plantillas canónicas |
| `docs/architecture/task-centric-coordination.md` | remite | `schemas/task.schema.json` | estructura de tarea |
| `docs/architecture/task-centric-coordination.md` | remite | `schemas/handoff.schema.json`, `agents/templates/handoff.md` | contrato y plantilla de handoff |
| `contracts/tarea.md` | expresa | mandato, entradas, dependencias, aceptación, evidencia, estado | ciclo documental de tarea |
| `schemas/task.schema.json` | valida estructuralmente | campos de tarea, owner, estado, dimension, dependencias, aceptación | schema declarativo; no ejecutor |
| `agents/README.md` | indexa | perfiles, plantillas, taxonomías y modelo portable | catálogo documental |
| `agents/README.md` | remite | `docs/architecture/agent-model-v0.1.md` | separación definición/brief/asignación/sesión |
| `docs/architecture/agent-individual-specialization-model.md` | cita genealogía externa | `ESS-Lab/Papper/L1/Operadora/GENESIS-METODOLOGICA-INose.md` | referencia externa al repositorio Softly |
| `docs/research-method.md` | orienta registro | `research/sources/`, síntesis, experimentos | trazabilidad metodológica |
| `research/README.md` | organiza | sources, notes, syntheses, coordination | flujo de investigación documental |
| `logs/README.md` | indexa | JSONL, hilos, derivados, mantenimiento | trazabilidad histórica, no checkpoint |
| `observations/README.md` | prescribe | contexto, conducta, resultado, evidencia, repetibilidad, hipótesis separadas | observación no equivale automáticamente a incidencia |
| `evaluations/README.md` | define evaluación | datasets, plans, runs | evaluación por dimensiones y evidencia |
| `experiments/README.md` | define diseño/resultado | protocols, cases, results | hipótesis falsable y reproducción |

## Relaciones de autoridad y flujo
- gAto conserva autoridad sobre propósito, prioridades y cambios normativos.
- Softly mantiene coherencia y coordinación dentro de su mandato.
- El owner responde por su tarea y entregable.
- Un checkpoint apunta a continuidad y acción siguiente; no sustituye la tarea ni actúa como disparador.
- GitHub conserva señales documentales y trazabilidad; la persistencia no inicia una sesión ni ejecuta dependencias.

## Preguntas de consistencia para completar
1. Comparar estados enumerados en `contracts/tarea.md` con `schemas/task.schema.json` y documentos de estado relacionados. La diferencia ya observada requiere determinar si se trata de vocabularios distintos o divergencia contractual.
2. Contrastar todos los enlaces locales de índices con destinos del snapshot, separando links rotos, destinos externos y referencias históricas.
3. Leer los perfiles y schemas restantes para completar relación catálogo → definición → taxonomía → estado de madurez.
4. Examinar la superficie de logs/JSONL y sus schemas, sin tratar un registro declarativo como ejecución validada.
5. Completar las relaciones entre decisiones, tareas, investigaciones, experimentos y entregables con evidencia de cada referencia.

## Límite
Las relaciones aquí registradas derivan de documentos efectivamente consultados. No se declara cobertura completa del árbol, lectura de todos los destinos ni validación automática de enlaces.

## Dependencias y divergencias adicionales verificadas
- `docs/architecture/agent-model-v0.1.md` define la relación lógica Agent Definition → Project Brief → Project Assignment → Work Session; permisos y memoria quedan contextualizados en asignación, no heredados automáticamente.
- `schemas/agent-definition.schema.json` formaliza la definición portable y fija madurez documental predeterminada `Diseñado`; no activa runtime.
- `schemas/agent-taxonomy.schema.json` y el registro v1/v2 conectan perfil, taxonomía, competencias declaradas, disponibilidad y evidencia. La migración v2 distingue identidades operativas y paquetes sin autoridad.
- `docs/governance/CORE-PROTECTION-001.md` restringe cualquier modificación de `SOFTLY.md` a orden explícita de gAto y manos de gAto/Katarina como ejecutora; la investigación de discrepancias se deriva a artefactos externos.
- `docs/architecture/operational-modes-and-autocoordination.md`, `agents/templates/README.md` y `docs/console-operation-protocol.md` presentan estados que no están alineados con `SOFTLY.md` y `CHECKPOINT.md`: molde universal aún como canónico vs obsoleto; protocolo de consola con activación pendiente vs referencia ya incorporada en norma.
- `docs/changes/2026-12-01-retiro-lente-perspectivas.md` enlaza mandato, cambio, fuentes y commits; sus verificaciones documentales no son evidencia de ejecución de un mecanismo runtime.
- `docs/governance/RESET-CORE-2026-002.md` declara tres identidades operativas, coordinación Softly, ingeniería Katarina y auditoría Audeline; Zoe aparece como asignación temporal, no identidad adicional.
- `docs/governance/CONSOLIDACION-RAMAS-RESET-CORE-002.md` relaciona repositorios, ramas divergidas y PR; declara la clasificación documental completada, pero consolidación física y protección de ramas pendientes.
