---
id: c1eeef18-4fa7-45c6-b4cd-2011b8871202
document_type: ants-entrypoint
title: Hormiguitas de recorrido integral Softly
status: designed
authority: gAto
custody: Softly
---
# Ants — Tareas integrales de recorrido Softly

Dos agentes individuales especializados, basados en la abstracción posterior de Inose (`docs/architecture/agent-individual-specialization-model.md`), no en el molde universal obsoleto.

- [Ant-Ashe](Ant-Ashe/AGENT.md): cartografía estructural, arquitectura y relaciones.
- [Ant-Briar](Ant-Briar/AGENT.md): curaduría documental, coherencia, procedencia y trazabilidad.

Cada una recibe **una tarea integral persistente** y dos checkpoints:
- `CHECKPOINT.md`: continuidad de identidad y mandato.
- `TASK-CHECKPOINT.md`: cobertura, evidencia y estado de la tarea integral.

Recorren el repositorio completo dentro de la definición de su tarea, producen entregables analíticos y usan checkpoints como huellas de continuidad, no como fases ni pausas. No modifican fuentes examinadas.

gAto abre un hilo por hormiguita y entrega el enlace a su `TASK.md`. Cada definición de tarea exige completar el recorrido del repositorio y sus entregables de una vez. Los checkpoints son huellas estigmergicas dentro de la interacción: no son fases ni pausas, y no existe un runtime externo que las despierte. Si una ejecución se interrumpe antes del cierre, se registra como una incidencia de ejecución o de definición que debe estudiarse, no como cumplimiento normal.
