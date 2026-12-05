---
id: SELENE-CANON-001
document_type: proposal
title: Propuesta de estructura canónica de arranque Softly
version: 1.0.0
status: proposed
author: Selene
authority: gAto
task: TASK-001-CANONICO
source_report: Ants/Sarina/REPORT-CARTOGRAFIA-001.md
target: SOFTLYb.md
---

# PROPOSAL-CANON-001 — Estructura canónica de arranque

## 1. Resultado

Propongo una **estructura de arranque pequeña, explícita y por capas**, que distingue fuentes constitutivas, continuidad, contexto de tarea y memoria consultable.

La cartografía de Sarina cubrió 253/253 archivos en el snapshot de `main`: 111 activos, 11 duplicados exactos, 7 obsoletos, 0 basura confirmada y 124 históricos. La clasificación es estructural y no equivale a una revisión semántica completa de cada archivo. No autoriza borrados automáticos.

## 2. Canon de lectura cotidiana

### Capa A — Núcleo obligatorio de arranque

Estos cuatro archivos forman el paquete mínimo que define a Softly y permite recuperar su estado vigente:

1. `SOFTLY.md` — identidad, autoridad, límites, arquitectura y fuentes normativas.
2. `SOFTLYb.md` — principios de trabajo, evolución, autonomía y colaboración.
3. `Softly-BOOT.md` — secuencia de inicialización y comprobaciones requeridas.
4. `Softly-Checkpoint.md` — estado vigente, responsabilidades y foco actual.

**Regla:** leerlos en el orden prescrito por `Softly-BOOT.md`; este documento no reemplaza ni abrevia ese protocolo.

### Capa B — Contexto de ejecución de la tarea

Cargar únicamente cuando la tarea lo requiera:

- El archivo de tarea asignada, con mandato, responsable, estado y criterio de término.
- El paquete/perfil del agente que ejecuta, si no está ya disponible en el contexto.
- Los documentos y contratos citados como entradas o dependencias por la tarea.
- Los últimos tres commits de `main`, según el protocolo de arranque.

No incorporar todos los perfiles, tareas, logs o entregables al arranque por defecto.

### Capa C — Fuentes normativas externas

Consultar ESS-Atlas según `Softly-BOOT.md`: README/índice y los principios pertinentes, incluidos Apertura Ontológica de ESS, Principio Rector del gAto y Escritura Reactiva. El resultado de esta consulta aporta fundamento, pero no altera la autoridad ni habilita acciones por inferencia.

## 3. Canon de consulta, no de carga automática

Los siguientes espacios deben mantenerse disponibles, pero **no formar parte de la lectura automática de cada arranque**:

- `contracts/`: consultar el contrato de la clase de artefacto que se vaya a producir.
- `agents/`: consultar el perfil o molde específico cuando se cree, invoque o revise un agente.
- `tasks/`: consultar la tarea activa y sus dependencias; no cargar el repositorio completo de tareas.
- `docs/`, `schemas/`, `decisions/`: consultar por referencia, requisito o cambio que se esté trabajando.
- `research/`, `observations/`, `evaluations/`, `experiments/`: memoria de investigación y evidencia; recuperar por necesidad concreta.
- `logs/`, `responses/` y `archive/`: trazabilidad, antecedentes y preservación; no son estado vigente por defecto.

La organización física actual puede conservarse. El canon de arranque es una **política de lectura**, no una exigencia de crear nuevos directorios ni de mover documentos.

## 4. Propuesta de texto para incorporar a SOFTLYb.md

Agregar la siguiente sección, sin modificar otras fuentes:

> ## Estructura canónica de arranque
>
> El arranque cotidiano de Softly se apoya en cuatro fuentes: `SOFTLY.md` (identidad y gobernanza), `SOFTLYb.md` (principios de trabajo y evolución), `Softly-BOOT.md` (protocolo de inicialización) y `Softly-Checkpoint.md` (estado vigente).
>
> Estas fuentes se leen en el orden y con las comprobaciones definidos por `Softly-BOOT.md`. La tarea asignada y sus dependencias se incorporan como contexto específico, no como parte de una carga indiscriminada.
>
> ESS-Atlas se consulta conforme al protocolo de arranque. Los contratos, perfiles, esquemas, decisiones, documentación técnica, investigación, observaciones, evaluaciones, experimentos y registros se recuperan bajo demanda o cuando una tarea los declara como entrada.
>
> `archive/`, los checkpoints históricos y los artefactos expresamente retirados conservan valor genealógico o de trazabilidad, pero no constituyen instrucciones vigentes ni se cargan automáticamente.
>
> Esta estructura define qué leer y cuándo; no ordena eliminar, mover ni renombrar archivos. La conservación documental es compatible con un arranque liviano.

## 5. Archivar, retirar y conservar

### Mantener como fuentes activas

- Los cuatro archivos de la Capa A.
- README principal como índice de navegación, no como fuente normativa superior.
- Las tareas, contratos, perfiles y documentos que tengan uso vigente, cada uno en su ámbito.

### Marcar como retirados, sin borrar

Sarina identificó siete documentos obsoletos fuera del archivo histórico:

- `agents/profiles/softly-perspective-lens.md`
- `agents/templates/agent-generation-mold.v0.1.old.md`
- `docs/architecture/ESS.old.md`
- `docs/architecture/agent-model-v0.1.md`
- `docs/architecture/general-agent-model-principles-v0.1.md`
- `docs/architecture/knowledge-data-model-v0.1.md`
- `tasks/KAT-SOFTLY-RUNTIME-001.md`

Propuesta: conservarlos, pero asegurar que los índices vigentes los etiqueten como retirados/legado y que ninguna ruta de arranque los presente como requisito. En particular, la tarea Runtime contradice la exclusión expresa de Runtime en `SOFTLY.md`; no debe ejecutarse ni resucitarse por referencias históricas.

### Duplicados exactos

Los 11 casos con SHA idéntico se encuentran entre materiales de `Ants/` y `archive/Ants/`, incluidos aliases de perfiles y documentos de Briar. No recomiendo eliminarlos en esta tarea: el reporte señala que varios son snapshots o alias con intención histórica. Una futura consolidación requeriría decidir qué ruta es canónica, verificar enlaces y preservar trazabilidad.

### Basura

No se identificó basura con certeza (0). No crear una categoría de limpieza especulativa basada solo en antigüedad, nombre o tamaño.

## 6. Límites y criterio de aceptación

- La propuesta no modifica `SOFTLY.md`, el protocolo de BOOT ni el checkpoint.
- No elimina, mueve ni renombra archivos.
- La estructura canónica queda aprobable si el gAto acepta la sección propuesta para `SOFTLYb.md`.
- La cartografía es un mapa estructural completo del snapshot, no validación semántica exhaustiva de cada archivo; cualquier acción posterior debe revisar dependencias y referencias concretas.

**Recomendación de Selene:** adoptar la Capa A como canon de lectura cotidiana y mantener el resto como contexto recuperable por demanda. Menos carga inicial, sin sacrificar memoria ni convertir la limpieza en demolición documental.
