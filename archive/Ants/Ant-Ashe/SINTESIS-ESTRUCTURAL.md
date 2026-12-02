---
id: "a3552eb0-a339-440d-a8c3-e6dc0f7efa69"
type: deliverable
status: delivered_pending_acceptance
owner: Ant-Ashe
task_id: "8cf41047-a837-47c9-8225-c04182e6e8fd"
snapshot: "315e06712d28e74455e5d366e11086a90866248e"
updated_at: 2026-12-02
---

# Síntesis estructural integral de Softly — Ant-Ashe

## 1. Resultado principal

El repositorio `gatoscientist/Softly` es una superficie documental y de coordinación gobernada, no una implementación autónoma que se ejecute por la mera presencia de sus artefactos. Su estructura separa:

- **Núcleo normativo:** `SOFTLY.md`, que establece identidad, misión, autoridad, límites y principios.
- **Continuidad operativa:** `CHECKPOINT.md`, que destila decisiones, estado vigente y orientación temporal; no reemplaza la norma.
- **Navegación:** `README.md` y los índices de área; facilitan el acceso, pero no acreditan la vigencia de sus referencias.
- **Gobernanza:** órdenes, dictámenes, cambios e incidentes; contienen precedencia, autorización, protección y trazabilidad.
- **Formalismo:** contratos, schemas y plantillas; describen estructuras y ciclos sin probar por sí mismos validación automática o enforcement.
- **Agentes:** catálogos, perfiles y moldes; una definición documental no significa identidad desplegada, permiso, herramienta conectada o competencia demostrada.
- **Investigación y evidencia:** fuentes, notas, revisiones, síntesis, observaciones, experimentos y logs; su contenido tiene madurez y fuerza probatoria diferentes.
- **Coordinación persistente:** tareas, decisiones, respuestas y entregables; GitHub conserva el estado documental, pero no despierta sesiones ni ejecuta dependencias.
- **Preservación:** archivo y registros históricos; conservan procedencia sin autoridad automática sobre el estado vigente.

La tarea y sus entregables son mecanismos de coordinación documental y trazabilidad. No deben confundirse con un workflow engine, scheduler o runtime.

## 2. Línea base y cobertura

- Repositorio: `gatoscientist/Softly`.
- Snapshot fijo: `315e06712d28e74455e5d366e11086a90866248e`.
- Git Trees API recursiva: `truncated=false`.
- 261 entradas: 216 archivos y 45 directorios.
- Tipos: 201 Markdown, 10 JSON, 4 JSONL y un `.gitattributes`; no hay binarios.
- Inventario: `INVENTARIO-ESTRUCTURAL.md`, con ruta, tipo, bytes, blob SHA y estado por archivo.
- La tabla diferencia lectura directa y analítica, lectura parcial por segmentos y exclusión histórica/bajo demanda. No hay archivos de tipo no textual en el árbol.
- Los cuatro JSONL se inspeccionaron completamente: 29 líneas JSON, 29 válidas.
- La exclusión de hilos antiguos responde a `logs/threads/README.md` y no equivale a leer todas las transcripciones. Los snapshots de archivo se revisaron selectivamente conforme a `archive/README.md`; dos checkpoints extensos se leyeron por segmentos y no se declaran lectura íntegra.
- Cuatro referencias de protocolos/resultados en `experiments/` no tienen blob en el snapshot y dieron 404 al comprobarse en main. No se les atribuye contenido.

## 3. Modelo estructural y relaciones

El mapa y el grafo completos se encuentran en `MAPA-ESTRUCTURAL.md` y `RELACIONES-DEPENDENCIAS.md`.

```mermaid
flowchart TD
  N["SOFTLY.md · norma"] --> G["docs/governance · autoridad"]
  N --> A["docs/architecture · modelos"]
  N --> K["contracts + schemas · formalismo"]
  CP["CHECKPOINT.md · continuidad"] --> T["tasks · trabajo declarado"]
  R["README.md · navegación"] --> N
  R --> CP
  T --> O["outputs · entregables"]
  T --> L["logs · trazabilidad"]
  A --> TC["task-centric coordination"]
  TC --> TS["schemas/task.schema.json"]
  K --> P["agents · perfiles y moldes"]
  RE["research · conocimiento"] --> OB["observations · señales"]
  RE --> SYN["syntheses / reviews / sources"]
  EX["experiments + evaluations"] --> GAP["4 destinos enlazados ausentes"]
  AR["archive · historia"] -. consulta bajo demanda .-> N
```

