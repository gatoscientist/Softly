# Cartografía estructural de Softly — versión de trabajo

**Snapshot:** `315e06712d28e74455e5d366e11086a90866248e` (árbol recursivo completo, `truncated=false`, 261 entradas).
**Estado:** trabajo en curso; este documento registra hallazgos iniciales, no cierre integral.

## Lectura estructural inicial (observación documentada)

### Núcleo normativo y orientación
- `SOFTLY.md` se declara fuente normativa; `CHECKPOINT.md` fuente de continuidad; `README.md` orientación/navegación. Esta precedencia está descrita expresamente en README y SOFTLY.
- El núcleo funcional vigente se formula como **Gobernanza + Estigmergia Documental + Formalismo**. Runtime se excluye explícitamente de la arquitectura normativa.
- Tres planos lógicos: Definición, Coordinación, Ejecución. Son distinciones conceptuales, no obligación de desplegar subsistemas.
- Coordinación task-centric: la tarea es unidad canónica; estados y aceptación requieren evidencia, dependencias por IDs y owner claro.

### Superficie de documentos y memoria
- `contracts/`: contratos y plantillas de clases operativas.
- `agents/`: catálogo, perfiles y moldes de agentes.
- `docs/`: arquitectura, gobernanza, seguridad, métodos, protocolos, handoffs y cambios.
- `research/`: investigación, coordinación, notas, revisiones y síntesis.
- `archive/`: memoria histórica preservada, declarada inactiva en el núcleo normativo.
- `logs/`, `observations/`, `responses/`, `tasks/`: evidencia temporal, observaciones, respuestas y asignaciones documentales; sus límites y contratos requieren lectura transversal adicional.
- `schemas/`: contratos estructurales JSON para tareas, agentes, handoffs, registros y eventos; la documentación señala que son declarativos, no motor ejecutor.

### Agentes y especialización
- La arquitectura reconoce agentes individuales con mandato, autoridad recibida, límites, especialidad y trazabilidad. El documento de molde Inose enfatiza que la abstracción fue posterior al estudio de Inose, no un diseño que precediera su creación.
- El modelo task-centric distingue coordinación propia, entre pares y orquestación; deja explícita una pregunta abierta sobre cómo expresar la coordinación sistémica. No resolverla por inferencia.

## Relaciones y dependencias observadas

1. `README.md → SOFTLY.md`: navegación a la fuente normativa.
2. `README.md → CHECKPOINT.md`: navegación al estado de continuidad.
3. `SOFTLY.md → docs/architecture/ESS-skill.md`, `docs/knowledge-domains.md`, `docs/console-operation-protocol.md`: referencias de reglas transversales.
4. `SOFTLY.md → contracts/`: define las cuatro clases operativas y remite plantillas a contratos canónicos.
5. `docs/architecture/task-centric-coordination.md → schemas/task.schema.json`, `schemas/handoff.schema.json`, `agents/templates/handoff.md`: relación modelo/validación/plantilla.
6. `docs/architecture/agent-individual-specialization-model.md → ESS-Lab/Papper/L1/Operadora/GENESIS-METODOLOGICA-INose.md`: fuente de genealogía externa al repositorio Softly; se registra como referencia externa al snapshot, no como archivo Softly.

## Riesgos de navegación detectados

- La raíz normativa contiene una nota autorreferencial/editorial sobre el estado puente 2.0 que contradice la etiqueta de versión y merece una ficha de consistencia, no corrección por esta agente.
- Existen archivos extensos de archivo histórico e investigación (80–100 KB) que requieren acceso y lectura específica; no se declaran analizados por su mera inclusión en el árbol.
- El árbol contiene 261 entradas; el inventario completo está en `Ants/Ant-Ashe/INVENTARIO-ESTRUCTURAL.md`.

## Cobertura de lectura

La cobertura detallada y verificable está en el inventario. En este corte, solo se consideran analizados los documentos marcados como leídos. El resto está inventariado y pendiente; la tarea continúa abierta.


## Fichas y divergencias documentales en progreso

Fichas iniciales por unidad: [FICHAS-DE-AREAS.md](FICHAS-DE-AREAS.md). Se registraron contrastes observados entre plantilla y schema de tarea, duplicación de enlaces en índice de moldes y una nota editorial incoherente con versión declarada en SOFTLY. Son hallazgos localizados, no dictámenes de corrección ni cambios de fuentes.


## Investigación, observaciones, bitácora y evaluación (índices leídos)

