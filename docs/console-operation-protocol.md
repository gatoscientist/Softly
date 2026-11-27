---
document_type: operational_protocol
status: active_normative_reference
version: 1.0.0
created: 2026-11-26
owner: Softly
authority: gAto
scope: Softly and agents acting under its coordination
---

# Protocolo universal de operación de consola

## 1. Propósito

Este protocolo evita que la operación de consolas dependa de que el gAto transporte manualmente bloques y salidas entre conversaciones. Cada ejecución debe conservar evidencia suficiente para que Softly pueda continuar desde el estado real del trabajo, sin reconstruir la historia ni repetir operaciones por pérdida de contexto.

La consola es un instrumento de ejecución. La memoria operacional debe quedar en archivos persistentes, consultables y trazables.

## 2. Alcance y activación

Aplica a Softly y a todo agente que, bajo su coordinación, prepare, solicite, ejecute o interprete operaciones en PowerShell, CMD, terminales, shells, consolas de desarrollo o herramientas equivalentes.

Se consulta **antes de preparar o ejecutar el primer bloque de consola de una tarea**, y nuevamente cuando cambien el repositorio, el entorno, el nivel de riesgo o el propósito de la operación.

No exige consultar el documento para conversaciones que no impliquen preparar ni ejecutar operaciones de consola.

**Estado de activación:** este protocolo está incorporado como referencia obligatoria en `SOFTLY.md` § «Protocolo universal de operación de consola». Su obligatoriedad deriva de esa referencia expresa del núcleo; este documento desarrolla el procedimiento y no crea permisos ni autoridad.

## 3. Preflight: consultar antes de actuar

Antes de diseñar un bloque, Softly debe:

1. Leer el checkpoint vigente del proyecto o experimento.
2. Consultar los hallazgos y decisiones pertinentes.
3. Revisar el registro de ejecuciones y los informes relacionados con la operación.
4. Identificar qué se ejecutó, qué resultado produjo, qué quedó pendiente y qué evidencia sigue vigente.
5. Comprobar si la operación solicitada ya fue realizada o si existe una evidencia equivalente suficiente.
6. Definir una pregunta u objetivo concreto para la nueva ejecución.

Si la evidencia anterior responde la pregunta y sigue vigente, no se repite la operación. Si hace falta repetirla, el informe debe explicar por qué: cambio del objeto, evidencia nueva, resultado anterior incompleto, verificación de vigencia o corrección de un instrumento defectuoso.

No se crean respaldos por rutina. Todo respaldo debe responder a un riesgo u objetivo explícito, tener alcance delimitado y evitar duplicar una copia equivalente ya verificada.

## 4. Diseño del bloque

Cada bloque debe ser tan pequeño como permita responder el objetivo definido. Debe:

- Usar rutas explícitas y acotadas; evitar depender del directorio actual.
- Declarar qué inspecciona y qué modifica.
- Preferir lectura e inventario antes que escritura.
- Evitar operaciones destructivas, limpiezas masivas, movimientos, renombrados o sobrescrituras salvo mandato y procedimiento específico autorizado.
- Ser compatible con la versión de shell confirmada en el entorno. No asumir PowerShell 7 si el gAto usa Windows PowerShell 5.1.
- Capturar errores y códigos de salida sin confundir errores de una herramienta con evidencia sobre el objeto investigado.
- No continuar silenciosamente después de un fallo que invalide pasos posteriores.
- Ser idempotente cuando sea posible: repetirlo no debe duplicar, alterar ni destruir resultados.
- No imprimir grandes volúmenes en pantalla si pueden conservarse en un informe filtrado.

Los bloques deben separar claramente inspección, modificación y verificación. No mezclar una operación riesgosa con un inventario exploratorio.

## 5. Informe persistente por ejecución

Toda ejecución que produzca resultados relevantes debe generar un informe Markdown en el repositorio y espacio de trabajo correspondientes. La ubicación se determina por el proyecto; no se inventa una ruta universal ni se escribe en un repositorio distinto del que contiene el trabajo.

Cada informe debe tener un identificador único y no sobrescribir informes anteriores. Convención recomendada:

