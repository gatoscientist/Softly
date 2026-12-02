---
id: "FICHAS-DE-AREAS-ANT-ASHE"
type: deliverable
status: delivered_pending_acceptance
owner: Ant-Ashe
task_id: "8cf41047-a837-47c9-8225-c04182e6e8fd"
snapshot: "315e06712d28e74455e5d366e11086a90866248e"
updated_at: 2026-12-02
---
# Fichas de áreas — cartografía estructural Softly

**Corte:** árbol recursivo completo del commit `315e06712d28e74455e5d366e11086a90866248e` (261 entradas; 216 archivos; 45 directorios; `truncated=false`).
**Alcance:** análisis documental estructural. No es auditoría de ejecución, permisos externos, ramas actuales ni aceptación por Dirección.

## 1. Núcleo normativo, orientación y memoria

**Rutas:** `SOFTLY.md`, `CHECKPOINT.md`, `README.md`, `docs/README.md`.
**Rol:** el núcleo define identidad, autoridad, límites y arquitectura; README orienta; checkpoint destila certezas y continuidad útil. El archivo conserva historia pero no despierta sesiones.
**Dependencia:** los documentos subordinados deben interpretarse bajo la norma y su autoridad vigente; checkpoints son memoria operativa compacta, no fuente normativa paralela.
**Hallazgo:** los documentos de entrada están bien diferenciados conceptualmente, pero varios índices/documentos subordinados arrastran estados obsoletos frente al núcleo/checkpoint de diciembre.
**Límite:** no se modifica `SOFTLY.md`, especialmente por la protección explícita de `CORE-PROTECTION-001.md`.

## 2. Gobernanza, precedencia y autorización

**Rutas:** `docs/governance/*`, `docs/changes/*`, `docs/incidents/*`, `docs/security/*`.
**Rol:** gobernanza establece autoridad, límites, protección del núcleo, identidad directiva, resets y delegación. Los cambios e incidentes conservan historial de modificación y restauración.
**Precedencia constatada:** `RESET-CORE-2026-002.md` versión 1.2.0 es la orden vigente en su ámbito; rectifica/sustituye elementos de RESET-001. Sus adendas 12.1/12.2 excluyen Runtime totalmente y cierran administrativamente dependencias que lo requieran. El dictamen de Dirección aclara que cierre administrativo no significa aceptación técnica.
**Identidades:** tres operativas declaradas (Softly, Katarina, Audeline); Zoe es supervisión temporal y no cuarta identidad. Los catálogos históricos no pueden reactivar identidades.
**Protección:** solo gAto puede ordenar cambios al núcleo; los hallazgos se documentan fuera de él. Las incidencias de 29-11 y 02-12 describen cambios no autorizados ya restaurados, no instrucciones activas.
**Brecha:** el glosario y otros índices retienen vocabulario del reset, pero su propio estado histórico/propuesto impide atribuirles autoridad actual.

## 3. Arquitectura y coordinación

**Rutas:** `docs/architecture/*`, `docs/operating-model.md`, `docs/knowledge-domains.md`, `docs/console-operation-protocol.md`.
**Rol:** especifican modelo de agente individual, coordinación centrada en tareas, modos de trabajo, conocimiento y protocolo de consola.
**Núcleo conceptual:** tres planos lógicos (definición, coordinación, ejecución); tarea como unidad canónica; tres dimensiones de coordinación (propia, pares, orquestación) y coordinación sistémica transversal. Los planos no implican servicios ejecutables.
**Modelo de agente:** definición, brief, asignación y sesión son entidades diferentes. El modelo individual especializado de Inose es una abstracción posterior a su construcción/estudio; no fue el molde que creó Inose.
**Límites:** propuestas de arquitectura/conocimiento no demuestran implementación. No existe Runtime en la arquitectura normativa ni debe usarse como alternativa.
**Divergencia:** `operating-model.md` y `operational-modes-and-autocoordination.md` todavía describen el molde universal como canónico y obligatorio, pese a que el checkpoint vigente lo marca obsoleto. `docs/console-operation-protocol.md` aún dice que la incorporación al núcleo está pendiente, aunque `SOFTLY.md` y `CHECKPOINT.md` confirman que está incorporado.

## 4. Contratos, schemas y modelos de datos

**Rutas:** `contracts/*`, `schemas/*`, `decisions/*`, `templates/*`.
**Rol:** contratos y plantillas describen la forma de paquetes, tareas, entregables y checkpoints; schemas formalizan campos y enumeraciones; propuestas congeladas registran líneas de diseño sin activarlas.
**Distinción:** schema válido no prueba enforcement semántico ni ejecución. `schemas/operating-mode-state.example.json` es ejemplo declarativo; `schemas/jsonl-event-schema-proposal.md` y `research/identifier-registry-proposal.md` están congelados/no normativos.
**Brecha de estados:** `contracts/tarea.md` formaliza ciclo de vida documental y aceptación humana; `schemas/task.schema.json` modela estados compactos de coordinación. No es incompatibilidad probada, pero falta una tabla que relacione, por ejemplo, `delivered/accepted_by_requester/returned` con `done` u otros estados.
**Catálogo:** `schemas/agent-taxonomy-registry.json` conserva taxonomía histórica; `schemas/identity-capability-registry-v2.json` refleja el modelo v2 de tres identidades y capacidades sin herencia automática. Se debe consultar registro y fuente de autoridad, no inferir vigencia por nombre del archivo.

