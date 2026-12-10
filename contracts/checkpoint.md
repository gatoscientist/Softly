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

## Persistencia proporcional y continuidad estigmérgica

La ausencia de un checkpoint previo no impide que una Ant comience una TASK. El checkpoint se crea o actualiza cuando existe una necesidad real de continuidad y un destino de escritura autorizado.

Actualizar este documento cuando cambie materialmente:
- el punto desde el cual debe retomarse el trabajo;
- una decisión vigente que afecte la siguiente acción;
- un bloqueo o dependencia que realmente impida continuar;
- la próxima acción habilitada;
- la preparación para una pausa, relevo o nueva sesión.

No registrar cada acción trivial ni convertir el checkpoint en una bitácora cronológica. La TASK mantiene el estado, las transiciones y los bloqueos del encargo. El checkpoint conserva el contexto mínimo para continuar y enlaza la TASK correspondiente sin copiar su estado.

Cuando corresponda, la Ant mantiene su propia ficha en Atlas con referencias a identidad, TASK, checkpoint, entrega, rama activa y PR asociado. Atlas inspecciona ramas activas y PRs abiertos vinculados a TASK en curso, además de main cuando corresponda; escanear solo main dejaría invisibles señales previas al merge. Atlas solo descubre y señala huellas documentales: no es runtime, supervisor, monitor en vivo, autorizador ni agente de reasignación. Atlas recibe señales materiales y permite descubrir relaciones y trabajo publicado; no es runtime, supervisor ni fuente de autorización. La ficha de Atlas enlaza las fuentes y declara la fecha/evidencia de actualización, sin duplicar el contenido ni afirmar actividad en vivo.

La falta de antecedentes secundarios se resuelve durante el trabajo y no bloquea la continuidad. Registrar en este checkpoint solo la incertidumbre o referencia que sea útil para la siguiente acción.

## Continuidad después de la aceptación de una TASK

Cuando una TASK pasa a `accepted`, el checkpoint deja de ser fuente de continuidad para ese encargo. La TASK aceptada conserva su estado y evidencia en su propio documento.

Esto no implica eliminar el checkpoint ni declararlo globalmente obsoleto. Si conserva continuidad vigente de la identidad u otros trabajos, debe mantenerse y actualizarse según corresponda. Si ya no contiene continuidad vigente, puede archivarse conforme a las prácticas documentales aplicables.

No se requiere reconciliación posterior de una TASK aceptada ni una copia de su estado en el checkpoint.

El checkpoint es una señal compacta, no una bitácora ni un resumen cronológico. Mantenerlo breve y reemplazar información de continuidad obsoleta en vez de acumular historia.


## Regla de inicio Ants v2

El checkpoint no participa como gate de activación. Para iniciar basta confirmar identidad, mandato y al menos un destino de persistencia utilizable. Si no existe checkpoint, la Ant puede comenzar y crear/actualizar este artefacto cuando sea necesario y esté autorizado. El estado de la TASK nunca se replica aquí.


## Recuperación aislada y exclusividad

El checkpoint debe permitir reconstruir continuidad sin depender del historial de conversación. Para probar recuperación, detener la ejecución anterior y abrir una sesión nueva y limpia, entregando únicamente la TASK, su rama y el último checkpoint persistido. No entregar resúmenes, mensajes ni contexto de la sesión anterior. La nueva instancia verifica que su asignación/lease es la vigente antes de continuar.

La recuperación solo ocurre por decisión de la Identidad Mayor propietaria, registrada en la TASK con instancia anterior y nueva, fecha/hora, motivo, lease vigente y checkpoint base. La instancia sustituida no puede reanudar automáticamente. Una TASK tiene un solo ejecutor activo.
