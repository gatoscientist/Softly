---
document_type: research-incident
id: "INC-2026-12-02-ORIANNNA-CHECKPOINT-STATE-HISTORY"
status: registered
created_at: "2026-12-02"
scope: "Softly / continuidad documental de agentes"
---

# Incidencia de diseño: estado vigente y huella histórica mezclados en el checkpoint de Orianna

## Naturaleza

Incidencia de diseño documental observada al cristalizar a Orianna. No es una falta individual, una deuda operativa ni un motivo para reabrir TASK-003.

## Observación comprobada

En `gatoscientist/OLD/Ants/Orianna/CHECKPOINT.md` conviven:

- registros históricos de ejecución que mantienen TASK-003 como `in_progress`, describen cobertura semántica parcial y proponen continuar leyendo unidades;
- una resolución posterior, explícita y autorizada por el gAto, que marca TASK-003 `ready` y registra una exención concreta de revisión.

La TASK y el entregable también registran `ready` por mandato. El cierre es válido dentro de la autoridad del gAto. La cobertura semántica parcial sigue siendo un hecho distinto y no se transforma en cobertura completa por el cambio de estado.

## Incidencia de diseño

El checkpoint funciona simultáneamente como síntesis de estado y acumulación de historia, pero no marca suficientemente la precedencia operativa entre:
- estado vigente;
- historial de ejecución;
- instrucciones y próximas acciones supersedidas;
- mandato que cambia el cierre;
- límites de cobertura que continúan siendo verdaderos, aunque ya no bloqueen el estado autorizado.

Por eso un lector puede interpretar texto histórico como instrucción vigente o leer la contradicción como un cierre defectuoso, cuando la distinción correcta es: cierre por mandato válido + historia conservada + incidencia de diseño registrada.

## Qué no hacer

- No borrar ni armonizar retrospectivamente las notas históricas.
- No atribuir la incidencia a Orianna como error personal.
- No reabrir TASK-003 ni convertir la cobertura parcial en deuda activa.
- No obligar a la próxima sesión a leer el hilo completo.
- No confundir `ready` con aceptación del gAto o con completitud semántica del corpus.

## Aprendizaje para futuras hormiguitas

Diseñar checkpoints que mantengan la historia consultable, pero expongan sin ambigüedad el estado vigente y la acción habilitada. La mejora debe preservar las huellas originales y permitir estudiar cómo una instrucción deja de ser operativa sin desaparecer del registro.

La solución de diseño queda para investigación y evolución posterior. Esta incidencia no autoriza por sí sola a cambiar contratos o plantillas.

## Relación con Orianna

Orianna deja esta incidencia como parte de su cristalización: su trabajo produjo cartografía y, en su cierre, una observación útil sobre la arquitectura documental. Se conserva como conocimiento emergente, no como mancha que limpiar.
