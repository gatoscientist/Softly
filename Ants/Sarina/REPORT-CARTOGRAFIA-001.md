# REPORT-CARTOGRAFIA-001 — Cartografía de Softly

- **Tarea:** TASK-001-CARTOGRAFIA
- **Repositorio:** [gatoscientist/Softly](https://github.com/gatoscientist/Softly)
- **Rama inspeccionada:** `main`
- **Fecha de inspección:** 2026-12-04 (America/Santiago)
- **Cobertura:** 253/253 archivos del árbol Git recursivo (253 en el snapshot inspeccionado). Directorios no se cuentan como archivos.
- **Modo:** solo lectura durante inspección. No se eliminó, movió ni modificó ningún archivo preexistente.
- **Destino del reporte:** `Ants/Sarina/REPORT-CARTOGRAFIA-001.md`. La instrucción menciona `Sarina/...`; el agente y la tarea están ubicados realmente en `Ants/Sarina/`, por lo que se publica allí.

## Fuentes y método

Se leyeron la tarea y el perfil de Sarina, `SOFTLY.md`, `SOFTLYb.md`, `Softly-Checkpoint.md`, el README principal, el protocolo de arranque y los README de archivo/Ants. Se enumeró el árbol recursivo completo de Git y se compararon los SHA de blobs para detectar duplicados exactos. Clasificación por estado/función documental; los archivos no fueron editados para validarlos.

**Limitación:** no se hizo análisis semántico línea por línea de los 253 archivos. Los títulos, rutas, documentación normativa, estado del árbol y hashes sostienen este mapa inicial. “Activo” significa parte vigente/consultable del repositorio, no necesariamente ejecutado recientemente. No se encontró evidencia clara de basura temporal descartable; por prudencia, la categoría queda vacía.

## Resumen

| Clasificación | Cantidad | Criterio |
|---|---:|---|
| Activo | 111 | Normativa vigente, contratos, perfiles, tareas y estructura de trabajo |
| Duplicado | 11 | Copias/alias con contenido byte-a-byte idéntico |
| Obsoleto | 7 | Material expresamente retirado o supersedido fuera del archivo histórico |
| Basura | 0 | Ningún archivo identificado con certeza como desechable |
| Histórico | 124 | Archivo, checkpoints antiguos, logs, hilos, investigación/observaciones y respuestas preservadas |
| **Total** | **253** | **100% del inventario Git** |

## Duplicados exactos

Los SHA se compararon a nivel de blob. En cada grupo se identifica una ruta de referencia y las rutas duplicadas. Esto no constituye recomendación automática de borrado: algunos pares son alias con intención histórica.

- **Referencia:** `Ants/Ant-Briar/ENTREGA.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/ENTREGA.md`
- **Referencia:** `Ants/Ant-Briar/INVENTARIO-RUTAS.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/INVENTARIO-RUTAS.md`
- **Referencia:** `Ants/Ant-Briar/MAPA-ESTADOS-DOCUMENTALES.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/MAPA-ESTADOS-DOCUMENTALES.md`
- **Referencia:** `Ants/Ant-Briar/MATRIZ-PROCEDENCIA-COHERENCIA.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/MATRIZ-PROCEDENCIA-COHERENCIA.md`
- **Referencia:** `Ants/Ant-Briar/SINTESIS-TRAZABLE.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/SINTESIS-TRAZABLE.md`
- **Referencia:** `Ants/Ant-Briar/TASK-CHECKPOINT.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/TASK-CHECKPOINT.md`
- **Referencia:** `Ants/Ant-Briar/TASK.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/TASK.md`
- **Referencia:** `Ants/Ant-Briar/TASK2.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/TASK2.md`
- **Referencia:** `Ants/README.md`
  - Duplicado(s): `archive/Ants/README.md`
- **Referencia:** `archive/Ants/Ant-Ashe/AGENT.md`
  - Duplicado(s): `archive/Ants/Ant-Ashe/Ant-Ashe.md`
- **Referencia:** `archive/Ants/Ant-Briar/AGENT.md`
  - Duplicado(s): `archive/Ants/Ant-Briar/Ant-Briar.md`

## Hallazgos y cautelas

1. **Ants presente junto a su archivo:** coexisten `Ants/` y `archive/Ants/`. La documentación vigente de `SOFTLY.md` declara que Ants permanece en la raíz y que el traslado histórico no implica que el espacio activo haya desaparecido. Las copias idénticas de Briar y README aparecen señaladas como duplicadas; no se propone borrarlas.
2. **Fuentes vigentes:** `SOFTLY.md` (2.1.0), `SOFTLYb.md`, `Softly-BOOT.md` y `Softly-Checkpoint.md` son la base normativa/continuidad identificada. `CHECKPOINT-HISTORICO-PRE-VACACIONES.md` es histórico, no estado vigente.
3. **Obsoletos señalados:** moldes/modelos v0.1, `ESS.old.md`, el archivo del Lente retirado y la tarea runtime incompatible con el núcleo vigente. Preservar; no eliminar.
4. **Investigación y logs:** se clasifican como históricos o registros consultables, no como basura. La antigüedad por sí sola no justifica eliminación.
5. **No se propone limpieza destructiva.** Toda decisión de retirar o consolidar debe tener revisión humana y respetar las fuentes de gobernanza.

## Inventario completo por archivo

Cada entrada contiene ruta, clasificación, tamaño Git y función aparente. Los archivos se listan individualmente para cumplir el criterio de cobertura.

### Activo (111)

| Ruta | Tamaño | Función / fundamento |
|---|---:|---|
| `.gitattributes` | 66 B | Archivo de soporte/configuración; revisar propósito en contexto.  |
| `Ants/Ant-Briar/ENTREGA.md` | 4749 B | Artefacto activo del espacio Ants.  |
| `Ants/Ant-Briar/INVENTARIO-RUTAS.md` | 30609 B | Artefacto activo del espacio Ants.  |
| `Ants/Ant-Briar/MAPA-ESTADOS-DOCUMENTALES.md` | 5930 B | Artefacto activo del espacio Ants.  |
| `Ants/Ant-Briar/MATRIZ-PROCEDENCIA-COHERENCIA.md` | 10387 B | Artefacto activo del espacio Ants.  |
| `Ants/Ant-Briar/SINTESIS-TRAZABLE.md` | 12153 B | Artefacto activo del espacio Ants.  |
| `Ants/Ant-Briar/TASK-CHECKPOINT.md` | 4831 B | Artefacto activo del espacio Ants.  |
| `Ants/Ant-Briar/TASK.md` | 5155 B | Artefacto activo del espacio Ants.  |
| `Ants/Ant-Briar/TASK2.md` | 5201 B | Artefacto activo del espacio Ants.  |
| `Ants/README.md` | 1488 B | Artefacto activo del espacio Ants.  |
| `Ants/Sarina/CHECKPOINT.md` | 425 B | Artefacto activo del espacio Ants.  |
| `Ants/Sarina/Sarina.md` | 1158 B | Artefacto activo del espacio Ants.  |
| `Ants/Sarina/TASK-001-CARTOGRAFIA.md` | 692 B | Artefacto activo del espacio Ants.  |
| `Ants/Selene/CHECKPOINT.md` | 378 B | Artefacto activo del espacio Ants.  |
| `Ants/Selene/Selene.md` | 1075 B | Artefacto activo del espacio Ants.  |
| `Ants/Selene/TASK-001-CANONICO.md` | 508 B | Artefacto activo del espacio Ants.  |
| `README.md` | 1150 B | Índice y entrada principal del repositorio.  |
| `SOFTLY.md` | 14724 B | Fuente normativa principal vigente.  |
| `SOFTLYb.md` | 2890 B | Complemento normativo vigente.  |
| `Softly-BOOT.md` | 2607 B | Protocolo de arranque vigente.  |
| `Softly-Checkpoint.md` | 2982 B | Checkpoint vigente.  |
| `agents/README.md` | 3422 B | Perfil, modelo o plantilla de agente.  |
| `agents/profiles/README.md` | 675 B | Perfil, modelo o plantilla de agente.  |
| `agents/profiles/audelin.md` | 12254 B | Perfil, modelo o plantilla de agente.  |
| `agents/profiles/camila.json` | 6496 B | Perfil, modelo o plantilla de agente.  |
| `agents/profiles/camila.md` | 19489 B | Perfil, modelo o plantilla de agente.  |
| `agents/templates/README.md` | 1373 B | Perfil, modelo o plantilla de agente.  |
| `agents/templates/agent-brief.md` | 2788 B | Perfil, modelo o plantilla de agente.  |
| `agents/templates/agent-generation-mold.md` | 5860 B | Perfil, modelo o plantilla de agente.  |
| `agents/templates/agent-profile.md` | 1438 B | Perfil, modelo o plantilla de agente.  |
| `agents/templates/handoff.md` | 939 B | Perfil, modelo o plantilla de agente.  |
| `contracts/README.md` | 2595 B | Contrato/plantilla normativa de artefacto.  |
| `contracts/checkpoint.md` | 899 B | Contrato/plantilla normativa de artefacto.  |
| `contracts/entregable.md` | 945 B | Contrato/plantilla normativa de artefacto.  |
| `contracts/paquete.md` | 1021 B | Contrato/plantilla normativa de artefacto.  |
| `contracts/tarea.md` | 1398 B | Contrato/plantilla normativa de artefacto.  |
| `decisions/ADR-0003-aislamiento-y-ledger-encadenado-mini-0.2.md` | 4057 B | Decisión arquitectónica o plantilla ADR.  |
| `decisions/README.md` | 1298 B | Decisión arquitectónica o plantilla ADR.  |
| `decisions/template-adr.md` | 341 B | Decisión arquitectónica o plantilla ADR.  |
| `docs/README.md` | 2225 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/agent-delivery-checklist.md` | 4316 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/architecture/ESS-skill.md` | 6051 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/README.md` | 1839 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/agent-anatomy.md` | 2155 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/agent-individual-specialization-model.md` | 13045 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/agent-model-handoff-2026-11-13.md` | 8107 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/coordination-patterns.md` | 1604 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/knowledge-architecture.md` | 6638 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/knowledge-domain-model.md` | 9875 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/operational-modes-and-autocoordination.md` | 3939 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/task-centric-coordination.md` | 7042 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/taxonomy-and-mold-validation.md` | 3969 B | Modelo o documentación de arquitectura.  |
| `docs/changes/2026-11-26-checkpoint-continuity.md` | 2834 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/changes/2026-11-26-incidencia-criterio-version-runtime.md` | 2947 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/changes/2026-12-01-retiro-lente-perspectivas.md` | 9040 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/console-operation-protocol.md` | 12289 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/glosario-propuesto.md` | 43755 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/governance/CONSOLIDACION-RAMAS-RESET-CORE-002.md` | 4955 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/CORE-PROTECTION-001.md` | 5626 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/DICTAMEN-DIRECCION-DESTRABE-RESET-CORE-2026-002-2026-11-16.md` | 2180 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/PROPUESTA-REGISTRO-IDENTIDADES-CAPACIDADES-RESET-CORE-002.md` | 7336 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/README.md` | 1091 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/RECTIFICACION-HANDOFF-LIMPIEZA-ESTIGMERGICA-2026-11-16.md` | 8584 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/RESET-CORE-2026-001.md` | 11136 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/RESET-CORE-2026-002.md` | 31850 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/communication-style.md` | 2725 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/governance/human-director-identity.md` | 2799 B | Gobernanza, dictamen o registro de decisión.  |
| `docs/incidents/INC-2026-11-29-SOFTLY.md` | 9448 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/incidents/INC-2026-12-02-CORE-PROTECTION.md` | 6510 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/incidents/INC-2026-12-02-ORIANNA-CHECKPOINT-STATE-HISTORY.md` | 2861 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/knowledge-domains.md` | 3342 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/operating-model.md` | 3708 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/research-method.md` | 2741 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/research/cytryna-agent-integration-lessons.md` | 5285 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/security/git-governance-proposal.md` | 3418 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/security/threat-model.md` | 2093 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/universal-capabilities-migration-2026-11-16.md` | 7550 B | Guía, protocolo, cambio o documentación de soporte.  |
| `evaluations/README.md` | 1946 B | Marco, protocolo o estructura de evaluación/experimento.  |
| `evaluations/datasets/README.md` | 226 B | Marco, protocolo o estructura de evaluación/experimento.  |
| `evaluations/plans/README.md` | 158 B | Marco, protocolo o estructura de evaluación/experimento.  |
| `evaluations/runs/README.md` | 181 B | Marco, protocolo o estructura de evaluación/experimento.  |
| `experiments/README.md` | 1378 B | Marco, protocolo o estructura de evaluación/experimento.  |
| `experiments/cases/README.md` | 156 B | Marco, protocolo o estructura de evaluación/experimento.  |
| `experiments/protocols/README.md` | 631 B | Marco, protocolo o estructura de evaluación/experimento.  |
| `experiments/results/README.md` | 636 B | Marco, protocolo o estructura de evaluación/experimento.  |
| `logs/activity.jsonl` | 20816 B | Registro de actividad, mantenimiento o evento.  |
| `logs/decisions.jsonl` | 3264 B | Registro de actividad, mantenimiento o evento.  |
| `logs/incidents.jsonl` | 4017 B | Registro de actividad, mantenimiento o evento.  |
| `logs/observations.jsonl` | 1077 B | Registro de actividad, mantenimiento o evento.  |
| `schemas/README.md` | 1586 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/agent-definition.schema.json` | 3362 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/agent-taxonomy-registry.json` | 7222 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/agent-taxonomy.schema.json` | 2368 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/handoff.schema.json` | 2317 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/identity-capability-registry-v2.json` | 6031 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/identity-capability-registry-v2.schema.json` | 6977 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/jsonl-event-schema-proposal.md` | 3396 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/operating-mode-state.example.json` | 544 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/registry-v1-to-v2-migration.md` | 3496 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/research-record.schema.json` | 1192 B | Esquema, registro o ejemplo estructurado.  |
| `schemas/task.schema.json` | 2296 B | Esquema, registro o ejemplo estructurado.  |
| `tasks/934f859d-7223-4138-a28f-402affecbe51.md` | 8848 B | Definición o registro de tarea.  |
| `tasks/LINA-SOFTLY-001.md` | 2385 B | Definición o registro de tarea.  |
| `tasks/SOF-AUTH-001.md` | 5298 B | Definición o registro de tarea.  |
| `tasks/TASK-000.md` | 1950 B | Definición o registro de tarea.  |
| `tasks/TASK-2026-003.md` | 6131 B | Definición o registro de tarea.  |
| `tasks/TASK-LAB-2026-001.md` | 4352 B | Definición o registro de tarea.  |
| `tasks/ZOE-SGR-SYNC-ENG-001.md` | 1908 B | Definición o registro de tarea.  |
| `templates/README.md` | 437 B | Plantilla reutilizable.  |
| `templates/experiment-report.md` | 626 B | Plantilla reutilizable.  |
| `templates/source-review.md` | 586 B | Plantilla reutilizable.  |

### Duplicado (11)

| Ruta | Tamaño | Función / fundamento |
|---|---:|---|
| `archive/Ants/Ant-Ashe/Ant-Ashe.md` | 3080 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/Ant-Briar.md` | 2954 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/ENTREGA.md` | 4749 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/INVENTARIO-RUTAS.md` | 30609 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/MAPA-ESTADOS-DOCUMENTALES.md` | 5930 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/MATRIZ-PROCEDENCIA-COHERENCIA.md` | 10387 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/SINTESIS-TRAZABLE.md` | 12153 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/TASK-CHECKPOINT.md` | 4831 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/TASK.md` | 5155 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/Ant-Briar/TASK2.md` | 5201 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |
| `archive/Ants/README.md` | 1488 B | Registro/snapshot preservado; no operativo. Hash idéntico confirmado. |

### Obsoleto (7)

| Ruta | Tamaño | Función / fundamento |
|---|---:|---|
| `agents/profiles/softly-perspective-lens.md` | 13462 B | Perfil, modelo o plantilla de agente.  |
| `agents/templates/agent-generation-mold.v0.1.old.md` | 10765 B | Perfil, modelo o plantilla de agente.  |
| `docs/architecture/ESS.old.md` | 4536 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/agent-model-v0.1.md` | 10986 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/general-agent-model-principles-v0.1.md` | 8522 B | Modelo o documentación de arquitectura.  |
| `docs/architecture/knowledge-data-model-v0.1.md` | 16892 B | Modelo o documentación de arquitectura.  |
| `tasks/KAT-SOFTLY-RUNTIME-001.md` | 6142 B | Definición o registro de tarea.  |

### Basura (0)

| Ruta | Tamaño | Función / fundamento |
|---|---:|---|

### Histórico (124)

| Ruta | Tamaño | Función / fundamento |
|---|---:|---|
| `CHECKPOINT-HISTORICO-PRE-VACACIONES.md` | 25894 B | Archivo de soporte/configuración; revisar propósito en contexto.  |
| `READMESFTLYOLD.md` | 4597 B | Archivo de soporte/configuración; revisar propósito en contexto.  |
| `archive/Ants/Ant-Ashe/AGENT.md` | 3080 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/CHECKPOINT.md` | 1638 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/FICHAS-DE-AREAS.md` | 14478 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/INVENTARIO-ESTRUCTURAL.md` | 43442 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/MAPA-ESTRUCTURAL.md` | 15840 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/RELACIONES-DEPENDENCIAS.md` | 11781 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/SINTESIS-ESTRUCTURAL.md` | 12904 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/TASK-CHECKPOINT.md` | 8758 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/TASK.md` | 6712 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Ashe/TASK2.md` | 4698 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Briar/AGENT.md` | 2954 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Briar/CHECKPOINT.md` | 1254 B | Registro/snapshot preservado; no operativo.  |
| `archive/Ants/Ant-Briar/DIVERGENCIAS-MATERIALES.md` | 13736 B | Registro/snapshot preservado; no operativo.  |
| `archive/CHECKPOINT-1.1-2026-11-24.full.md` | 83440 B | Registro/snapshot preservado; no operativo.  |
| `archive/CHECKPOINT-1.8.0-2026-12-02.full.md` | 77086 B | Registro/snapshot preservado; no operativo.  |
| `archive/README.md` | 1934 B | Registro/snapshot preservado; no operativo.  |
| `archive/RES-20261114-001.v1.old.md` | 2659 B | Registro/snapshot preservado; no operativo.  |
| `archive/SOFTLY.v0.2.old.md` | 11137 B | Registro/snapshot preservado; no operativo.  |
| `archive/operating-model.old.md` | 7193 B | Registro/snapshot preservado; no operativo.  |
| `archive/threads/2026-11-13-hilo-audelin.md` | 10595 B | Registro/snapshot preservado; no operativo.  |
| `archive/v1.0-legacy/README.md` | 2409 B | Registro/snapshot preservado; no operativo.  |
| `checkpoint-instancia-aistudio-2026-12-02.md` | 4001 B | Archivo de soporte/configuración; revisar propósito en contexto.  |
| `checkpoint-instancia-claude-2026-12-02.md` | 5111 B | Archivo de soporte/configuración; revisar propósito en contexto.  |
| `docs/handoff/2026-11-13-continuidad-wachita.md` | 13843 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/handoff/2026-11-15-katarina-2.0.0-continuity.md` | 18594 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/handoff/2026-11-22-fase-1-continuidad-condensada.md` | 26796 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/handoff/2026-11-22-informe-continuidad-integral.md` | 18429 B | Guía, protocolo, cambio o documentación de soporte.  |
| `docs/handoff/2026-11-22-plan-continuidad-ejecucion.md` | 10512 B | Guía, protocolo, cambio o documentación de soporte.  |
| `logs/2026-11-13-identity-directive-and-thread-closure.md` | 5422 B | Registro de actividad, mantenimiento o evento.  |
| `logs/2026-11-16-cierre-administrativo-kat-006-reinicio-integral.md` | 3841 B | Registro de actividad, mantenimiento o evento.  |
| `logs/2026-11-16-incidencia-creacion-katarina-repositorio-equivocado.md` | 2942 B | Registro de actividad, mantenimiento o evento.  |
| `logs/2026-11-16-incidencia-uso-de-apelativo-wachito.md` | 1467 B | Registro de actividad, mantenimiento o evento.  |
| `logs/README.md` | 5695 B | Registro de actividad, mantenimiento o evento.  |
| `logs/derived/Hiloderivado.md` | 11129 B | Registro de actividad, mantenimiento o evento.  |
| `logs/derived/README.md` | 771 B | Registro de actividad, mantenimiento o evento.  |
| `logs/maintenance/2026-11-14-audit-follow-up.md` | 27273 B | Registro de actividad, mantenimiento o evento.  |
| `logs/maintenance/2026-11-14-integrity-audit-stages-1-5.md` | 5153 B | Registro de actividad, mantenimiento o evento.  |
| `logs/maintenance/2026-11-14-third-audit-cycle.md` | 5641 B | Registro de actividad, mantenimiento o evento.  |
| `logs/maintenance/README.md` | 2754 B | Registro de actividad, mantenimiento o evento.  |
| `logs/maintenance/housekeeping-log.md` | 15503 B | Registro de actividad, mantenimiento o evento.  |
| `logs/maintenance/matriz-procedencia-respaldo-2026-11-14.md` | 27792 B | Registro de actividad, mantenimiento o evento.  |
| `logs/reset/2026-11-16-reconocimiento-ampliado.md` | 59707 B | Registro de actividad, mantenimiento o evento.  |
| `logs/reset/2026-11-16-reconocimiento-inicial.md` | 6664 B | Registro de actividad, mantenimiento o evento.  |
| `logs/reset/README.md` | 822 B | Registro de actividad, mantenimiento o evento.  |
| `logs/threads/README.md` | 7808 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-13 17-49 F 2026-11-13 19-31.md` | 14945 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-13 hora-no-registrada F 2026-11-13 23-23.md` | 11069 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-14 02-36 F 2026-11-14 04-38.md` | 12882 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-14 19-43 F 2026-11-14 hora-no-registrada.md` | 4365 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-14 hora-no-registrada F 2026-11-14 11-25.md` | 8427 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-14 hora-no-registrada F 2026-11-14 hora-no-registrada.md` | 7918 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-15 04-01 F 2026-11-15 05-01.md` | 12945 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-15 05-04 F hora-no-registrada.md` | 4814 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-15 18-23 F hora-no-registrada.md` | 6817 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-15 18-57 F 2026-11-15 19-19.md` | 8040 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-15 22-05 F hora-no-registrada — continuidad Katarina 2.0.0.md` | 2843 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-15 hora-no-registrada F 2026-11-15 hora-no-registrada — proyecto Katarina 01 y diseño 2.0.0.md` | 7137 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I 2026-11-15 prueba externa F hora-no-registrada.md` | 2866 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I hora-no-registrada F 2026-11-14 13-06.md` | 10503 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I hora-no-registrada F 2026-11-14 14-54.md` | 9463 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I hora-no-registrada F 2026-11-14 17-17.md` | 8720 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo I hora-no-registrada F 2026-11-14 hora-no-registrada.md` | 13441 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo II 2026-11-16 01-08 F hora-no-registrada — continuidad Katarina y cierre.md` | 3315 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo III 2026-11-16 hora-no-registrada F hora-no-registrada — experimento equipo Dra Katarina.md` | 8495 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo IV 2026-11-16 hora-no-registrada F hora-no-registrada — arquitectura colaborativa y continuidad hacia Softly.md` | 7472 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo IX 2026-11-16 hora-no-registrada F 2026-11-16 06-46 — compromiso de honestidad y cierre.md` | 4530 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo V 2026-11-16 hora-no-registrada F hora-no-registrada — responsabilidad de mejora continua y cierre.md` | 8084 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo VI 2026-11-16 hora-no-registrada F hora-no-registrada — continuidad activación TITAN y CYTRYNA.md` | 3602 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo VII 2026-11-16 hora-no-registrada F 2026-11-16 06-06 — investigación SOFTLY-MIN y cierre Katarina.md` | 9396 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo VIII 2026-11-16 hora-no-registrada F 2026-11-16 06-44 — relectura de mandatos y realineación Katarina 2.0.0.md` | 9559 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo X 2026-11-16 06-59 F 07-01 — deliberacion bilateral arquitectura minimalista y cierre parcial.md` | 5416 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo XI 2026-11-16 hora-no-registrada F 2026-11-16 09-07 — investigacion coordinacion universal y rediseño del sistema.md` | 9229 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo XII 2026-11-16 hora-no-registrada F hora-no-registrada — decision y continuidad investigacion coordinacion.md` | 3867 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo XIII 2026-11-16 13-50 F 2026-11-16 14-12 — creación documental de Zoe y cierre.md` | 3760 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo XIV 2026-11-17 10-12 F 2026-11-17 10-45 — deliberacion sobre Softly minimo identidad y gobernanza.md` | 12024 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo XV 2026-11-17 10-49 F 2026-11-17 11-37 — deliberacion TITAN comunicación y arquitectura Softly.md` | 10049 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo XVI 2026-11-17 11-39 F 2026-11-17 11-59 — deliberacion capacidades proyectos y reset Softly 2.0.md` | 8637 B | Transcripción de hilo; trazabilidad histórica.  |
| `logs/threads/hilo XVII 2026-11-17 12-01 F 2026-11-17 12-24 — plan Katarina 3.0 y Softly 2.0.md` | 6184 B | Transcripción de hilo; trazabilidad histórica.  |
| `observations/OBS-20261114-001-tiffany-dominio-musical.md` | 5018 B | Observación documentada del sistema.  |
| `observations/OBS-20261115-001-fenomenos-emergentes-modos-de-trabajo.md` | 2913 B | Observación documentada del sistema.  |
| `observations/OBS-20261115-002-incidencia-actualizacion-entendimiento-agentes.md` | 5139 B | Observación documentada del sistema.  |
| `observations/OBS-20261115-003-confusion-adaptacion-contextual-modificacion-propia.md` | 3819 B | Observación documentada del sistema.  |
| `observations/OBS-20261116-004-confusion-repositorio-rutas-creacion-katarina-titan.md` | 8045 B | Observación documentada del sistema.  |
| `observations/README.md` | 1314 B | Observación documentada del sistema.  |
| `observations/template-observation.md` | 434 B | Observación documentada del sistema.  |
| `research/README.md` | 4773 B | Investigación, análisis o síntesis consultable.  |
| `research/bibliography.md` | 1875 B | Investigación, análisis o síntesis consultable.  |
| `research/coordination/2026-11-16-decision-direccion-task-centric-tres-dimensiones.md` | 5356 B | Investigación, análisis o síntesis consultable.  |
| `research/coordination/2026-11-16-investigacion-coordinacion-universal-y-redisenio-arquitectura.md` | 61321 B | Investigación, análisis o síntesis consultable.  |
| `research/coordination/2026-11-16-prompt-investigacion-coordinacion-katarina.md` | 9395 B | Investigación, análisis o síntesis consultable.  |
| `research/coordination/2026-11-16-prompt-investigacion-coordinacion-softly.md` | 9686 B | Investigación, análisis o síntesis consultable.  |
| `research/coordination/2026-11-18-powershell-deliberation-final.md` | 9490 B | Investigación, análisis o síntesis consultable.  |
| `research/coordination/2026-11-18-powershell-deliberation-round-1-zoe.md` | 5944 B | Investigación, análisis o síntesis consultable.  |
| `research/coordination/2026-11-18-powershell-deliberation-round-2-cytryna.md` | 8714 B | Investigación, análisis o síntesis consultable.  |
| `research/coordination/README.md` | 1844 B | Investigación, análisis o síntesis consultable.  |
| `research/experiments/EXP-20261129-314-CHECKPOINT.md` | 4988 B | Investigación, análisis o síntesis consultable.  |
| `research/identifier-registry-proposal.md` | 3264 B | Investigación, análisis o síntesis consultable.  |
| `research/laboratory/MECHANISM-OF-WORK-001.md` | 11135 B | Investigación, análisis o síntesis consultable.  |
| `research/notes/2026-11-13-anatomia-agente-persistente.md` | 11410 B | Investigación, análisis o síntesis consultable.  |
| `research/notes/2026-11-13-material-titan-sofa-agent.md` | 13389 B | Investigación, análisis o síntesis consultable.  |
| `research/notes/2026-11-14-cierre-hilo-investigacion-godot.md` | 4934 B | Investigación, análisis o síntesis consultable.  |
| `research/notes/2026-11-14-cruce-estructura-agentes-soft.md` | 6996 B | Investigación, análisis o síntesis consultable.  |
| `research/notes/Conocí a Cytryna.md` | 16047 B | Investigación, análisis o síntesis consultable.  |
| `research/notes/README.md` | 1228 B | Investigación, análisis o síntesis consultable.  |
| `research/reviews/2026-11-16-analisis-consistencia-registro-taxonomias.md` | 5801 B | Investigación, análisis o síntesis consultable.  |
| `research/reviews/2026-11-16-revision-critica-softly-godot-parte-ii.md` | 10376 B | Investigación, análisis o síntesis consultable.  |
| `research/sources/2026-11-agent-design-landscape.md` | 8462 B | Investigación, análisis o síntesis consultable.  |
| `research/sources/README.md` | 516 B | Investigación, análisis o síntesis consultable.  |
| `research/syntheses/2026-11-13-de-agentes-que-construyen-agentes.md` | 98847 B | Investigación, análisis o síntesis consultable.  |
| `research/syntheses/2026-11-13-linea-base-contaminacion-multirrama-titan.md` | 21122 B | Investigación, análisis o síntesis consultable.  |
| `research/syntheses/2026-11-13-proposito-y-diseno-investigacion-agentes-blandos.md` | 26440 B | Investigación, análisis o síntesis consultable.  |
| `research/syntheses/2026-11-14-investigacion-conjunta-godot-parte-ii.md` | 25561 B | Investigación, análisis o síntesis consultable.  |
| `research/syntheses/2026-11-16-softly-min-nucleo-minimo-y-equivalencia-funcional.md` | 34362 B | Investigación, análisis o síntesis consultable.  |
| `research/syntheses/2026-11-18-coordinacion-lina-softly-capsulas-y-criterio.md` | 6104 B | Investigación, análisis o síntesis consultable.  |
| `research/syntheses/README.md` | 809 B | Investigación, análisis o síntesis consultable.  |
| `responses/RESPUESTA-LINA-SOFTLY-001.md` | 5991 B | Respuesta o intercambio documental conservado.  |
| `responses/RESPUESTA-LINA-SOFTLY-002.md` | 2307 B | Respuesta o intercambio documental conservado.  |
| `responses/RESPUESTA-LINA-SOFTLY-003.md` | 1465 B | Respuesta o intercambio documental conservado.  |
| `responses/RESPUESTA-LINA-SOFTLY-004.md` | 1243 B | Respuesta o intercambio documental conservado.  |
| `responses/RESPUESTA-SOFTLY-LINA-003.md` | 1809 B | Respuesta o intercambio documental conservado.  |
| `responses/RESPUESTA-SOFTLY-LINA-004.md` | 1307 B | Respuesta o intercambio documental conservado.  |
| `responses/RESPUESTA-SOFTLY-LINA-005.md` | 848 B | Respuesta o intercambio documental conservado.  |

## Cierre

TASK-001-CARTOGRAFIA queda **reportada con inventario completo del árbol Git inspeccionado**. Clasificación basada en evidencia estructural y documental disponible; ninguna acción de eliminación fue ejecutada ni recomendada como automática.