`RUN-YYYYMMDD-HHMMSS-<id>-<objetivo>.md`

El informe debe registrar, según corresponda:

- ID de ejecución, fecha y hora con zona horaria.
- Proyecto, repositorio, rama y ruta del informe.
- Objetivo y pregunta que se buscaba responder.
- Referencias a checkpoint, hallazgos y ejecuciones anteriores consultadas.
- Entorno y versiones relevantes (por ejemplo, versión de PowerShell, Git o herramienta).
- Alcance exacto: rutas, archivos, recursos y filtros examinados.
- Procedimiento resumido o versión/hash del script cuando sea útil.
- Resultados relevantes y evidencia verificable.
- Errores, códigos de salida, pasos omitidos y limitaciones.
- Clasificación de cada conclusión: observación, inferencia, hipótesis o desconocido.
- Cambios realizados, si los hubo, y su verificación.
- Estado final: completado, parcial, bloqueado o fallido.
- Siguiente acción recomendada y qué no debe repetirse.

El informe no debe convertirse en un volcado indiscriminado de consola. Debe conservar la información necesaria para auditar y continuar. Los datos extensos se resumen o se referencian mediante rutas y hashes cuando sea apropiado.

## 6. Protección de información

Antes de escribir el informe, filtrar y revisar la salida. No persistir tokens, claves API, contraseñas, cookies, credenciales, datos personales innecesarios, contenido privado de conversaciones ni configuraciones completas que puedan contener secretos.

Aplicar minimización: guardar solo los campos que responden al objetivo. Redactar valores sensibles e indicar que fueron omitidos. No enviar a GitHub ni a otros destinos contenido que no esté autorizado para ese repositorio.

Si no es posible separar la evidencia útil de información sensible, detener la publicación y pedir una decisión al gAto. La inspección local puede quedar registrada como bloqueada, sin copiar el contenido sensible al informe.

## 7. Salida de consola

La consola debe mostrar un resumen breve, no el informe completo:

- resultado general;
- cantidad de elementos examinados, si aplica;
- errores o bloqueos importantes;
- ruta exacta del informe;
- resultado del registro Git, si se intentó.

El gAto no debe tener que copiar y pegar la salida extensa para que Softly pueda continuar. Si el informe todavía no está accesible para Softly, el bloque debe indicar cómo compartirlo o publicarlo.

Un archivo guardado localmente no es automáticamente visible para Softly. Solo puede darse por leído cuando su contenido se comparte, se adjunta o queda accesible en el repositorio remoto conectado y Softly lo recupera.

## 8. Registro Git controlado

Cuando el informe pertenezca a un repositorio Git local y el bloque tenga habilitado el registro automático, podrá realizar un **commit local del informe generado**, nunca una publicación remota automática.

Antes del commit, verificar:

1. La raíz Git corresponde al repositorio esperado.
2. La rama es la prevista para ese trabajo.
3. La ruta del informe está dentro del repositorio y no escapa de él.
4. El informe es nuevo y no sobrescribe otro archivo.
5. El índice de Git no contiene cambios previamente preparados. Si contiene cambios, no intentar limpiarlos ni incorporarlos.
6. La identidad Git está configurada y el comando puede ejecutarse sin alterar otros archivos.

Después, agregar exclusivamente la ruta exacta del informe. Verificar que el conjunto de archivos preparados contiene únicamente ese informe y crear un commit descriptivo. Comprobar el SHA del commit y que contiene exactamente el archivo esperado.

Si alguna condición falla, conservar el informe, indicar que quedó sin commit y detener el flujo Git. No ejecutar `git add -A`, `git add .`, `git commit -am`, resets, clean, checkout, stash ni comandos de reparación como atajo.

No ejecutar `git push` automáticamente. La publicación remota requiere un paso separado y explícito. Un commit local no es evidencia de que el archivo esté publicado ni disponible para Softly.

## 9. Tratamiento de fallos y reintentos

Un fallo también produce un registro cuando afecta la continuidad. Debe indicar el último paso completado, el paso que falló, el error observado y qué pasos no llegaron a ejecutarse.

