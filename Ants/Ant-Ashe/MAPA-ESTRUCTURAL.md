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
