---
id: "MAPA-ESTRUCTURAL-ANT-ASHE"
type: deliverable
status: draft
owner: Ant-Ashe
task_id: "8cf41047-a837-47c9-8225-c04182e6e8fd"
snapshot: "315e06712d28e74455e5d366e11086a90866248e"
updated_at: 2026-12-02
---
# Mapa estructural de Softly — Ant-Ashe

## 1. Línea base y alcance

- Repositorio: `gatoscientist/Softly`.
- Ref analizado: `315e06712d28e74455e5d366e11086a90866248e`.
- Árbol recursivo: 261 entradas; 216 archivos; 45 directorios; `truncated=false`.
- Extensiones: 201 Markdown, 10 JSON, 4 JSONL y 1 `.gitattributes`.
- La cartografía es estructural/documental. No inspecciona ejecución externa, CI, permisos en todos los repositorios, ni ramas/PR en vivo.

## 2. Mapa lógico

```mermaid
flowchart TD
  ROOT["Raíz del repositorio"] --> N["SOFTLY.md · autoridad y norma"]
  ROOT --> C["CHECKPOINT.md · memoria de continuidad"]
  ROOT --> R["README.md · navegación"]
  R --> N
  R --> C
  N --> G["docs/governance · autoridad, precedencia y límites"]
  N --> A["docs/architecture · modelo y coordinación"]
  A --> T["Tarea como unidad canónica"]
  T --> CT["contracts/tarea.md"]
  T --> JS["schemas/task.schema.json"]
  N --> K["contracts · clases de artefactos"]
  N --> AG["agents · perfiles y definiciones"]
  N --> RE["research · conocimiento e hipótesis"]
  RE --> OB["observations · señales observadas"]
  RE --> SY["syntheses / reviews / sources"]
  T --> EV["logs · eventos y trazabilidad"]
  T --> DEL["entregables y respuestas"]
  ROOT --> EX["experiments / evaluations"]
  ROOT --> AR["archive · historia inactiva"]
  ROOT --> ANT["Ants · agentes de trabajo"]
```

## 3. Capas estructurales

| Capa | Función | Artefactos principales | Autoridad/limitación |
|---|---|---|---|
| Dirección y núcleo | Define propósito, autoridad, identidad, arquitectura y límites | `SOFTLY.md`, protección de núcleo | `SOFTLY.md` protegido; solo gAto puede autorizar su modificación |
| Continuidad | Destila estado útil, decisiones y siguiente acción | `CHECKPOINT.md` | Memoria de continuidad, no norma paralela ni bitácora |
| Navegación | Orienta hacia entradas y áreas | `README.md`, índices por carpeta | Enlaces no prueban vigencia ni existencia de destino |
| Gobierno | Ordena precedencia, identidades, delegaciones, cierres | `docs/governance/*`, incidentes y cambios | RESET-CORE-2026-002 v1.2.0 y adendas 12.1/12.2 como autoridad del reset |
| Arquitectura | Describe planos, coordinación, agentes, modos y conocimiento | `docs/architecture/*`, operating model | Documentos descriptivos/propuestas no prueban ejecución |
| Formalismo | Define contratos, esquemas, estados y formas de artefacto | `contracts/*`, `schemas/*`, `templates/*` | Estructura declarativa sin enforcement automático |
| Agentes | Define perfiles, moldes y transferencia | `agents/*`, `Ants/*` | Perfil/documento no despliega identidad ni concede permisos |
| Evidencia e investigación | Conserva fuentes, observaciones, hipótesis, síntesis | `research/*`, `observations/*` | Interpretación separada de evidencia y decisión |
| Coordinación persistente | Mantiene tareas, eventos, respuestas, decisiones y entregas | `tasks/*`, `logs/*`, `responses/*`, `decisions/*` | GitHub es superficie documental; no despierta sesiones |
| Evaluación y experimentación | Prepara y registra casos/datasets/protocolos/resultados | `experiments/*`, `evaluations/*` | En snapshot solo README; cuatro referencias Runtime sin destino |
| Preservación | Mantiene snapshots y fuentes retiradas | `archive/*` | Historia inactiva; no reactivar por presencia |
| Ejecución | Plano lógico del trabajo y producción de resultados | No hay motor Runtime normativo | Exclusión total de Runtime; plano no equivale a subsistema desplegado |