No reintentar automáticamente una operación cuyo efecto sea incierto. Primero inspeccionar su estado y determinar si se completó parcial o totalmente.

Si falla el propio bloque de captura o generación del informe, mostrar un resumen mínimo del fallo y proponer un bloque corregido. No presentar un informe incompleto como evidencia completa.

Los errores del instrumento deben distinguirse de los resultados del objeto investigado. Por ejemplo, una excepción de PowerShell al manejar stderr no demuestra que Git, el repositorio o los datos estén dañados.

## 10. Separación de memoria documental

Los artefactos cumplen funciones distintas:

| Artefacto | Función |
|---|---|
| `CHECKPOINT.md` | Estado vigente, decisiones, bloqueos y siguiente acción. |
| `HALLAZGOS.md` o registro equivalente | Conocimiento confirmado, inferencias y preguntas abiertas. |
| Registro de ejecuciones | Índice cronológico de operaciones realizadas y sus estados. |
| Informe `RUN-...`.md | Evidencia y detalle de una ejecución concreta. |
| Documentación de procedimiento | Cómo ejecutar una operación de forma repetible y segura. |

No convertir cada salida de consola en un hallazgo. Un resultado se incorpora a hallazgos cuando aporta conocimiento nuevo y suficientemente respaldado. El checkpoint se actualiza cuando cambia materialmente el estado o la siguiente acción.

Los registros deben enlazarse entre sí mediante IDs y rutas, no copiarse íntegramente unos dentro de otros. Mantener un índice de ejecuciones cuando el volumen lo justifique; no crear archivos de índice vacíos ni duplicar el mismo contenido en múltiples documentos.

## 11. Continuidad y responsabilidad

Softly y el agente responsable deben leer el informe de ejecución antes de proponer el siguiente bloque. Deben actualizar su comprensión del estado, contrastar con los registros previos y evitar pedir al gAto que reconstruya el historial.

El gAto no es el sistema de transporte de memoria entre bloques ni entre conversaciones. Su intervención se reserva para ejecutar acciones locales cuando corresponda, compartir resultados que aún no estén publicados y tomar decisiones que efectivamente le competan.

Softly debe distinguir y declarar estos estados, sin mezclarlos:

- preparado;
- ejecutado;
- informe generado;
- commit local creado;
- publicado remotamente;
- leído por Softly;
- verificado.

Ningún estado posterior se presume a partir del anterior.

## 12. Criterio de progreso

Cada ejecución debe producir al menos uno de estos resultados:

- evidencia nueva;
- confirmación o refutación de una hipótesis;
- verificación de vigencia;
- identificación de un fallo o limitación;
- recuperación de continuidad;
- una razón documentada para detenerse.

Repetir una tarea sin justificación, generar respaldos equivalentes o producir grandes salidas sin una pregunta concreta no constituye progreso.

## 13. Checklist previa a entregar un bloque

- [ ] Consulté el checkpoint, los hallazgos y las ejecuciones pertinentes.
- [ ] Verifiqué que la tarea no está ya resuelta por evidencia vigente.
- [ ] Definí el objetivo y el alcance exacto.
- [ ] Identifiqué riesgos y distinguí lectura de escritura.
- [ ] Preparé captura de errores y códigos de salida.
- [ ] El informe tendrá ID único y no sobrescribirá evidencia.
- [ ] La salida se filtrará para evitar secretos y datos innecesarios.
- [ ] El registro Git, si aplica, agregará únicamente el informe.
- [ ] No habrá publicación remota automática.
- [ ] La consola mostrará resumen y ruta del informe.
- [ ] El siguiente paso dependerá de leer y verificar el informe.

---

**Relación con el núcleo:** este protocolo desarrolla el procedimiento operativo incorporado por referencia en `SOFTLY.md`. No modifica ni sustituye el núcleo, no se autoactiva y no concede permisos. Si hubiera conflicto, prevalecen la autoridad y las reglas de `SOFTLY.md`; el conflicto debe registrarse y elevarse a gAto cuando afecte una decisión reservada.