El grafo contiene relaciones de distinta naturaleza: normativa, contractual, navegación, procedencia, dependencia y sustitución temporal. Por ello no es un DAG simple: la precedencia documental debe considerar la fecha y autoridad de cada fuente.

## 4. Precedencia y estado normativo

La interpretación aplicada en esta cartografía es:

1. `SOFTLY.md` constituye el núcleo normativo; su edición está protegida por `CORE-PROTECTION-001.md` y requiere mandato de gAto.
2. `RESET-CORE-2026-002.md` v1.2.0 y sus adendas gobiernan su ámbito; el dictamen de Dirección precisa su aplicación.
3. `CHECKPOINT.md` registra la continuidad más reciente y corrige estados heredados cuando lo establece explícitamente.
4. Los registros de cambios/incidentes explican qué se modificó y por qué; no reemplazan al núcleo.
5. Contratos y schemas formalizan estructuras subordinadas; propuestas y documentos de investigación no se vuelven norma por su ubicación.
6. Archive y logs preservan historia y se consultan conforme a sus índices.

El RESET fija exactamente tres identidades operativas (Softly, Katarina y Audeline); Zoe tiene una asignación temporal de supervisión que no cuenta como cuarta identidad. El modelo de registro v2 fue ratificado por el dictamen de Dirección; la nota en `schemas/README.md` que aún lo llama provisional/NO-GO está desactualizada. Runtime está excluido por las adendas 12.1/12.2. El cierre administrativo de tickets asociados no representa aceptación técnica de resultados antiguos.

El Lente funcional de perspectivas fue retirado el 1 de diciembre. El perfil se conserva como historia; la línea residual «Estado actual: Activa» dentro de su sección 10 contradice su encabezado y el cambio que registra el retiro. La decisión posterior y el checkpoint rigen; no se corrigió la fuente.

## 5. Hallazgos materiales de coherencia

### A. Divergencias de instrucciones y navegación

- **Molde universal:** el archivo de molde se autodeclara OBSOLETO, fuera de la ruta operativa y sin autoridad. En cambio, índices y documentos como `agents/README.md`, `agents/templates/README.md`, `docs/operating-model.md` y dos documentos de arquitectura aún lo presentan como canónico o rector. Es la inconsistencia de navegación de mayor impacto: una ruta secundaria puede resucitar instrucciones retiradas.
- **Protocolo de consola:** `SOFTLY.md`, el checkpoint y el registro de cambio 26-11 confirman su incorporación. El frontmatter/cuerpo del propio protocolo y los índices de `docs/` y `agents/` siguen diciendo que está pendiente.
- **Lente retirado:** el perfil contiene simultáneamente una declaración inicial de inactividad y, en su sección 10, una declaración de actividad. El cambio del 1 de diciembre y el checkpoint confirman el retiro.
- **Registro v2:** dictamen y RESET lo ratifican como canónico, mientras `schemas/README.md` conserva una nota anterior de provisionalidad/NO-GO.
- **Índice de plantillas:** `agents/templates/README.md` repite la referencia a handoff y duplica la descripción del molde.

### B. Diferencias de contrato sin correspondencia declarada

`contracts/tarea.md` formaliza el ciclo documental con estados como `accepted`, `delivered`, `accepted_by_requester` y `returned`. `schemas/task.schema.json` define el estado compacto de coordinación (`proposed`, `ready`, `in_progress`, `blocked`, `done`, `cancelled`). La arquitectura task-centric trata la tarea como unidad de coordinación, pero no proporciona una tabla de correspondencia entre ambos vocabularios. Es una interfaz semántica no especificada, no una incompatibilidad demostrada.

### C. Integridad de navegación experimental

Los índices de `experiments/protocols/` y `experiments/results/` apuntan a cuatro rutas ausentes en el snapshot y no recuperables desde main (404). Se documentan como referencias rotas, no como evidencia de que los documentos fueron borrados, ni como autorización para reactivar Runtime.

### D. Documentación declarativa vs comportamiento

Los schemas no acreditan un validador automático. Los perfiles no acreditan despliegue. Los handoffs no acreditan recepción ni activación. Los commits no acreditan que una sesión se haya despertado. No se ejecutaron runtime, CI ni pruebas funcionales en este encargo.

## 6. Lectura de áreas

