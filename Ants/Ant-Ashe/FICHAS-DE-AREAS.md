# Fichas de áreas — cartografía Softly (corte inicial)

**Snapshot:** `315e06712d28e74455e5d366e11086a90866248e`  
**Estado:** fichas parciales basadas exclusivamente en archivos enumerados; áreas no incluidas siguen pendientes.

## 1. Núcleo normativo y continuidad
**Fuentes leídas:** `SOFTLY.md`, `README.md`, `CHECKPOINT.md`.
**Función observada:** SOFTLY declara identidad, autoridad, arquitectura y límites; README ofrece navegación; checkpoint concentra estado activo y acciones habilitadas.
**Relación:** README dirige a norma y continuidad. Norma define la tarea como unidad canónica y a GitHub como memoria documental, no como mecanismo que despierte sesiones.
**Hallazgo:** en el cuerpo de SOFTLY existe una nota editorial sobre “Estado de puente hacia Softly 2.0” que reconoce que la etiqueta ya no corresponde cuando la versión declara 2.0.0. Registrar como inconsistencia textual localizada; no corregir fuente protegida.

## 2. Coordinación y contratos
**Fuentes leídas:** `docs/architecture/task-centric-coordination.md`, `contracts/README.md`, `contracts/tarea.md`, `contracts/entregable.md`, `contracts/checkpoint.md`, `schemas/README.md`, `schemas/task.schema.json`.
**Función observada:** tareas como unidad coordinadora; plantilla de tarea articula mandato, entradas, aceptación, estado y cierre; entregable conserva resultado/evidencia/limitaciones; checkpoint es síntesis breve; schemas son declarativos.
**Dependencias:** contrato README indexa cuatro clases; tarea referencia IDs/dependencias; schema define required/status/owner/dimension; coordinación task-centric remite schema y handoff.
**Tensión documental:** la plantilla `contracts/tarea.md` enumera estados `accepted`, `delivered`, `accepted_by_requester` y `returned`, mientras `schemas/task.schema.json` define otro conjunto más reducido (`proposed/ready/in_progress/blocked/done/cancelled`). Esto es una divergencia entre representación operativa y contrato de datos, a verificar contra otros documentos; no se resuelve aquí.

## 3. Catálogo, perfiles y moldes de agentes
**Fuentes leídas:** `agents/README.md`, `agents/profiles/README.md`, `agents/templates/README.md`, `docs/architecture/agent-individual-specialization-model.md`.
**Función observada:** catalogación documental de agentes diseñados/propuestos; estado de madurez depende de evidencia; separar definición maestra, brief, asignación de proyecto y sesión. Presencia de perfil o plantilla no implica agente desplegado.
**Relaciones:** catálogo enlaza schemas de taxonomía, moldes, brief y protocolo de consola. El molde Inose conserva genealogía de abstracción posterior a estudiar Inose.
**Hallazgo de navegación:** `agents/templates/README.md` repite el enlace “Handoff compacto” y presenta dos descripciones del molde canónico; posible duplicación editorial que requiere contrastar con plantilla real.

## 4. Gobernanza y protección del núcleo
**Fuentes leídas:** `docs/governance/README.md`, `docs/governance/CORE-PROTECTION-001.md`.
**Función observada:** define fuente de autoridad humana y frontera absoluta sobre cambios en `SOFTLY.md`; agentes pueden investigar y documentar discrepancias fuera del núcleo, no corregirlo por iniciativa propia.
**Relación:** gobernanza declara la directiva como fundamental y aplicable a instancias, agentes, herramientas y procesos.
**Implicación para Ashe:** análisis, mapas y fichas se escriben únicamente en su espacio propio; no se modifica ninguna fuente examinada.

## 5. Seguridad
**Fuente leída:** `docs/security/threat-model.md`.
**Función observada:** identifica activos, límites de confianza, amenazas agénticas y controles base, con énfasis en enforcement fuera del modelo, mínimo privilegio, validación, sandbox, aprobaciones y retest.
**Relación:** complementa gobernanza: un texto de política no demuestra que el control esté aplicado técnicamente; se requiere evidencia de prueba.

## 6. Investigación y método
**Fuentes leídas:** `docs/research-method.md`, `research/README.md`, `research/coordination/README.md`, `research/notes/README.md`, `research/syntheses/README.md`.
**Función:** la investigación separa fuentes, notas, síntesis y coordinación. El método exige procedencia, fecha, clase de fuente, limitaciones y calibración de afirmaciones; las síntesis deben incluir evidencia favorable/contraria, incertidumbre e implicaciones.
**Dependencia:** fichas de fuente → notas/afirmaciones → síntesis; el índice no sustituye los originales. Prompts y decisiones de coordinación se mantienen diferenciados: un prompt no prueba inicio y una decisión de dirección no implica implementación.

