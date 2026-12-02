---
id: 2f4f90b7-9a41-4a20-8e8b-5f7d9c3a6b20
type: deliverable
status: delivered_pending_gAto_acceptance
owner: Ant-Briar
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
snapshot: 315e06712d28e74455e5d366e11086a90866248e
---
# Entrega documental — Ant-Briar

## Resultado

Se completó el recorrido integral del snapshot fijado. El árbol recursivo entregó 261 entradas (45 directorios y 216 blobs; `truncated=false`). Se leyeron los 216 blobs directamente desde el commit de referencia: 201 Markdown, 10 JSON, 4 JSONL y un `.gitattributes`.

El inventario identifica cada ruta, tipo, tamaño y SHA, distinguiendo contenido de archivos y rutas de directorio. Se produjeron la matriz de procedencia, el mapa de estados, las divergencias materiales y una síntesis transversal sobre autoridad, continuidad, autonomía, relación humano-agente y evidencia.

**Estado:** entregado para aceptación de gAto. La lectura del corpus y la consolidación documental están completadas; la aceptación final no se presume.

## Artefactos

- [Inventario integral](INVENTARIO-RUTAS.md): árbol completo con SHA y estado de lectura de cada blob.
- [Matriz de procedencia y coherencia](MATRIZ-PROCEDENCIA-COHERENCIA.md): autoridad, relaciones entre fuentes y compatibilidad de contratos.
- [Divergencias materiales](DIVERGENCIAS-MATERIALES.md): hallazgos clasificados, correcciones y riesgos de interpretación.
- [Mapa de estados documentales](MAPA-ESTADOS-DOCUMENTALES.md): gobernanza, tareas, investigación y límites de vigencia.
- [Síntesis trazable](SINTESIS-TRAZABLE.md): hallazgos transversales, similitudes y distancias humano-agente.
- [Checkpoint de tarea](TASK-CHECKPOINT.md): evidencia de cobertura, commits y continuidad.

## Hallazgos principales

1. **Runtime:** RESET-CORE-2026-002 y sus adendas lo retiran de la norma y ordenan el cierre administrativo de tareas dependientes. `KAT-SOFTLY-RUNTIME-001` todavía dice `ready`; ese estado local no lo reactiva.
2. **Identidades y capacidades:** el registry 1.1.0 conserva entradas `active-standby`, mientras el v2 separa tres identidades operativas, una asignación temporal y paquetes de capacidades. La migración/autoridad del v2 permanece documentalmente no canónica en este corte.
3. **Contratos y schemas:** hay brechas de interoperabilidad entre estados de tareas, la opcionalidad conceptual de `task_id` en handoffs y su obligatoriedad estructural, y la representación de fuentes sin URL.
4. **Estados heredados:** el antiguo Lente de Perspectivas fue retirado y aceptado; el protocolo de consola está incorporado en la norma; gAto ratificó el molde universal en producción. Algunas cabeceras e índices auxiliares conservan estados anteriores.
5. **Evidencia experimental:** ADR-0003 reporta resultados de Runtime Mini, pero los protocolos/resultados primarios que cita no están presentes como blobs en el árbol fijado. El informe histórico no permite reproducir esos casos desde este snapshot.
6. **Coordinación:** el diseño task-centric documenta coordinación propia, entre pares y orquestación; no implementa un runtime y deja abierta la caracterización de coordinación sistémica.
7. **Relación humano-agente:** se observan similitudes funcionales en lenguaje, colaboración, especialización, deliberación y corrección. No hay evidencia en el corpus que demuestre experiencia subjetiva o identidad ontológica independiente de los agentes.
8. **Procedencia:** el historial muestra contribución distribuida, pero un commit no basta para atribuir concepción, dirección, contribución intelectual o redacción material.

## Alcance y límites

- Snapshot exacto: `315e06712d28e74455e5d366e11086a90866248e`.
- No se modificaron fuentes auditadas, contratos, schemas, gobernanza ni `SOFTLY.md`.
- No se ejecutaron Runtime, PowerShell, workflows ni experimentos.
- No se inspeccionaron binarios/PDF externos que no forman parte del árbol; las fichas Markdown no sustituyen los originales.
- No se inspeccionaron los repositorios externos citados; sus referencias internas se trataron como procedencia, no como prueba externa.
- No se abrió el hilo privado asociado a INC-2026-12-02-CORE-PROTECTION; el propio registro indica que no debe abrirse por rutina y que no es una tarea activa.
- La cobertura completa de lectura no equivale a validar todos los resultados históricos, demostrar ejecución o recibir aceptación de gAto.

## Evidencia de publicación

Los commits de los artefactos consolidados y sus SHA finales se consignan en `TASK-CHECKPOINT.md`. El commit de Briar acredita persistencia y publicación, no aceptación del solicitante.

**Cierre de esta definición:** recorrido y entregables completados; queda únicamente la aceptación final de gAto.
