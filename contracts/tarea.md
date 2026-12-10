# Plantilla — Tarea

```yaml
id: "<uuid-v4>"
type: "task"
status: "proposed | ready | in_progress | blocked | delivered | accepted | returned | cancelled"
owner: "<responsable único>"
created_by: "<autor>"
created_under: "<mandato o paquete de origen>"
priority: "low | normal | high | critical"
# Campos requeridos cuando la TASK corresponde a una Ant:
ant_id: "<uuid-ant>"
ant_version: "<semver>"
operational_owner: "<Identidad Mayor propietaria>"
authority: "<instrumento habilitante>"
acceptance_authority: "<identidad o autoridad aceptante>"
repository: "<owner/repository>"
base_ref: "<branch-or-ref>"
snapshot_sha: "<commit-sha, opcional cuando no sea necesario>"
work_branch: "<rama exclusiva de esta TASK>"
last_progress_at: "<ISO-8601; progreso sustantivo verificable>"
execution:
  instance_id: "<instancia ejecutora>"
  lease_expires_at: "<ISO-8601 o criterio de revisión>"
  lease_policy: "<criterio proporcional definido por operational_owner>"
  previous_instance_id: "<instancia reemplazada, si hubo recuperación>"
  recovery_checkpoint: "<último checkpoint verificado, si hubo recuperación>"
mandate_record:
  invoked_by: "<emisor>"
  invoked_at: "<ISO-8601>"
  source: "<prompt o fuente normativa>"
  summary: "<objetivo, alcance, límites y resultado esperado>"
  prompt_artifact: "<ruta/enlace al prompt íntegro, si está persistido>"
  prompt_hash: "<algoritmo:valor, solo si fue calculado>"
# Solo TASK de Ants; completar al iniciar la ejecución:
activation:
  invoked_by: "<gAto o identidad emisora autorizada>"
  invoked_at: "<ISO-8601>"
  identity_id_confirmed: "<ID canónico confirmado>"
  identity_confirmed_at: "<ISO-8601>"
  mandate_confirmed_at: "<ISO-8601>"
  persistence_target_confirmed: "<ruta o destino>"
  persistence_confirmed_at: "<ISO-8601>"
  started_at: "<ISO-8601>"
```

Los campos específicos de Ant identifican el encargo y su marco operacional. No se infieren desde `owner`, `created_by`, `created_under` ni desde el territorio anfitrión. Para encargos que no correspondan a una Ant, estos campos no son obligatorios.

## Mandato
- **Objetivo y resultado esperado:**
- **Autoridad que habilita el trabajo:**
- **Alcance incluido:**
- **Límites y exclusiones:**

## Contexto de trabajo
- **Entradas y fuentes:**
- **Dependencias:**
- **Restricciones y permisos:**
- **Supuestos no críticos:**

## Entrega y aceptación
- **Entregable esperado:**
- **Criterios verificables de aceptación:**
- **Evidencia requerida:**
- **Revisor/autoridad de aceptación:**

## Estado y coordinación
- **Estado actual:**
- **Bloqueos y causa (si existen):**
- **Decisiones relevantes:**
- **Última actualización y responsable:**
- **Siguiente acción habilitada:**

### Invocación e inicio de ejecución (solo TASK de Ants)

La Identidad Mayor propietaria prepara el prompt y lo entrega a gAto. gAto emite la invocación humana a la Ant. La invocación no crea permisos ni amplía el mandato.

El preflight requerido contiene únicamente tres comprobaciones:

1. **Identidad:** el ID solicitado coincide con el ID declarado en la ficha canónica de la Ant. El nombre del archivo no sustituye al ID.
2. **Mandato:** la TASK o el prompt identifica qué hacer, el alcance esencial y el resultado esperado.
3. **Persistencia:** existe al menos un destino concreto y utilizable para registrar el trabajo, normalmente esta TASK y, cuando corresponda, checkpoint y entrega.

La falta de antecedentes, contexto secundario, dependencias no críticas, snapshot opcional o checkpoint previo no bloquea el inicio. La rama de trabajo se declara en la TASK; por defecto cada TASK utiliza una rama exclusiva. La Ant recupera o resuelve esos elementos durante la ejecución y registra incertidumbres cuando corresponda.

Cuando las tres comprobaciones están satisfechas, la Ant completa el bloque activation, registra el inicio y cambia directamente de ready a in_progress. No existe un estado adicional invoked o activated ni se requiere una confirmación intermedia de gAto.

Si falta uno de los tres elementos esenciales, la Ant registra el problema concreto y bloquea solo la parte que realmente no pueda ejecutar. Si puede avanzar válidamente en otra parte del mandato, continúa.

Al iniciar, registra también resumen fiel del mandato, emisor, timestamp, fuente y referencia al prompt íntegro persistido cuando exista. Un hash solo se consigna si fue calculado.

last_progress_at se actualiza ante progreso sustantivo verificable. El lease lo define operational_owner para cada TASK; su vencimiento solo señala posible orfandad. La propietaria confirma recuperación y registra instancia anterior/nueva, timestamp, motivo, lease nuevo y checkpoint base. La instancia sustituida no puede reanudar automáticamente.

La rama de trabajo por defecto es exclusiva por TASK. Los registros se persisten allí y se integran mediante PR o mecanismo equivalente. Escritura directa a main requiere autorización expresa y ausencia de concurrencia conflictiva. Una TASK tiene un único ejecutor activo.

El bloque activation es un registro del evento de invocación y comienzo; no constituye una segunda fuente de estado. El campo superior status sigue siendo la única fuente de verdad del ciclo de vida. Este mecanismo aplica a nuevas TASK de Ants y no exige reescribir tareas históricas.