## 4. Dependencias y relaciones principales

1. `README.md` → `SOFTLY.md` y `CHECKPOINT.md`: navegación hacia norma y continuidad.
2. `SOFTLY.md` → contratos, gobernanza y arquitectura: establece límites para interpretar artefactos subordinados.
3. `docs/architecture/task-centric-coordination.md` → `schemas/task.schema.json`: referencia la tarea como estructura coordinativa.
4. `contracts/README.md` → paquete, tarea, entregable y checkpoint: catálogo de clases físicas operativas.
5. `contracts/tarea.md` y `schemas/task.schema.json` → dos ciclos relacionados, pero no mapeados explícitamente: documento/aceptación humana vs estado de coordinación.
6. `docs/governance/RESET-CORE-2026-002.md` → `schemas/identity-capability-registry-v2.json`: gobernanza de tres identidades y no herencia.
7. `docs/governance/CORE-PROTECTION-001.md` → `SOFTLY.md`: reserva de modificación del núcleo; los hallazgos de cartografía deben vivir fuera.
8. `docs/changes/2026-12-01-retiro-lente-perspectivas.md` → perfil histórico y guía de dominios: deja sin vigencia el mecanismo antiguo y preserva las competencias integradas.
9. `CHECKPOINT.md` → estados actuales de tareas/artefactos y precedencia sobre registros históricos de continuidad.
10. `archive/README.md` → snapshots de checkpoint y resultados antiguos: consulta histórica, no carga operativa.
11. `logs/README.md` → archivo de hilos bajo demanda: no exige lectura masiva de todas las transcripciones.
12. `experiments/protocols/README.md` y `experiments/results/README.md` → cuatro rutas de archivos ausentes (dos protocolos y dos resultados Runtime Mini).

## 5. Referencias de autoridad y temporalidad

La estructura no es un DAG simple de archivos porque algunas relaciones son de precedencia temporal y no de inclusión. La jerarquía útil observada es:

- `SOFTLY.md`: núcleo normativo actual, con protección expresa.
- `docs/governance/RESET-CORE-2026-002.md` v1.2.0 + adendas 12.1/12.2: orden vigente en el alcance del reset, con sustituciones explícitas.
- `CHECKPOINT.md`: continuidad y certezas utilizables; incorpora correcciones actuales del gAto.
- Registros de cambios/incidentes: explican secuencia, evidencia y restauraciones; no son norma sustituta.
- Contratos/schemas: formalizan modelos subordinados, no modifican por sí solos el alcance normativo.
- Propuestas/handoffs/research: conocimiento, propuesta o memoria, no autoridad automática.
- Archive/logs: preservación, consulta bajo demanda y procedencia.

### Sustituciones/estados temporales importantes

- RESET-CORE-2026-002 1.2.0 reemplaza/subordina RESET-CORE-2026-001 en lo que declara expresamente; la versión inicial sigue siendo antecedente.
- Adendas 12.1/12.2 excluyen Runtime totalmente; procesos dependientes quedan cerrados administrativamente, no aceptados técnicamente.
- El checkpoint actual retira el antiguo Lente de Perspectivas; perfiles y menciones quedan históricos/inactivos.
- La norma incorpora el protocolo de consola; ciertos documentos secundarios siguen diciendo “pendiente”.
- El checkpoint actual marca el molde universal obsoleto/fuera de ruta, aunque algunos documentos de operación/índices siguen llamándolo canónico.
- Handoffs de 13–22 de noviembre reflejan cortes de ese momento; no deben tratarse como pendientes vivos si el checkpoint posterior los rectifica.

## 6. Divergencias materiales y referencias defectuosas