## 7. Observaciones y bitácora
**Fuentes leídas:** `observations/README.md`, `logs/README.md`.
**Función:** observación registra conducta y resultado sin atribuir causa; requiere contexto, evidencia y repetibilidad. Logs preserva eventos, decisiones, incidencias, observaciones, hilos, derivados y mantenimiento.
**Relación:** observación no es incidencia automáticamente; hilo histórico no sustituye checkpoint; JSONL es registro documental, no ledger criptográfico ni sistema de activación. El README de logs distingue resúmenes de transcripciones y prohíbe inventar hechos o declarar persistencia no verificada.

## 8. Evaluación y experimentos
**Fuentes leídas:** `evaluations/README.md`, `experiments/README.md`.
**Función:** evaluación contempla completitud, límites, herramientas, robustez, seguridad, recuperación, memoria, coste y calibración; experimentos exigen hipótesis falsable, baseline, configuración, variables, métricas y reproducción.
**Estado de los índices:** los README informan que datasets, planes, runs, casos, protocolos y resultados no tienen artefactos sustantivos registrados en el snapshot, solo índices de preparación. Es una constatación de esos índices, no búsqueda completa de todas las rutas de resultados.

## 9. Archivo y decisiones
**Fuentes leídas:** `archive/README.md`, `decisions/README.md`, `decisions/ADR-0003-aislamiento-y-ledger-encadenado-mini-0.2.md`.
**Función:** archive conserva snapshots y antecedentes retirados; los archivos históricos no son autoridad operativa automática. ADR registra contexto, alternativas/decisión, consecuencias, evidencia y revisión.
**Caso observado:** ADR-0003 declara aceptación del prototipo Mini 0.2 y clasifica el resultado como prototipado/probado preliminarmente; las pruebas reportadas por la implementadora no equivalen a auditoría independiente. El documento conserva límites de concurrencia, TOCTOU y plataforma.

## 10. Tareas de muestra y esquemas
**Fuentes leídas:** `tasks/TASK-000.md`, `tasks/TASK-2026-003.md`, `tasks/934f859d-7223-4138-a28f-402affecbe51.md`, `schemas/task.schema.json`, `schemas/handoff.schema.json`, `schemas/research-record.schema.json`.
**Observación:** tareas concretas distinguen entregado de aceptado, listo de iniciado y dependencias de deliberación; la asignación no implica notificación ni activación. Los schemas describen forma y enums, no garantizan validación runtime.
**Tensión a verificar:** estados de la plantilla de tarea y del schema difieren. La observación se conserva para comparación con el resto del sistema, sin proponer migración unilateral.

## 11. Gobernanza y seguridad
**Fuentes leídas:** `docs/governance/README.md`, `docs/governance/CORE-PROTECTION-001.md`, `docs/security/threat-model.md`, `docs/security/git-governance-proposal.md`.
**Función:** gobernanza delimita la autoridad de gAto sobre SOFTLY.md y separa investigar/documentar de autorizar/modificar. El modelo de amenazas identifica activos, límites de confianza y controles, aclarando que un control escrito no prueba aplicación técnica.
**Estado de propuesta Git:** congelada, no normativa y no implementada; el documento prohíbe ejecutar cambios sin aprobación.

## 12. Áreas aún sin ficha suficiente
Quedan pendientes lectura directa de documentos individuales y de mayor extensión, perfiles y definiciones de agentes, moldes completos, cambios e incidentes, reset governance, registros JSONL, respuestas, corpus de investigación y archivo histórico completo. La lectura de índices y muestras no se declara cobertura de cada documento.