### Postflight y evidencia de entrega

Antes de cambiar a delivered, la Ant persiste el resultado y registra rutas exactas, rama, commit SHA, PR si existe, artefactos modificados y read-back posterior. Para persistencias no Git se registra evidencia equivalente. delivered no significa aceptada.

Solo acceptance_authority puede cambiar a accepted tras revisar entrega y evidencia. La Ant no puede autoaceptar. No se agregan estados done ni review.

### Estados canónicos y ciclo de vida

Los únicos estados canónicos para nuevas TASK son:

| Estado | Significado |
|---|---|
| `proposed` | Encargo definido, todavía no habilitado para ejecución. |
| `ready` | Mandato y condiciones preparados para invocación. |
| `in_progress` | Preflight satisfactorio y ejecución iniciada. |
| `blocked` | Existe una condición concreta que impide continuar. |
| `delivered` | Entrega publicada y referenciada en la TASK. |
| `accepted` | Entrega verificada y aceptada por la autoridad correspondiente. |
| `returned` | Trabajo devuelto con observaciones y acción requerida. |
| `cancelled` | Encargo cancelado por autoridad competente. |

Flujo ordinario:

```text
proposed -> ready -> in_progress <-> blocked -> delivered
                                                    |
                                           +--------+--------+
                                           v                 v
                                        accepted          returned
                                                             |
                                                             v
                                                         in_progress
```

`cancelled` puede alcanzarse desde cualquier estado mediante una decisión válida de la autoridad competente.

La recepción de una invocación no equivale a `in_progress`. La ejecución comienza cuando se declara un preflight satisfactorio y el inicio efectivo del trabajo.

La aceptación es terminal para esa versión de la TASK. Un trabajo posterior que amplíe el encargo o corrija un resultado aceptado debe conservar la trazabilidad y utilizar una nueva versión o TASK, según corresponda.

### Fuente Única de Verdad (SSOT)

La TASK es la Fuente Única de Verdad del estado y ciclo de vida del encargo.

Todo estado, transición, bloqueo, entrega, devolución, cancelación o aceptación debe poder consultarse en la propia TASK. Ningún paquete, checkpoint, entregable, handoff o registro auxiliar constituye una fuente paralela de estado.

El campo YAML `status` expresa el estado actual confirmado. El historial Git aporta trazabilidad de los cambios, pero no sustituye el estado declarado en la TASK. Cada TASK tiene un solo ejecutor activo; no se permiten escrituras paralelas sobre el mismo documento TASK.

## Cierre de tarea
- **Resultado/entregable enlazado:**
- **Evidencia y verificaciones:**
- **Limitaciones o riesgos residuales:**
- **Decisión:** aceptada / devuelta / cancelada.
- **Responsable de la decisión y fecha:**

### Registro estructurado de cierre

Cuando se acepte o devuelva una TASK, la decisión se registra en un bloque `closure` dentro de la propia TASK. El estado superior `status` y `closure.status` deben ser coherentes.

Ejemplo de cierre aceptado:

```yaml
closure:
  status: "accepted"
  accepted_by: "<identidad-autoridad>"
  accepted_at: "<ISO-8601>"
  delivery:
    path: "<ruta-exacta>"
    commit_sha: "<commit-sha>"
    blob_sha: "<blob-sha-si-disponible>"
  verification:
    method: "read-back"
    verified_at: "<ISO-8601>"
    verified_by: "<identidad-verificadora>"
    evidence: "<referencia-verificable>"
  limitations: []
```

Ejemplo de devolución:

```yaml
closure:
  status: "returned"
  returned_by: "<identidad-autoridad>"
  returned_at: "<ISO-8601>"
  delivery:
    path: "<ruta-exacta>"
    commit_sha: "<commit-sha>"
  observations:
    - id: "RETURN-001"
      description: "<observación>"
      required_action: "<corrección-requerida>"
```

El cierre debe registrarse mediante una única escritura coherente de la TASK. Esa escritura debe incluir simultáneamente el estado final, la referencia exacta de la entrega y la evidencia de verificación o devolución que corresponda.

No se presupone atomicidad entre varios archivos de GitHub. La garantía requerida se limita a la coherencia de la propia TASK: no puede declararse aceptada sin que la referencia de entrega y la evidencia de verificación estén registradas en esa misma versión del documento.

Si falla la escritura, se conserva el último estado confirmado. No se comunica aceptación hasta verificar el resultado persistido mediante read-back.

### Compatibilidad histórica

`accepted_by_requester` fue utilizado por versiones anteriores de esta plantilla. Se conserva exclusivamente para interpretar TASK históricas:

- Las nuevas TASK utilizarán `accepted`.
- `accepted_by_requester` no forma parte del conjunto de estados canónicos nuevos.
- La autoridad de aceptación se identifica mediante `acceptance_authority` y el registro de cierre.
- Las TASK históricas que ya utilicen `accepted_by_requester` conservan su estado y trazabilidad.
- La normalización no reescribe ni invalida aceptaciones históricas.

Una tarea tiene un responsable único en cada estado. Cambios de responsable, estado o prioridad se registran en la propia tarea y en el historial Git; no requieren un buzón ni un archivo de handoff separado.


### Compatibilidad con activación Ants v2

Para nuevas TASK de Ants, el bloque activation documenta quién invocó, cuándo se confirmó identidad, mandato y destino de persistencia, y cuándo comenzó el trabajo. No se agrega invoked ni activated al conjunto de estados. La transición ordinaria es ready -> in_progress una vez satisfechos los tres elementos esenciales. La ausencia de antecedentes secundarios no es causa suficiente para blocked.