| ID | Divergencia | Evidencia contrastada | Efecto estructural |
|---|---|---|---|
| D-01 | Molde universal: obsoleto vs canónico | `CHECKPOINT.md` vs `agents/templates/README.md`, `docs/operating-model.md`, `docs/architecture/operational-modes-and-autocoordination.md` | Riesgo de instrucción contradictoria a agentes |
| D-02 | Protocolo consola: incorporado vs pendiente | `SOFTLY.md` y `CHECKPOINT.md` vs `docs/console-operation-protocol.md`, `docs/README.md`, `agents/README.md` | Metadatos/explicación secundaria obsoletos |
| D-03 | Estados de tarea sin mapping | `contracts/tarea.md` vs `schemas/task.schema.json` | Ambigüedad entre ciclo de entrega y coordinación |
| D-04 | Cuatro links a protocolos/resultados inexistentes | README de experimentos vs tree y 404 | Navegación rota; no restaurar Runtime |
| D-05 | Modelo de taxonomía viejo frente al registro v2 | `schemas/agent-taxonomy-registry.json` vs `schemas/identity-capability-registry-v2.json` y RESET | Dos modelos conviven; el v1 no debe actuar como catálogo actual |
| D-06 | Perfil Lente retiene contenido operativo antiguo dentro del cuerpo | encabezado inactivo y registro 01-12 vs contenido histórico anterior | Puede confundir si se omite frontmatter; mantener interpretación histórica |
| D-07 | Estados históricos de tareas Runtime siguen declarados `ready` | tareas vs adenda RESET 12.1/12.2 | La autoridad de reset domina; no hay Runtime activo |
| D-08 | Archivo CHECKPOINT 1.8 y molde oficial | bloque archivado 02-12 vs CHECKPOINT.md vigente | Precedencia temporal/conflicto archivado; no reactivar molde por snapshot viejo |
| D-09 | Estado editorial “bridge-to-2.0” junto a versión 2.0.0 | SOFTLY frontmatter y sección editorial; cambio 26-11 | Nota editorial conservada deliberadamente, no corregir desde esta tarea |
| D-10 | Referencias duplicadas al molde en índice de templates | `agents/templates/README.md` | Redundancia y ambigüedad de navegación |

Las D-01 y D-02 son inconsistencias de vigencia potencialmente operativas. D-03 es una brecha de correspondencia semántica, no incompatibilidad demostrada. D-04 es ausencia verificable de destino. D-05/D-07/D-08/D-09 deben tratarse con precedencia y contexto, no con borrado histórico.

## 7. Estado de áreas por cobertura

- Normativa y continuidad: leídas directamente.
- Gobernanza y seguridad: fuentes y registros clave leídos; algunas propuestas congeladas.
- Arquitectura y coordinación: modelos y protocolos principales leídos.
- Contratos/schemas: cuatro contratos y schemas principales leídos; schemas adicionales inventariados y clasificados.
- Agentes y moldes: perfiles activos/históricos clave y plantillas leídas.
- Research: README, fuentes, notas, coordinación, revisiones, síntesis y registro experimental leídos.
- Observations: cinco registros y plantilla leídos.
- Logs: README, mantenimiento/reset y JSONL leídos; hilos individuales en archivo bajo demanda.
- Tareas/respuestas/decisiones: tareas presentes, respuestas e índice/template ADR leídos.
- Experimentos/evaluaciones: índices leídos; no hay subartefactos sustantivos presentes en las subáreas; cuatro enlaces ausentes verificados.
- Archive: README, snapshots clave y muestras históricas leídas; no todo hilo histórico leído por la regla de consulta bajo demanda.
- Ants: instrucciones de Ashe y Briar, tareas y checkpoints leídos.

## 8. Integridad de navegación

Se verificó la existencia de las cuatro rutas ausentes individualmente:
- `experiments/protocols/EXP-20261114-001-runtime-mini-enforcement.md`
- `experiments/protocols/EXP-20261114-002-runtime-mini-0.2-isolation-ledger.md`
- `experiments/results/RES-20261114-001-runtime-mini-katarina.md`
- `experiments/results/RES-20261114-002-runtime-mini-0.2-katarina.md`

No son blobs del snapshot fijado y no se recuperan desde main (404). El contenido de esos documentos no se infiere a partir de sus nombres o de referencias de archive.

## 9. Fuera de alcance y límites

