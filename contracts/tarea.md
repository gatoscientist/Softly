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
snapshot_sha: "<commit-sha>"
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

El campo YAML `status` expresa el estado actual confirmado. El historial Git aporta trazabilidad de los cambios, pero no sustituye el estado declarado en la TASK.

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
