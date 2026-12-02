---
id: c1eeef18-4fa7-45c6-b4cd-2011b8871202
document_type: ants-entrypoint
title: Hormiguitas de exploración incremental Softly
status: designed
authority: gAto
custody: Softly
---
# Ants — Exploración incremental de Softly

Dos agentes individuales especializados, basados en la abstracción posterior de Inose (`docs/architecture/agent-individual-specialization-model.md`), no en el molde universal obsoleto.

- [Ant-Ashe](Ant-Ashe/AGENT.md): cartografía estructural, arquitectura y relaciones.
- [Ant-Briar](Ant-Briar/AGENT.md): curaduría documental, coherencia, procedencia y trazabilidad.

Cada una recibe **una tarea integral persistente** y dos checkpoints:
- `CHECKPOINT.md`: continuidad de identidad y mandato.
- `TASK-CHECKPOINT.md`: cursor, cobertura, último y próximo lote.

Recorren el repositorio completo dentro de la definición de su tarea, producen entregables analíticos y usan checkpoints como huellas de continuidad, no como fases ni pausas. No modifican fuentes examinadas.

gAto abre un hilo por hormiguita y entrega el enlace a su `TASK.md`. Los archivos son señales estigmergicas, no runtime: no despiertan una sesión ni garantizan ejecución continua en segundo plano. Cada invocación autorizada avanza hasta el límite práctico y deja el siguiente paso verificable.