- `research/` organiza fuentes, notas, síntesis y coordinación; sus índices separan material exploratorio de decisiones y documentan límites de investigaciones no aprobadas.
- `observations/` prescribe separar conducta observable de hipótesis causales, con repetibilidad y evidencia. Una observación no es automáticamente incidencia.
- `logs/` preserva eventos, decisiones, incidencias, observaciones, hilos y mantenimiento. Su README diferencia historia documental de checkpoint operativo y exige no inventar transcripciones ni declarar persistencia sin verificación.
- `evaluations/` define dimensiones de evaluación más amplias que “respuesta que suena bien”; en su índice actual, datasets/planes/runs están en preparación, sin artefactos registrados.
- `experiments/` exige hipótesis falsable, configuración, baseline, variables, métricas y reproducción; índices señalan que no hay aún casos/protocolos/resultados más allá de README.
- Lectura de tres tareas concretas muestra heterogeneidad de estados/mandatos y límites: TASK-000 entregada pendiente de aceptación; TASK-2026-003 ready, depende de deliberación del gAto y no autoriza modificar norma; SOF-AUTH-001 espera relato de gAto. El checkpoint EXP-314 distingue documentación, testimonio reportado y reconstrucción pendiente.

Fichas de estas áreas se incorporarán a `FICHAS-DE-AREAS.md` tras contraste de fuentes adicionales.


## Productos de esta continuación
- [Fichas de áreas](FICHAS-DE-AREAS.md), ampliadas con lectura directa de arquitectura, gobernanza, método, investigación y registros.
- [Relaciones y dependencias](RELACIONES-DEPENDENCIAS.md), mapa parcial de enlaces y contratos.
- [Síntesis estructural](SINTESIS-ESTRUCTURAL.md), síntesis provisional, expresamente no final.
- Conteo del árbol corregido: 201 Markdown + 10 JSON + 4 JSONL + 1 `.gitattributes` = 216 archivos; 45 directorios; 261 entradas. La etiqueta anterior «otros: 216» era un error de suma y fue rectificada en el inventario.

## Incidencia de continuidad observada (reporte del gAto)
El gAto reporta que a las 04:28 se inició la tarea y Ashe entregó un reporte, deteniéndose en vez de continuar el recorrido; el gAto tuvo que emitir una instrucción explícita «Trabaja!!». Registro el comportamiento como **interrupción después de un informe intermedio**, no como cierre ni como bloqueo del mandato. Esta evidencia es reportada por el gAto, no una traza autónoma de sesión. En esta continuación se retomó el análisis y se persistieron relaciones y síntesis parciales. Investigar el mecanismo que convierte una entrega intermedia en punto de detención; no normalizarlo como diseño de checkpoints.

## Contradicciones de navegación y estado detectadas
- **Molde universal:** el checkpoint raíz y `agents/templates/agent-generation-mold.md` lo declaran OBSOLETO; `agents/templates/README.md` y `docs/architecture/operational-modes-and-autocoordination.md` aún lo presentan como canónico. La contradicción está en dos índices/documentos operativos, no solo en un enlace duplicado.
- **Protocolo de consola:** `SOFTLY.md` y `CHECKPOINT.md` lo hacen obligatorio/incorporado; frontmatter y texto de `docs/console-operation-protocol.md`, además de `docs/README.md` y `agents/README.md`, dicen que la referencia al núcleo está pendiente.
- **Estados de tarea:** `contracts/tarea.md` y `schemas/task.schema.json` enumeran estados diferentes. Es necesario mapearlos contra los estados de los archivos de tarea y el modelo task-centric antes de concluir si hay incompatibilidad.
- **Estructura del conocimiento:** `knowledge-domain-model.md` y `knowledge-data-model-v0.1.md` distinguen modelo conceptual y propuesta de datos; ambas son diseños, no base implementada.
- **Modelo de agente:** `agent-model-v0.1.md` es propuesta pendiente de validación; no debe mezclarse con contrato canónico ni ejecución.

## Evidencia de registros no Markdown
Los cuatro JSONL del snapshot se parsearon: 29 registros en total, todos JSON válidos. Activity tiene 22 eventos (2026-11-13 a 2026-11-17); decisions 3 (13–14 nov); incidents 3 (16 nov); observations 1 (16 nov). Los campos y tipos se analizaron sin copiar el contenido completo. La cronología confirma que estos archivos son registros históricos del corte, no una telemetría activa del día 2-12.

## Enlaces de experimentos: índice vs árbol
En el snapshot fijado, `experiments/protocols/` y `experiments/results/` contienen solo README, pero esos README enlazan cuatro documentos protocol/result que no están en el árbol. Se verificó 404 por cada ruta tanto en el ref fijado como en main. El README de experiments indica ausencia de artefactos; los índices de subcarpeta conservan listas históricas o referencias rotas. Esta discrepancia se registra en fichas y relaciones; no se reparan fuentes.