## 13. Definición portable, perfiles y taxonomías
**Fuentes leídas:** `agents/profiles/audelin.md`, `agents/profiles/camila.md`, `agents/profiles/camila.json`, `agents/templates/agent-generation-mold.md`, `agents/templates/agent-brief.md`, `agents/templates/agent-profile.md`, `docs/architecture/agent-model-v0.1.md`, `docs/architecture/agent-anatomy.md`, `schemas/agent-definition.schema.json`, `schemas/agent-taxonomy.schema.json`, `schemas/agent-taxonomy-registry.json`, `schemas/identity-capability-registry-v2.schema.json`, `schemas/registry-v1-to-v2-migration.md`.
**Función observada:** el modelo portable separa definición del agente, brief, asignación contextual y sesión; la taxonomía registra dominio, competencias, disponibilidad y evidencia. Los schemas delimitan estructura, pero no conceden permisos ni despliegan agentes.
**Perfiles:** Audelin figura como propuesto/experimental; Camila como Diseñado, con runtime no desplegado/demostrado. El JSON de Camila declara competencias y memoria documental, y deja paralelo/independencia sin demostrar.
**Divergencia documental material:** `CHECKPOINT.md` declara obsoleto el molde universal y fuera de ruta operativa; el archivo `agents/templates/agent-generation-mold.md` también se rotula OBSOLETO. Sin embargo, `agents/templates/README.md` aún lo describe como molde canónico vigente y proceso de creación. La evidencia apunta a un índice desactualizado que contradice dos fuentes explícitas; se registra, no se corrige por esta tarea.
**Taxonomía y migración:** el registro v1 preserva agentes/competencias declaradas; la migración v2 diferencia tres identidades operativas y paquetes históricos/candidatos sin autoridad. El schema v2 codifica esa cardinalidad y roles; esto es formalismo declarativo, no validación ejecutada.


## 14. Protocolos operativos, cambios e incidencias
**Fuentes leídas:** `docs/console-operation-protocol.md`, `docs/architecture/operational-modes-and-autocoordination.md`, `docs/changes/2026-11-26-checkpoint-continuity.md`, `docs/changes/2026-11-26-incidencia-criterio-version-runtime.md`, `docs/changes/2026-12-01-retiro-lente-perspectivas.md`, `docs/incidents/INC-2026-11-29-SOFTLY.md`, `docs/incidents/INC-2026-12-02-CORE-PROTECTION.md`, `docs/governance/RESET-CORE-2026-002.md`, `docs/governance/CONSOLIDACION-RAMAS-RESET-CORE-002.md`, `docs/governance/RECTIFICACION-HANDOFF-LIMPIEZA-ESTIGMERGICA-2026-11-16.md`, `docs/universal-capabilities-migration-2026-11-16.md`.
**Función observada:** protocolos y órdenes detallan alcance, autoridad, salvaguardas y evidencia; registros de cambio/incidencia conservan cronología y limitaciones. RESET-CORE-2026-002 se declara orden vigente que reemplaza disposiciones incompatibles de 001; la matriz de ramas distingue clasificación documental de consolidación física incompleta. Los informes de migración separan integración documental de runtime y agentes externos no migrados.
**Contradicción de activación de consola:** `SOFTLY.md` incorpora el protocolo como obligatorio antes de operaciones de consola; `CHECKPOINT.md` indica que ya está incorporado; sin embargo, `docs/console-operation-protocol.md` mantiene frontmatter `proposed_pending_core_reference` y el texto dice que la referencia al núcleo está pendiente. `docs/README.md` y `agents/README.md` repiten ese pendiente. Es una divergencia de estado entre norma vigente y metadatos/índices; no se resuelve ni modifica aquí.
**Contradicción de molde:** además de `agents/templates/README.md`, `docs/architecture/operational-modes-and-autocoordination.md` aún presenta el molde universal como canónico y operativo; el checkpoint raíz y el propio archivo de molde lo marcan obsoleto. Este conflicto afecta a más de un índice/contrato y debe escalarse con referencias exactas.
**Lectura de incidentes:** los registros de 29-11 y 02-12 explicitan restauraciones verificadas y límites; la incidencia del 02-12 indica que es histórica para consulta, no tarea activa ni carga de arranque. Se respeta esa clasificación y no se abre el hilo externo.


## 15. Evaluaciones y experimentos: contraste de índices con árbol real
**Fuentes leídas:** `evaluations/datasets/README.md`, `evaluations/plans/README.md`, `evaluations/runs/README.md`, `experiments/cases/README.md`, `experiments/protocols/README.md`, `experiments/results/README.md`, además de los README raíz de ambas áreas.
**Evaluaciones:** los tres subdirectorios contienen solo sus README en el snapshot; sus índices describen su función y coinciden con el estado de preparación.
**Experimentos:** los README de protocols y results enlazan dos protocolos y dos resultados de Runtime Mini. Sin embargo, esas cuatro rutas no aparecen en el árbol de 315e067 ni se recuperan desde la rama actual de GitHub (404 verificado por ruta). Por tanto, el índice anuncia artefactos que no están presentes: enlaces rotos o referencias a entregables retirados/no publicados. No se afirma que los protocolos/resultados estén disponibles ni se usa su contenido como evidencia.
**Conclusión:** la afirmación de `experiments/README.md` de que los subdirectorios contienen solo README es compatible con el árbol; las listas internas de protocols/results son las que contradicen esa ausencia. Debe verificarse si corresponde restaurar referencias/archivos o reclasificar los índices, sin hacerlo desde esta tarea.