## 5. Identidades, perfiles y plantillas de agente

**Rutas:** `agents/profiles/*`, `agents/templates/*`, `agents/README.md`.
**Rol:** índices, perfiles, briefs, moldes y handoffs describen definiciones y artefactos de agentes.
**Estado actual:** el perfil de Lente de Perspectivas está preservado como historia inactiva desde el retiro del 01-12. Los dominios disciplinares se integran en una sola identidad; no son personajes, agentes ni turnos.
**Inconsistencias:** `agents/templates/README.md` mantiene duplicidad de referencia al molde. Más grave, presenta como vigente el molde universal mientras el checkpoint actual lo declara obsoleto/fuera de ruta operativa.
**Precaución:** un perfil o paquete documental no activa una identidad, no concede permiso y no demuestra capacidad. Las plantillas de handoff son auxiliares históricos según la arquitectura 1.1 y no crean por sí mismas recepción o sesión.

## 6. Investigación, fuentes y síntesis

**Rutas:** `research/*`, `docs/research-method.md`.
**Rol:** preserva bibliografía, fuentes, notas, deliberaciones de coordinación, revisiones y síntesis de investigaciones anteriores.
**Naturaleza:** los documentos contienen información mixta: hechos según fuentes, opiniones, inferencias, hipótesis y propuestas. Las síntesis son derivados, no sustituyen fuentes primarias.
**Hallazgos:** la investigación de integración Cytryna produce requisitos candidatos (permisos efectivos, aislamiento, procedencia, integración de entregables), no especificación aprobada. La propuesta de registro de identificadores está congelada. La investigación de coordinación conserva pregunta sistémica abierta como antecedente de diseño, no decisión de ampliar las tres dimensiones.
**Límite:** presencia de investigación no implica investigación activa ni tarea en curso. Marco ESS queda archivada según el checkpoint actual y no debe reabrirse por la sola presencia de material en `research/`.

## 7. Observaciones y evidencia de comportamiento

**Rutas:** `observations/*`.
**Rol:** registra fenómenos, fricciones e incidentes observados en interacciones, y su plantilla exige distinguir observación de hipótesis.
**Hallazgo:** algunas observaciones describen capacidad aparente o modificaciones de contexto, pero deben leerse dentro de su contexto de captura; no prueban por sí mismas ejecución persistente, causa interna ni capacidad reproducible.
**Dependencia:** la observación puede alimentar investigación, pero no sustituye experimento ni decisión.

## 8. Logs, eventos y trazabilidad

**Rutas:** `logs/*`, incluidos JSONL, mantenimiento, reset, derivados e hilos.
**Rol:** registra eventos estructurados, mantenimientos, incidentes, cierres y memoria histórica.
**Cobertura:** cuatro archivos JSONL fueron parseados línea a línea (29 registros válidos). Logs de mantenimiento y reset se leyeron directamente; incluyen cortes de 14–16 de noviembre, ramas/PR y situaciones previas a cambios posteriores.
**Límite temporal:** esos recuentos y estados son evidencia histórica de aquellos cortes, no estado actual de ramas o PR.
**Hilos:** `logs/README.md` y los documentos de archivo dicen consultar hilos bajo demanda y no cargarlos indiscriminadamente. Se leyeron tres hilos representativos y el hilo de construcción inicial de Audelin; los demás permanecen inventariados como archivo consultable.

## 9. Tareas, respuestas y decisiones

**Rutas:** `tasks/*`, `responses/*`, `decisions/*`.
**Rol:** tareas expresan mandatos y estado; respuestas registran intercambios; ADR registra decisiones y trade-offs.
**Hallazgos:** tareas de Runtime/KAT-006 quedan cerradas administrativamente donde dependen de Runtime; esto no equivale a aceptación técnica. El ticket Runtime con status `ready` no prevalece sobre RESET 12.1/12.2. ZOE-SGR-SYNC-ENG-001 consta como devuelta por duplicidad. SOF-AUTH-001 espera información explícita de gAto. La tarea del Lente se completó documentalmente y su aceptación se aclaró posteriormente; no permanece pendiente por el estado textual histórico anterior.
**Respuestas:** las respuestas son evidencia de comunicación/cierre conversacional, no decisiones normativas sin autoridad explícita.

## 10. Experimentación y evaluación

