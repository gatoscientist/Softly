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

## 6. Áreas aún sin ficha suficiente
Investigación, archivo histórico, logs/JSONL, observaciones, respuestas, tareas, evaluaciones/experimentos, taxonomías y perfiles individuales requieren lectura directa adicional. Su presencia está inventariada, no se declara comprendida en este corte.
