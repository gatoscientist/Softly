# Contratos y plantillas operativas de Softly 1.1

Esta es la única ruta canónica para las plantillas de las cuatro clases físicas de artefactos operativos. No se crean moldes paralelos por agente, canal o fase.

| Clase | Plantilla |
|---|---|
| Paquete | [paquete.md](paquete.md) |
| Tarea | [tarea.md](tarea.md) |
| Entregable | [entregable.md](entregable.md) |
| Checkpoint | [checkpoint.md](checkpoint.md) |

## Arquitectura y ortogonalidad de contratos

Las cuatro plantillas representan funciones documentales distintas. No son documentos intercambiables ni mantienen copias paralelas del mismo estado.

| Artefacto | Función exclusiva |
|---|---|
| Paquete | Define la Ant, su procedencia, autoridad, propiedad operacional, custodia, permisos e interfaces. |
| Tarea (TASK) | Define el encargo y es su única Fuente Única de Verdad (SSOT) de estado y ciclo de vida. |
| Entregable | Contiene el resultado producido, su evidencia y la interfaz estándar de handoff. |
| Checkpoint | Conserva continuidad operacional de la identidad y de trabajos vigentes, sin replicar estados de TASK. |

### Reglas comunes

- `operational_owner` identifica a la Identidad Mayor responsable de encuadrar, asignar, mantener la continuidad, integrar y recibir los resultados de una Ant.
- `operational_owner` es independiente de `created_by`, `packaged_by`, `authority` y `custody`. Ninguno de esos campos permite inferirlo.
- La ejecución en un territorio anfitrión no transfiere propiedad operacional ni autoridad sobre la Ant.
- Una transferencia de propiedad operacional requiere aceptación explícita de la nueva propietaria, autorización correspondiente y registro verificable.
- La TASK es la única fuente del estado del encargo. Los demás artefactos remiten a ella cuando necesitan consultar ese estado.
- La aceptación de una TASK se registra en una escritura coherente de la propia TASK, con referencia de entrega y evidencia verificable.
- El entregable aceptado es inmutable. Las correcciones producen una nueva versión o entrega trazable.
- El handoff estandariza la interfaz de entrega; su campo `acceptance` está reservado a la autoridad aceptante y no crea un estado paralelo.
- El checkpoint conserva continuidad de identidad y otros trabajos vigentes. Al aceptarse una TASK, deja de ser fuente de continuidad para ese encargo, pero no necesariamente se elimina ni archiva.

## Compatibilidad histórica y migración gradual

La adopción de estas reglas es incremental. La actualización de las plantillas no invalida artefactos históricos ni exige reescribirlos para ajustarlos al formato nuevo.

- Se conservan UUID, procedencia, referencias e historial existentes.
- Los paquetes históricos incompletos no se consideran inválidos retroactivamente. `operational_owner` debe verificarse antes de declarar activa una Ant bajo el contrato actualizado.
- No se infiere `operational_owner` desde creador, empaquetador, autoridad, custodia, responsable de tarea o territorio anfitrión.
- Las TASK nuevas utilizan el conjunto de estados canónicos definido en `tarea.md`. Los estados históricos, incluido `accepted_by_requester`, conservan su trazabilidad y no se reescriben retroactivamente.
- Las entregas aceptadas históricas permanecen intactas. Las correcciones posteriores se registran como nuevas versiones o entregas.
- Los checkpoints existentes se conservan cuando contienen continuidad vigente de la identidad u otros trabajos. No se exige reconciliar retroactivamente checkpoints de TASK aceptadas.
- Los campos nuevos se incorporan a objetos existentes solo después de verificar su identidad, procedencia, autoridad y aplicabilidad.

La migración debe realizarse por objeto y de forma verificable. La falta de información se registra como pendiente; no se resuelve mediante inferencias ni mediante la creación de estados o identidades ficticias.

## Regla común de identidad

Todo objeto creado en ESS recibe su propio UUID. Esta regla se aplica a paquetes, tareas, entregables, checkpoints y también a instancias de clases nuevas o todavía no reconocidas. El reconocimiento previo de una clase no es requisito para crear ni identificar una instancia.

- El UUID identifica al objeto, no su nombre, clase, categoría ni ubicación.
- Cada objeto recibe un UUID distinto. No se deriva de nombres, rutas, clases ni contenido.
- Usar UUID versión 4, generado con una fuente aleatoria criptográficamente segura.
- Representar el UUID en formato canónico de 36 caracteres, con guiones y letras minúsculas.
- Declarar el identificador en el campo `id` existente. No crear un campo paralelo `handle`.
- Mover o renombrar un objeto no cambia su UUID.
- Las referencias entre objetos apuntan al UUID del objeto referido.
- Una copia que se registra como objeto nuevo recibe un UUID propio.
- No inventar ni reutilizar identificadores si el entorno no dispone de un generador compatible. La creación debe esperar hasta poder generar uno válido.
- La unicidad es una regla operativa; UUID v4 hace las colisiones extraordinariamente improbables, pero no constituye una imposibilidad matemática.

La generación es local y distribuida: no requiere coordinador central. La generación del UUID y la localización o resolución posterior del objeto son responsabilidades distintas.

## Regla común de artefactos operativos

Todo artefacto operativo debe dejar claro, según corresponda: identificador, propósito, estado, responsable, autoridad, procedencia, referencias y acción siguiente. Usa solo los campos pertinentes; no rellenes campos vacíos con burocracia.

La tarea es la unidad canónica. Asignación, handoff, bloqueo, entrega y aceptación se expresan en su ciclo de vida. La evidencia acompaña al entregable. Los commits de GitHub aportan trazabilidad y no forman una quinta clase.

Estas plantillas materializan los acuerdos de Softly-S2-3 y Katarina-S2-3. Cualquier ampliación requiere una necesidad demostrable y no debe reintroducir buzones `*say/`, inbox/outbox físicos ni expedientes por microdecisión.