- No se modificó ningún archivo fuente fuera de `Ants/Ant-Ashe/`.
- No se modificó `SOFTLY.md), contratos, schemas, estados de tareas ni gobernanza.
- No se ejecutó Runtime, scripts, código de producto, CI ni workflows.
- No se inspeccionaron ZIP externos ni archivos adjuntos en otros repositorios.
- No se verificó el estado presente de branches/PR de otros repositorios; los logs RESET son cortes históricos.
- No se leyó cada hilo histórico individual, por política explícita de consulta bajo demanda.


## 10. Rectificaciones de precedencia verificadas en la lectura TASK2

### 10.1 Registro de identidades v2

La relación entre RESET y el registro v2 queda confirmada: \`docs/governance/DICTAMEN-DIRECCION-DESTRABE-RESET-CORE-2026-002-2026-11-16.md\`, punto 1, ratifica el modelo v2 como canónico sujeto a verificación independiente; RESET-CORE-2026-002 lo usa como modelo final de tres identidades. La nota de \`schemas/README.md\` que lo llama no canónico y NO-GO conserva un estado anterior y no prevalece sobre la ratificación. El registro 1.0.0 permanece histórico, no un catálogo paralelo vigente.

### 10.2 Retiro del Lente

\`agents/profiles/softly-perspective-lens.md\` abre con estado retirado/inactivo a 2026-12-01 y una advertencia explícita de que no prescribe ni convoca. Sin embargo, la sección 10 del mismo archivo conserva la frase «Estado actual: Activa». Es una contradicción interna residual. \`docs/changes/2026-12-01-retiro-lente-perspectivas.md\` y el checkpoint vigente corroboran el retiro. La cartografía adopta la decisión más reciente y registra la línea contradictoria, sin corregir la fuente.

### 10.3 Molde universal

El cuerpo de \`agents/templates/agent-generation-mold.md\` se declara expresamente OBSOLETO, fuera de la ruta operativa y sin autoridad. Aun así, \`agents/templates/README.md\`, \`agents/README.md\`, \`docs/operating-model.md\`, \`docs/architecture/operational-modes-and-autocoordination.md\` y \`docs/architecture/taxonomy-and-mold-validation.md\` continúan describiéndolo como canónico/rector. El checkpoint actual lo mantiene fuera de la ruta. Esta es una divergencia de referencias cruzadas de alto impacto potencial porque puede reactivar instrucciones retiradas a través de índices o documentos subordinados.

### 10.4 Protocolo de consola

El núcleo \`SOFTLY.md\`, el checkpoint actual y \`docs/changes/2026-11-26-checkpoint-continuity.md\` afirman que la referencia normativa al protocolo fue incorporada. El frontmatter/cuerpo de \`docs/console-operation-protocol.md\`, \`docs/README.md\` y \`agents/README.md\` conservan una nota previa de activación pendiente. La divergencia es de estado documental; no autoriza a eliminar el procedimiento ni a cambiar el núcleo.

### 10.5 Estados de tarea

\`contracts/tarea.md\` describe el ciclo documental (incluye \`accepted\`, \`delivered\`, \`accepted_by_requester\`, \`returned\`); \`schemas/task.schema.json\` describe el ciclo compacto de coordinación (\`proposed\`, \`ready\`, \`in_progress\`, \`blocked\`, \`done\`, \`cancelled\`). No se encontró una tabla explícita de correspondencia. La evidencia no permite afirmar incompatibilidad lógica: pueden ser dos máquinas de estado relacionadas para fines distintos, pero la interfaz entre ambas no está definida.

## 11. Cobertura por clase de fuente

La cobertura se expresa con precisión en \`INVENTARIO-ESTRUCTURAL.md\`: lectura directa/analítica, lectura parcial por segmentos y exclusión justificada bajo demanda para archivos históricos. Los cuatro JSONL se inspeccionaron completos (29/29 líneas válidas). Los hilos antiguos se dejan bajo demanda conforme a \`logs/threads/README.md\`; el archivo histórico se consulta selectivamente conforme a \`archive/README.md\`. No se afirma lectura de cada transcripción antigua ni de todos los grandes snapshots íntegros.

## 12. Integridad de enlaces

Se verificaron cuatro destinos inexistentes enlazados desde los índices experimentales (dos protocolos y dos resultados Runtime Mini). Los cuatro no existen en el árbol del snapshot y las recuperaciones por la rama actual devolvieron 404. No se reconstruye su contenido a partir de los nombres. Se distinguen de los snapshots de resultados históricos que sí están preservados bajo \`archive/\`.

## 13. Límite temporal y de ejecución

La cartografía refleja exclusivamente el commit fijado. No consulta el HEAD para sustituirlo, no inspecciona repositorios externos, no prueba permisos efectivos, no ejecuta código/Runtime/CI ni valida automáticamente schemas. Los documentos declarativos se consideran contratos o procedimientos, no prueba de enforcement.