- **Raíz y continuidad:** norma, checkpoint e índices principales leídos; distinción de funciones confirmada.
- **Gobernanza y seguridad:** CORE protection, RESET, dictamen, cambios e incidentes clave leídos; no se reescribió ni intervino ningún origen.
- **Arquitectura:** modelo de agente individual, definición/brief/asignación/sesión, task-centric y dimensiones de coordinación leídos. La pregunta sobre coordinación sistémica frente a orquestación permanece abierta.
- **Conocimiento:** modelos conceptual y de datos leídos como propuestas; siete familias conceptuales y campos de procedencia son diseños, no infraestructura.
- **Contratos y schemas:** plantillas y contratos leídos; JSON schemas revisados. Su existencia no prueba validación ejecutable.
- **Agentes:** perfiles, catálogo y plantillas clave leídos. La madurez documental se separa de ejecución real.
- **Research:** índices, notas, deliberaciones y síntesis leídos o parcialmente leídos como indica el inventario. Sus recomendaciones no equivalen a decisión de gAto.
- **Observaciones y logs:** registros de observación y cuatro JSONL inspeccionados; los 29 eventos JSONL son historia del periodo 13–17 nov, no evidencia de ejecución viva el 2 dic.
- **Tareas y respuestas:** las ocho tareas del árbol y siete respuestas se revisaron. `ready` no prueba recepción/ejecución; `delivered` no prueba aceptación. Las tareas de Runtime siguen subordinadas a su exclusión normativa.
- **Experimentos y evaluaciones:** subcarpetas con READMEs, sin datasets/runs/casos sustantivos presentes en el snapshot; cuatro referencias ausentes.
- **Archive y threads:** índices leídos; archivos históricos representativos inspeccionados; los restantes siguen política de consulta bajo demanda.

## 7. Criterios y límites de lectura

Cada archivo del snapshot está inventariado con blob SHA y estado individual en `INVENTARIO-ESTRUCTURAL.md`. Los documentos extensos que solo se consultaron por segmentos se marcan como lectura parcial. Hilos y snapshots que sus guías excluyen de la carga rutinaria se identifican como consulta bajo demanda. Las rutas que aún aparezcan como «inventariado; lectura/análisis pendiente» son cobertura física sí, lectura no; no se cuentan como analizadas.

No hay archivo binario en el árbol, por lo que no se requirió extracción alternativa. Los documentos externos enlazados (por ejemplo, en repositorios Cytryna, ESS-Lab u otros) no se consideran leídos ni validados por esta tarea.

No se inspeccionaron ramas/PR externos en vivo, reglas de protección de todos los repositorios, permisos runtime, procesos locales, código desplegado ni ejecución CI. No se declara auditoría operacional ni seguridad certificada.

## 8. Pista retrospectiva sobre la interrupción del trabajo

**Hechos documentados:** el TASK-CHECKPOINT registra que a las 04:28 el trabajo fue iniciado, se comunicó un informe intermedio y la ejecución se detuvo; gAto tuvo que indicar «Trabaja!!» para que se retomara. TASK2 registra el mismo antecedente y ordena no convertir reportes intermedios ni checkpoints en motivos de detención. No existe registro interno de la causa.

**Inferencia limitada:** la secuencia muestra una separación entre el mandato persistente de continuidad y la conducta registrada al cerrar aquella interacción. El informe intermedio no satisfacía los criterios de TASK.md y no era un bloqueo.

**Hipótesis no verificable:** no se puede atribuir el corte a una causa cognitiva, política, herramienta, presupuesto o mecanismo interno del modelo con la evidencia disponible. Tampoco se debe afirmar introspección o una explicación interna no registrada.

**Tratamiento en este trabajo:** tras leer TASK2, la tarea se reanudó en la misma definición, se volvió a consultar el árbol fijado, se leyó el conjunto de fuentes de arquitectura/gobernanza/contratos/investigación indicado en el inventario y se actualizaron los entregables existentes. Esta descripción se limita a las acciones observables y commits de GitHub.

## 9. Entregables de esta definición

- `INVENTARIO-ESTRUCTURAL.md`: árbol, bytes, tipo, SHA y lectura directa/parcial/exclusión por ruta.
- `MAPA-ESTRUCTURAL.md`: mapa lógico, capas, divergencias y cobertura.
- `RELACIONES-DEPENDENCIAS.md`: grafo, jerarquía, procedencia y sustituciones.
- `FICHAS-DE-AREAS.md`: fichas por área, responsabilidades, relaciones, hallazgos y límites.
- `SINTESIS-ESTRUCTURAL.md`: esta síntesis integrada.

**Estado de esta síntesis:** entregada a gAto para aceptación; no se declara aceptación en nombre de gAto.
