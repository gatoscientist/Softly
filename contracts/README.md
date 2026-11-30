# Contratos y plantillas operativas de Softly 1.1

Esta es la única ruta canónica para las plantillas de las cuatro clases físicas de artefactos operativos. No se crean moldes paralelos por agente, canal o fase.

| Clase | Plantilla |
|---|---|
| Paquete | [paquete.md](paquete.md) |
| Tarea | [tarea.md](tarea.md) |
| Entregable | [entregable.md](entregable.md) |
| Checkpoint | [checkpoint.md](checkpoint.md) |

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