**Rutas:** `experiments/*`, `evaluations/*`.
**Rol:** preparación de casos, protocolos, resultados, datasets, planes y runs.
**Estado:** las subáreas contienen README de preparación, no ejecuciones/datasets sustantivos en el snapshot. Los README de protocols/results enlazan cuatro archivos de Runtime Mini que no existen en el árbol y devuelven 404 al consultar main. Se registran como referencias rotas/ausentes.
**Límite normativo:** las referencias Runtime son históricas y sus procesos dependientes están cerrados administrativamente; no se recrean como parte de esta cartografía.

## 11. Archivo histórico

**Rutas:** `archive/*`.
**Rol:** preservar snapshots normativos, checkpoints anteriores, resultados y hilos históricos sin gobernar operación vigente.
**Hallazgos:** `archive/README.md` identifica los snapshots, y `archive/v1.0-legacy/README.md` declara la superficie inactiva. El checkpoint histórico 1.1 de 24-11 contiene ideas/propuestas que no autorizan implementación actual; el 1.8 completo conserva continuidad anterior al checkpoint 2.0.0 y contiene estados contradictorios que deben resolverse por precedencia del registro vigente, no por lectura aislada.
**Criterio:** preservación histórica no preserva autoridad.

## 12. Agentes Ant y continuidad de esta tarea

**Rutas:** `Ants/*`.
**Rol:** carpeta de coordinación de agentes Ant. Briar tiene mandato equivalente para cartografía integral y checkpoint histórico que reportó limitación de tree API en su corte. Ashe obtuvo posteriormente el árbol completo y no hereda esa limitación.
**Estado:** tarea Ashe permanece activa hasta entregar inventario, mapa, fichas, dependencias y síntesis trazable. Este documento pertenece a la entrega, no a la norma global.

## 13. Estado de navegación

- Árbol: completo y no truncado.
- Archivos: 216 inventariados; las marcas de lectura individuales constan en `INVENTARIO-ESTRUCTURAL.md`.
- Cuatro enlaces experimentales ausentes confirmados.
- Referencias históricas y enlaces externos no se tratan como evidencia consultada automáticamente.
- Los hilos históricos no leídos individualmente se excluyen de la carga rutinaria por regla expresa del repositorio, no por suposición de contenido.

## 14. Límites de este entregable

No se ejecutaron códigos, workflows, Runtime, scripts ni pruebas funcionales. No se consultaron ramas ni PR de otros repositorios en tiempo real. No se modificaron normas, tareas ni registros fuente. Las conclusiones se limitan al árbol snapshot y la lectura documental descrita.


## 15. Reconciliación de referencias y vigencia

### Catálogo de identidades
El registro `identity-capability-registry-v2.json` está ratificado como canónico por el dictamen de Dirección y RESET-CORE-2026-002. La nota NO-GO/provisional de `schemas/README.md` está desactualizada. El registro de taxonomías 1.0.0 se conserva como antecedente; no se utiliza para introducir identidades adicionales al límite de tres.

### Perfil histórico del Lente
El perfil del Lente abre como retirado/inactivo desde 2026-12-01 y prohíbe usarlo como instrucción. No obstante, la sección 10 mantiene un estado «Activa». Esta contradicción interna debe resolverse en una futura reconciliación autorizada. No se confunde con el estado efectivo: el retiro está corroborado por el registro de cambio y el checkpoint posterior.

### Molde de agentes
`agents/templates/agent-generation-mold.md` se declara obsoleto y sin autoridad. La plantilla v0.1 vieja es snapshot histórico. Sin embargo, los índices y documentos `agents/README.md`, `agents/templates/README.md`, `docs/operating-model.md`, `docs/architecture/operational-modes-and-autocoordination.md` y `docs/architecture/taxonomy-and-mold-validation.md` lo siguen presentando como canónico. La incoherencia tiene impacto directo en la navegación y en la posibilidad de recuperar por error procedimientos que fueron retirados.

### Protocolo de consola
El protocolo está incorporado al núcleo según `SOFTLY.md`, checkpoint y registro de cambio 2026-11-26. El propio documento y sus índices mantienen el estado pendiente. Es una deuda de consistencia referencial, no una autorización para cambiar el núcleo.

### Contratos de tarea
La plantilla Markdown documenta aceptación y devolución; el schema compacta coordinación. Ambos tienen vocabularios diferentes y no ofrecen un mapeo. Debe mantenerse como interfaz por especificar, sin declararla error técnico mientras no se demuestre que pretendan validar el mismo ciclo.

### Investigación y experimentación
La investigación reúne documentos de diferentes fechas y madurez, incluyendo propuestas v0.1, síntesis y registros de discusión. La presencia en research no convierte una propuesta en contrato. Experiments/Evaluations contienen solamente índices/README en las subáreas; cuatro referencias Runtime enlazadas están ausentes. Runtime está excluido por autoridad posterior, de modo que no se restauran estos artefactos dentro del alcance.
