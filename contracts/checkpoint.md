# Plantilla — Checkpoint

```yaml
id: "<uuid-v4>"
version: "<versión del paquete>"
status: "<estado breve de continuidad operacional; no replicar estado de TASK>"
owner: "<responsable>"
updated_at: "<fecha ISO 8601 con zona horaria>"
```

## Función y límites

El checkpoint conserva continuidad operacional de la identidad y de los trabajos que requieren ser retomados.

No es una TASK, no constituye una segunda fuente de verdad y no replica estados, transiciones, bloqueos, entregas ni decisiones de aceptación que pertenecen a las TASK.

El campo `status` describe brevemente la situación de continuidad del checkpoint o de la identidad. No debe utilizarse para reproducir el estado de una TASK concreta.

## Estado actual
Una descripción breve y verificable de lo que está activo ahora.

## Acuerdos vigentes
Solo invariantes y decisiones que cambian la acción presente.

## Tareas y bloqueos relevantes
Enlaces a tareas activas y bloqueos que requieren acción. No duplicar su contenido.

Los enlaces permiten localizar las TASK y consultar en ellas su estado vigente. El checkpoint no mantiene una copia de esos estados.

## Acción habilitada inmediata
Una acción concreta, su responsable y cualquier condición necesaria.

## Límites y fuentes
Qué no está autorizado o qué evidencia falta. Enlaces a fuentes históricas solo si son necesarios para la acción siguiente.

## Continuidad después de la aceptación de una TASK

Cuando una TASK pasa a `accepted`, el checkpoint deja de ser fuente de continuidad para ese encargo. La TASK aceptada conserva su estado y evidencia en su propio documento.

Esto no implica eliminar el checkpoint ni declararlo globalmente obsoleto. Si conserva continuidad vigente de la identidad u otros trabajos, debe mantenerse y actualizarse según corresponda. Si ya no contiene continuidad vigente, puede archivarse conforme a las prácticas documentales aplicables.

No se requiere reconciliación posterior de una TASK aceptada ni una copia de su estado en el checkpoint.

El checkpoint es una señal compacta, no una bitácora ni un resumen cronológico. Mantenerlo breve y reemplazar información de continuidad obsoleta en vez de acumular historia.
