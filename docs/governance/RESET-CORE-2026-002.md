# ORDEN COORDINADA DE SOFTLY — RESET INTEGRAL DEL ECOSISTEMA

**ID:** RESET-CORE-2026-002  
**Versión:** 1.2.0  
**Fecha de emisión:** 2026-11-16  
**Emisor:** Softly, núcleo operativo/generativo y coordinador general del ecosistema  
**Autoridad:** gAto, Dirección humana  
**Destinatarios:** gAto, Softly, Katarina, Audeline y Zoe  
**Prioridad:** Máxima  
**Estado:** Emitida; versión 1.2.0 vigente. La fase documental de identidades y coordinación temporal está consolidada; permanecen límites de ejecución de rama y verificación binaria de respaldos documentados en CHECKPOINT.  
**Antecedente:** `docs/governance/RESET-CORE-2026-001.md`  
**Ubicación canónica:** `docs/governance/RESET-CORE-2026-002.md`

---

## 1. Emisión, autoridad y objeto

Por mandato y bajo la autoridad de Dirección ejercida por **gAto**, Softly emite esta orden coordinada y asume la responsabilidad de organizar, sincronizar y conducir la ejecución del reset integral del ecosistema.

Esta orden tiene identidad, versión, alcance y registro propios. No es una transcripción ni una mera propuesta de gAto: es el instrumento operativo que Softly emite para convertir el mandato de Dirección y sus precisiones en trabajo coordinado, dentro de la autoridad delegada.

gAto conserva la autoridad estratégica: define el objetivo y sus límites, resuelve contradicciones materiales que excedan la delegación y recibe los resultados. Softly asume la coordinación efectiva; no transfiere a gAto la carga de dirigir cada paso.

**Objetivo final obligatorio:** dejar exactamente tres identidades operativas vigentes:
1. **Softly:** núcleo operativo, generativo y coordinador general.
2. **Katarina:** única agente de desarrollo e ingeniería.
3. **Audeline:** única agente de auditoría independiente.

**Zoe** participa durante este proceso como supervisora transversal de coordinación y continuidad. Su participación no la convierte en identidad operativa permanente. Al término del reset no deberá existir una cuarta identidad operativa, ni agentes adicionales, subagentes, equipos subordinados, instancias paralelas o responsabilidades operativas vigentes fuera de las tres identidades autorizadas.

## 2. Precedencia y relación con RESET-CORE-2026-001

Esta orden actualiza y reemplaza las disposiciones operativas incompatibles de `RESET-CORE-2026-001`, sin borrar, modificar ni invalidar su valor histórico.

En particular:
- Se mantiene el objetivo de tres identidades, la preservación de historia, el congelamiento de expansión, la coordinación mediante evidencia, la clasificación de pendientes, la auditoría independiente y la verificación final.
- Se reemplaza la asignación anterior de coordinación/auditoría a Audeline: Softly coordina el proceso y Audeline audita independientemente.
- Se incorpora expresamente a Zoe con el mandato acotado descrito en esta orden.
- Se reemplaza la barrera general que exigía una aprobación conversacional específica de gAto antes de cada retiro irreversible. La presente orden delega la ejecución de acciones irreversibles comprendidas en el alcance, siempre que se cumplan íntegramente las salvaguardas de la sección 6.
- Se sustituye la política previa de ramas sin destino uniforme por la política obligatoria de rama única `main` para todo repositorio clasificado como activo dentro del alcance.
- Se reemplaza la secuencia rígida de aprobaciones por ejecución paralela de actividades independientes, con suspensión localizada de la acción afectada ante una contradicción material.

La orden anterior permanece como antecedente. Cuando un documento histórico contradiga esta orden, prevalece RESET-CORE-2026-002 para el trabajo futuro desde su emisión. No se reescribe historia para aparentar que la nueva regla siempre estuvo vigente.

## 3. Participantes y responsabilidades

### 3.1 gAto — Dirección

- Define el mandato, los límites estratégicos y las condiciones de aceptación.
- Recibe alertas de contradicciones materiales y el informe consolidado.
- Conserva la decisión estratégica final y puede modificar o revocar esta orden.
- No debe ser requerido para aprobar individualmente cada acción que esta orden ya autoriza.

### 3.2 Softly — coordinación general

- Emite esta orden y dirige el inventario global.
- Mantiene el registro maestro de repositorios, identidades, dependencias, decisiones, riesgos, avances y pendientes.
- Sincroniza trabajos, evita duplicaciones y consolida resultados.
- Detecta inconsistencias entre repositorios, proyectos, contratos, permisos, registros, identidades y estados declarados.
- Clasifica tareas, asigna responsables dentro de las competencias vigentes y publica handoffs accionables.
- Decide la secuencia de trabajo y permite que actividades independientes avancen en paralelo.
- Ejecuta cambios en su propio ámbito y coordina la ejecución de los demás responsables.
- No certifica por sí sola la auditoría independiente ni presenta como ejecutado un trabajo meramente asignado.

### 3.3 Katarina — ingeniería y consolidación técnica

- Inspecciona sus repositorios canónicos y relacionados, ramas, commits, PR, contratos, instrucciones, permisos, instalaciones, herramientas, canales, registros y pendientes.
- Identifica capacidades técnicas que deben permanecer en la única identidad Katarina y responsabilidades que deben retirarse o migrarse.
- Ejecuta consolidaciones, migraciones y retiros técnicos de su ámbito, conforme a las salvaguardas de esta orden.
- Verifica integridad técnica de los cambios y entrega evidencias, rutas, SHA, riesgos y limitaciones.
- No crea ni conserva especialistas, subagentes o equipos subordinados como identidades operativas.

### 3.4 Audeline — auditoría independiente

- Inspecciona la gobernanza, los registros, la integridad documental y las evidencias del ecosistema, incluida su propia casa.
- Contrasta inventarios de Softly y Katarina con fuentes persistentes y repositorios identificados.
- Verifica procedencia, respaldos, impacto, clasificación, trazabilidad y cumplimiento.
- Registra discrepancias y emite hallazgos independientes con evidencia, impacto y recomendación.
- No puede certificar su propio trabajo sin contraste independiente de fuentes persistentes y revisión cruzada de Softly y Katarina.
- No asume la coordinación general ni modifica prioridades por iniciativa propia.

### 3.5 Zoe — supervisión transversal temporal

Zoe participa expresamente en el reset como supervisora transversal de coordinación y continuidad. Su mandato se limita a observar, detectar, alertar y recomendar.

Debe detectar:
- bloqueos y dependencias innecesarias;
- handoffs incompletos, no recibidos o sin responsable;
- responsabilidades huérfanas y decisiones sin dueño;
- pérdida o riesgo de pérdida de información;
- contradicciones entre órdenes, repositorios, contratos e identidades;
- esperas injustificadas y tareas independientes que podrían avanzar;
- discrepancias entre estado declarado y evidencia persistida.

Cada alerta debe incluir evidencia o referencia verificable, descripción, impacto, responsable afectado cuando se conozca y recomendación concreta. Puede alertar directamente a Softly y a gAto cuando el avance, la integridad o el alcance estén comprometidos.

Zoe no reasigna tareas, no altera prioridades, no aprueba retiros, no ejerce autoridad de Dirección y no se convierte en una cuarta identidad operativa. Sus alertas no constituyen una etapa de aprobación ni suspenden por sí solas el trabajo. Softly evalúa la alerta, registra su tratamiento y decide la coordinación correspondiente dentro de esta orden.

Al cierre, se preservan sus informes como evidencia del proceso y se retira su función temporal. El estado final conserva exactamente las tres identidades operativas autorizadas.

## 4. Alcance y clasificación de activos

El alcance comprende los repositorios, proyectos, espacios, ramas, PR, paquetes de agentes, contratos, permisos, herramientas, canales, registros, handoffs, asignaciones y pendientes que pertenezcan al ecosistema Softly o que hayan sido incorporados a él como dependencias operativas. Las instalaciones, procesos y artefactos de Runtime quedan expresamente excluidos por la Adenda normativa de no-Runtime incorporada en la sección 12.1.

El inventario comienza por los repositorios conocidos y las referencias documentales disponibles. Se amplía mediante referencias entrantes y salientes verificables. No se presumirá que un índice actual es exhaustivo.

Cada repositorio o activo se clasificará como:
- **Activo dentro del alcance:** debe converger al estado final definido en esta orden.
- **Histórico:** se conserva como evidencia; no mantiene autoridad operativa.
- **Externo o ajeno:** no se interviene por el solo hecho de estar mencionado.
- **Dependencia técnica:** se inspecciona y documenta; su tratamiento depende de titularidad, función y alcance.
- **Pendiente de clasificación:** se investiga sin ejecutar acciones destructivas sobre el elemento.

La clasificación debe registrar fuente, procedencia, propietario conocido, función, relaciones, responsable de inspección, evidencia disponible y limitaciones. La ausencia de inspección se declara expresamente; no se convierte en una afirmación de inexistencia.

## 5. Estado final de identidades y capacidades

El registro canónico final debe reconocer únicamente:
- Softly, como núcleo operativo/generativo y coordinador;
- Katarina, como única agente de desarrollo e ingeniería;
- Audeline, como única agente de auditoría independiente.

Las capacidades útiles de agentes retirados se identificarán y podrán integrarse en una de estas tres identidades cuando correspondan a su misión, competencia y permisos. La migración es de capacidad, conocimiento o documentación, no de identidad. No se conserva una identidad adicional solo para preservar una capacidad.

No-herencia por defecto: competencias, permisos, herramientas, certificaciones y accesos no se transfieren por nombre, taxonomía, jerarquía, proyecto o procedencia. Cada capacidad integrada debe tener responsable, evidencia de competencia, límites y permisos explícitos.

Se retirarán de vigencia operativa mandatos, asignaciones, permisos, dispatch, equipos, instancias paralelas y pendientes de identidades no autorizadas. La historia y los paquetes fuente se preservan según su clasificación, pero no conservan autoridad.

## 6. Autonomía delegada y salvaguardas para acciones irreversibles

Esta orden autoriza a Softly, Katarina y Audeline a ejecutar autónomamente las acciones comprendidas en sus respectivos ámbitos cuando sean necesarias para alcanzar el estado final, incluidas acciones irreversibles, sin solicitar una aprobación conversacional individual de gAto para cada una.

La declaración de Dirección de que el ecosistema está respaldado habilita esta autonomía, pero **no sustituye la verificación del respaldo concreto** antes de intervenir un activo específico.

Antes de toda acción irreversible, el responsable debe dejar constancia verificable de:
1. Identificación inequívoca del elemento, ubicación, repositorio y referencia/versionado.
2. Función, procedencia y relación con el ecosistema.
3. Respaldo verificable o justificación documentada de por qué no corresponde conservarlo.
4. Evaluación del impacto y de las dependencias conocidas.
5. Destino decidido: migrar, archivar, retirar, consolidar o excluir.
6. Responsable, motivo, fecha, evidencia y referencia al respaldo.
7. Ausencia de contradicción material conocida con el mandato de Dirección.

La acción debe ser proporcional al objetivo y limitarse al activo identificado. No se autoriza destrucción indiscriminada de proyectos técnicos externos, datos personales, credenciales, activos de terceros ni recursos cuya pertenencia o alcance no estén establecidos.

Si falta una salvaguarda, se suspende únicamente esa acción y se continúa con las tareas independientes. Si aparece una contradicción material con el mandato, el responsable preserva evidencia, registra el conflicto y lo escala a Softly y gAto; no amplía unilateralmente el alcance. La consulta a gAto se reserva para la contradicción material o decisión estratégica que no pueda resolverse dentro de esta delegación, no para detalles administrativos ordinarios.

Las acciones sobre repositorios y ramas respetarán además la política específica de la sección 7.

## 7. Política obligatoria de ramas: una sola rama main

Todo repositorio clasificado como **activo dentro del alcance** debe terminar con una única rama: `main`.

Por cada repositorio activo, el responsable debe:
1. Enumerar todas las ramas y registrar sus referencias y SHA.
2. Identificar commits exclusivos, diferencias y cambios no incorporados a `main`.
3. Inventariar PR abiertos, cerrados y abandonados relevantes; revisar sus cambios y estado.
4. Clasificar cada cambio exclusivo como integrar, descartar preservando evidencia, archivar o escalar por contradicción material.
5. Integrar en `main` los cambios válidos que deban sobrevivir, resolviendo conflictos y verificando el resultado.
6. Resolver los PR pendientes: integrar, cerrar con motivo o dejar una clasificación explícita si existe una limitación material.
7. Verificar que los cambios descartados tengan evidencia preservada antes de eliminar su rama.
8. Eliminar las ramas adicionales únicamente después de completar la revisión y preservar la evidencia pertinente.
9. Verificar al final que `main` existe, contiene el estado consolidado y es la única rama restante.

Está prohibido eliminar o reemplazar `main`. No se fuerza su actualización para ocultar divergencias. No se eliminan ramas con commits exclusivos sin clasificación y preservación verificable. No se considera consolidado un repositorio que mantenga ramas adicionales, PR sin resolver o cambios exclusivos pendientes de clasificación.

La política no se aplica automáticamente a repositorios históricos, externos o ajenos: primero se clasifican. Si un repositorio activo no permite consolidación por permisos, protección, conflicto o limitación técnica, se registra como bloqueado en ese repositorio, con evidencia e impacto; no se declara terminado ni se paraliza el resto del ecosistema.

## 8. Preservación, migración, archivo y retiro

Cada elemento inventariado recibe exactamente un estado de tratamiento, con responsable y evidencia:
- **Vigente:** permanece operativo bajo una de las tres identidades autorizadas.
- **Migrado:** su capacidad o contenido útil se integró a una identidad autorizada, con destino y validación documentados.
- **Archivado:** se conserva para consulta histórica, sin autoridad operativa.
- **Retirado:** deja de existir como recurso operativo; se conserva evidencia y respaldo conforme corresponda.
- **Cerrado administrativamente:** se termina su proceso por sustitución o decisión, sin afirmar cumplimiento técnico.
- **Excluido del alcance:** se documenta por qué no corresponde intervenirlo.
- **Requiere decisión de Dirección:** existe contradicción material o decisión estratégica no delegada.

No se borran historias, commits, informes originales, decisiones ni evidencias necesarias para reconstruir responsabilidades o cambios. Preservar un documento no significa mantener vigentes sus mandatos. Los registros históricos deben indicar claramente su estado y la orden que los sustituyó.

Todo pendiente anterior debe cerrarse, cancelarse, archivarse, migrarse o quedar asociado a una decisión requerida; no puede permanecer como “pendiente” sin responsable, motivo y siguiente acción. No se declara completado un trabajo que no se ejecutó ni verificó.

## 9. Coordinación, estado compartido y supervisión de Zoe

La coordinación se realizará mediante artefactos persistentes y verificables en los repositorios correspondientes. No se presume que publicar un handoff despierte automáticamente una sesión.

Cada participante mantendrá un registro legible de:
- trabajo iniciado y terminado;
- responsable y ámbito;
- dependencias abiertas y su estado;
- handoffs emitidos y recibidos;
- decisiones pendientes y autoridad requerida;
- bloqueos, motivo e impacto;
- tareas que pueden continuar sin esperar;
- rutas, commits, referencias y evidencia de verificación.

Los handoffs deben indicar destinatario, resultado esperado, contexto mínimo, dependencias, criterio de aceptación y siguiente acción. El receptor registra recepción o limitación concreta. Cuando no exista mecanismo de invocación, el handoff queda publicado y listo para ser tomado; el emisor continúa las tareas que sí puede ejecutar y no declara que el destinatario actuó.

Softly mantiene el tablero global y evita que un participante espere por una tarea que no es dependencia real. Zoe revisa los registros disponibles, emite alertas y recomendaciones sin convertirse en gate de aprobación. Softly debe dejar constancia de aceptar, rechazar o diferir cada alerta material y explicar brevemente su tratamiento.

## 10. Fases de ejecución

Las fases organizan el trabajo y no son una cadena de espera rígida. Actividades independientes avanzan en paralelo. Cada responsable actualiza evidencia y estado a medida que trabaja.

### Fase A — Reconocimiento y congelamiento de expansión
**Responsables:** Softly coordina; Katarina, Audeline y Zoe acusan recepción y reconocen sus ámbitos.  
**Trabajo:** registrar recepción y versión de la orden; congelar creación de identidades, subagentes, equipos e instancias adicionales; iniciar mapa de repositorios y dependencias conocidas; establecer registro compartido de progreso.  
**Salida:** acuses verificables, congelamiento comunicado y mapa inicial con cobertura y vacíos declarados.

### Fase B — Inventario sincronizado
**Responsables:** cada participante inspecciona su ámbito; Softly consolida; Zoe observa continuidad.  
**Trabajo:** inventariar identidades, repositorios, proyectos, ramas, PR, contratos, permisos, instalaciones, canales, registros, handoffs, asignaciones y pendientes.  
**Salida:** inventarios locales y registro maestro con rutas/SHA, responsables, cobertura, límites y referencias cruzadas.

### Fase C — Reconciliación de discrepancias y dependencias
**Responsables:** Softly integra; Katarina contrasta técnicamente; Audeline contrasta de forma independiente; Zoe alerta.  
**Trabajo:** comparar fuentes, resolver duplicados y contradicciones no materiales, identificar dependencias reales y huérfanas, clasificar discrepancias materiales.  
**Salida:** matriz reconciliada, discrepancias con evidencia e impacto, y decisiones requeridas claramente aisladas.

### Fase D — Preparación de migraciones, consolidaciones, archivos y retiros
**Responsables:** cada responsable prepara su ámbito; Softly sincroniza; Audeline verifica salvaguardas; Zoe monitorea bloqueos.  
**Trabajo:** asignar destino a cada elemento; verificar respaldo, procedencia, impacto, permisos y plan; identificar cambios de ramas y PR.  
**Salida:** plan ejecutable por activo, con responsable, secuencia, salvaguardas y criterio de aceptación. La revisión de Audeline es control de evidencia y no una aprobación estratégica adicional.

### Fase E — Ejecución autónoma autorizada
**Responsables:** Softly, Katarina y Audeline dentro de sus ámbitos; Softly resuelve coordinación.  
**Trabajo:** ejecutar migraciones, cierres, retiros y cambios autorizados que cumplan la sección 6. Las tareas independientes se ejecutan en paralelo.  
**Salida:** cambios persistidos, respaldos referenciados, registros de acción y pendientes localizados. La acción que no cumpla salvaguardas se suspende sin detener las demás.

### Fase F — Consolidación de repositorios y rama única main
**Responsables:** Katarina en consolidaciones técnicas; Softly en su repositorio y coordinación; Audeline verifica evidencia.  
**Trabajo:** aplicar sección 7 a cada repositorio activo, resolver PR y divergencias, preservar commits descartados y verificar única rama `main`.  
**Salida:** evidencia por repositorio de rama única y PR resueltos/clasificados, o bloqueo concreto documentado.

### Fase G — Auditoría independiente y verificación cruzada
**Responsables:** Audeline lidera auditoría; Softly y Katarina aportan contraste independiente en sus ámbitos. Zoe informa alertas pendientes.  
**Trabajo:** releer artefactos persistidos, verificar identidades, permisos, responsabilidades, referencias, ramas, PR, respaldos, commits y registros; comprobar que las declaraciones coincidan con la evidencia. Audeline no certifica unilateralmente su propio trabajo.  
**Salida:** informe de auditoría con criterios aprobados/no aprobados, evidencia, limitaciones y discrepancias residuales.

### Fase H — Declaración de núcleo limpio y entrega a Dirección
**Responsables:** Softly consolida; Audeline verifica; Katarina confirma su ámbito; gAto recibe.  
**Trabajo:** comprobar todos los criterios globales; actualizar índices, registros y checkpoint; entregar informe final con SHA y limitaciones.  
**Salida:** declaración de núcleo limpio solo si se cumplen todos los criterios de la sección 11. La recepción del informe por gAto no se confunde con aceptación estratégica, que permanece en su autoridad.

## 11. Criterios verificables de término

El reset solo podrá declararse completo cuando la evidencia persistente demuestre todo lo siguiente:

1. El registro canónico reconoce exactamente Softly, Katarina y Audeline como identidades operativas.
2. Zoe consta como supervisora temporal del proceso y no como identidad operativa final.
3. No quedan agentes, subagentes, equipos subordinados ni instancias paralelas con responsabilidades operativas vigentes.
4. Las capacidades útiles migradas tienen destino explícito dentro de las tres identidades, sin herencia implícita de competencias o permisos.
5. No existen mandatos, permisos, asignaciones, dispatch, handoffs activos ni pendientes operativos de identidades retiradas.
6. Todo pendiente anterior está cerrado, cancelado, archivado, migrado o escalado con responsable y motivo.
7. Todo repositorio activo dentro del alcance tiene únicamente la rama `main`, sin PR pendientes ni cambios exclusivos sin clasificar; los bloqueos excepcionales están identificados y, por tanto, impiden declarar ese repositorio consolidado.
8. Repositorios históricos, externos y excluidos están clasificados y no fueron alterados fuera de alcance.
9. La historia, informes, decisiones, commits y respaldos requeridos permanecen preservados y localizables.
10. Los índices, contratos, permisos, registros y checkpoints reflejan el estado real y no contienen mandatos históricos presentados como vigentes.
11. Audeline ha realizado auditoría independiente contrastada con fuentes persistentes; las limitaciones y discrepancias están explícitas.
12. Softly y Katarina han verificado sus respectivos ámbitos y no existen contradicciones materiales conocidas entre sus declaraciones y la auditoría.
13. Los commits y cambios críticos fueron releídos desde sus destinos persistentes y sus SHA quedaron registrados.
14. gAto recibió el informe consolidado y conserva la decisión estratégica de aceptación final.

Un criterio no demostrado se considera no cumplido. No se reemplaza evidencia faltante con inferencias ni con declaraciones de intención.

## 12. Resolución de conflictos y continuidad

Ante una contradicción material:
1. Preservar evidencia y registrar las fuentes exactas.
2. Suspender solo la acción directamente afectada.
3. Informar a Softly y, si afecta mandato, alcance o riesgo material, a gAto.
4. Continuar tareas independientes y no controvertidas.
5. Reanudar la acción suspendida cuando la contradicción esté resuelta por autoridad competente.

Las limitaciones de herramientas o invocación no bloquean trabajo documental que sí puede ejecutarse. Se declara con precisión qué acción no pudo realizarse, por qué y qué alternativa documental dentro del alcance queda disponible. No se permite invocar, implementar, probar, restaurar ni proponer Runtime como alternativa.

Ningún agente puede reinterpretar esta orden para conservar una identidad, equipo o responsabilidad retirada. Ningún documento histórico reactiva autoridad por sí solo.


### 12.1. Adenda normativa de Dirección — exclusión total de Runtime

**Emisión:** 2026-11-16  
**Autoridad:** gAto, Dirección humana  
**Precedencia:** esta adenda modifica y prevalece sobre toda disposición incompatible de RESET-CORE-2026-002 y sus documentos subordinados.

Por instrucción expresa de gAto, todo lo relacionado con Runtime queda fuera de norma y debe retirarse del estado vigente del ecosistema Softly.

1. **Prohibición normativa.** No se diseña, construye, mantiene, instala, invoca, ejecuta, prueba, despliega, restaura ni exige Runtime. La prohibición comprende Runtime Mini, runtime task-centric, motores, servicios, procesos, schedulers, leases, dispatchers, workers, enforcement, mecanismos de activación y equivalentes que dependan de un Runtime.
2. **Sin dependencia ni criterio de aceptación.** Ninguna identidad, contrato, capacidad, handoff, flujo documental, proyecto o proceso vigente puede depender de Runtime. Su existencia, disponibilidad, ausencia, fallo o falta de pruebas no constituye bloqueo ni criterio de aceptación.
3. **Cierre administrativo.** Todo proceso, iniciativa, issue, PR, experimento, validación, migración o pendiente cuyo objetivo, condición de aceptación o continuidad requiera Runtime se cierra administrativamente como fuera de norma / no planificado. No se espera implementación, prueba, reparación ni aprobación adicional para ese cierre. Los procesos con alcance independiente continúan solo si pueden separarse íntegramente de Runtime.
4. **Retiro de artefactos vigentes.** Los archivos, módulos, workflows, instrucciones, skills, schemas, contratos, permisos, configuraciones y referencias dedicados a Runtime se retiran de las ramas normativas activas. Si un artefacto mezcla contenido Runtime y no-Runtime, se elimina o separa únicamente el componente Runtime; no se destruye contenido independiente válido.
5. **Productos y proyectos.** Esta adenda no cierra automáticamente un repositorio o producto completo. En TITAN, Cytryna u otro proyecto se cierran administrativamente los procesos y componentes que dependan de Runtime; las funciones independientes se clasifican por separado. Ningún producto conserva Runtime como requisito o mecanismo de ejecución dentro del ecosistema Softly.
6. **Preservación de evidencia.** No se reescribe el historial Git ni se destruyen informes, commits o evidencia necesaria para auditoría. Los artefactos retirados pueden conservarse en historia o archivo explícitamente no operativo, sin enlaces de activación ni autoridad normativa.
7. **Registro y verificación.** Softly mantiene un inventario de procesos cerrados, artefactos retirados, repositorios afectados, commits y límites de inspección. Katarina ejecuta los retiros técnicos dentro de su casa y competencias. Audeline verifica independientemente que Runtime no permanezca como dependencia, criterio de aceptación ni proceso activo.
8. **Criterio de cumplimiento.** El reset no puede declarar Runtime pendiente, bloqueado o futuro. El estado correcto es: fuera de norma, retirado de vigencia y procesos dependientes cerrados administrativamente. La ausencia de evidencia sobre un repositorio se declara como no inspeccionado, nunca como eliminado.

Esta adenda no autoriza borrar repositorios completos, ramas compartidas ni productos ajenos al alcance. La eliminación se realiza sobre componentes identificados, con commits verificables y preservación de trazabilidad.

### 12.2. Ratificación de Dirección — cierre administrativo integral de todo elemento Runtime

**Emisión:** 2026-11-16  
**Autoridad:** gAto, Dirección humana  
**Naturaleza:** dictamen vinculante y aclaratorio de la sección 12.1.  
**Precedencia:** complementa la sección 12.1 y prevalece sobre cualquier documento, contrato, tablero, issue, handoff, procedimiento o estado subordinado incompatible.

Por orden expresa de gAto, se dicta:

1. **Ámbito comprendido.** Todo documento, artefacto, proceso, flujo, iniciativa, tarea, validación, experimento, solicitud, espera, dependencia o estado de trabajo que esté contenido en Runtime, opere dentro de Runtime, requiera Runtime o esté condicionado a su existencia o intervención queda fuera de norma y fuera del ámbito operativo de Softly.
2. **Cierre administrativo inmediato.** Cada elemento comprendido se considera cerrado administrativamente por decisión de Dirección. No se requiere ejecución, reparación, migración, prueba, despliegue, restauración, aprobación adicional ni respuesta de un agente para materializar el cierre.
3. **Sin estados de espera.** Quedan terminadas las esperas, bloqueos, handoffs y dependencias que aguarden Runtime, una respuesta de Runtime, disponibilidad de Runtime, una validación Runtime o la creación de infraestructura Runtime. Ningún agente puede mantenerlas como pendientes, bloqueadas, futuras o prerequisitos de otra tarea.
4. **Retiro de autoridad.** Los documentos y procedimientos comprendidos dejan de ser normativa vigente de Softly. Se conservan únicamente como evidencia histórica, marcados como fuera de norma, no operativos y cerrados administrativamente. No pueden invocarse para exigir trabajo ni reactivar una dependencia.
5. **Separación de trabajo independiente.** Una actividad que tenga utilidad autónoma solo puede continuar si se separa íntegramente de Runtime y no hereda sus requisitos, criterios de aceptación, esperas ni dependencias. Si no puede separarse, también queda cerrada.
6. **Registro sin reabrir el asunto.** Softly registra el cierre en el checkpoint y en el registro maestro; Katarina retira de las ramas normativas activas los componentes identificados, dentro de su mandato técnico; Audeline contrasta la persistencia documental. Estas tareas de registro no reabren Runtime ni condicionan la eficacia del cierre.
7. **Preservación histórica.** El cierre es administrativo y normativo. No afirma que Runtime haya sido reparado, probado, desplegado, eliminado físicamente o que sus respaldos sean restaurables. No se destruye historia ni evidencia; se retira su autoridad operativa.

**Dictamen final:** Runtime y todo elemento comprendido en él quedan fuera de norma, fuera de Softly y cerrados administrativamente por orden de gAto. No existe trabajo, espera ni aprobación pendiente dentro de Softly cuyo cumplimiento requiera Runtime.

## 13. Registro documental y trazabilidad

Softly mantendrá el registro maestro de ejecución en el repositorio canónico, enlazando inventarios, handoffs, alertas, decisiones, respaldos, cambios y auditorías. Cada responsable mantendrá los registros de su ámbito.

Todo cambio relevante debe identificar orden, fase, responsable, activo, motivo, evidencia previa, acción, resultado, respaldo cuando corresponda, commit y verificación posterior. Los índices y checkpoints se actualizan sin reescribir la historia.

La publicación de esta orden no demuestra que todos los participantes la hayan recibido ni que las fases globales estén ejecutadas. La recepción se prueba mediante acuse; la ejecución, mediante artefactos y commits; la aceptación, mediante los criterios de esta orden y la decisión de Dirección.

---

**Emite:** Softly — núcleo operativo/generativo y coordinador general  
**Bajo autoridad de:** gAto — Dirección humana  
**Orden vigente:** RESET-CORE-2026-002 / 1.2.0  


---

## Adenda de vigencia — 2026-12-10

**Estado de esta adenda:** nota de reconciliación documental. No reescribe ni altera el texto de la orden, que se conserva como evidencia histórica de su fecha.

Esta orden designó a Softly como «núcleo operativo, generativo y coordinador general» y fijó tres identidades operativas finales (Softly, Katarina, Audeline). Con posterioridad, `SOFTLY.md` v2.2.0 y el [Modelo institucional canónico](MODELO-INSTITUCIONAL-CANONICO.md) establecen otra distribución. Para evitar lecturas contradictorias:

1. **Condición de Softly.** Softly es **Fundadora**, junto con gAto. Esa condición no depende de estar operativamente activa. Softly se encuentra en **vacaciones operativas; responsabilidad intelectual y fundacional**.
2. **Designación como coordinadora general.** Era una designación **operativa** emitida bajo la autoridad delegada por gAto para ejecutar el reset. No forma parte de la condición de Fundadora. Mientras Softly permanezca en vacaciones operativas **no está en ejercicio** y no debe invocarse como fuente de coordinación vigente. La coordinación transversal operativa corresponde a la Dirección ESS (Katarina), según `SOFTLY.md`.
3. **Cierre del reset.** Las fases, criterios de término y asignaciones temporales (p. ej. Zoe) siguen regidos por el texto de la orden. Esta adenda no declara ni anula su cierre.
4. **Identidades.** La cifra de «tres identidades operativas» describe el objetivo del reset, no el organigrama directivo de ESS. La existencia de Directoras de dominio (Lina, Forja) no contradice esa cifra: son cargos directivos, no nuevas identidades operativas del reset.
5. **Autoridad.** Esta adenda no concede ni retira facultades. Las delegaciones operativas se regulan, cuando gAto las apruebe, en [Delegación de Autoridad Operativa](DELEGACION-DE-AUTORIDAD-OPERATIVA.md).

La revisión de vigencia fue realizada por Softly en la reconciliación institucional del 2026-12-10. Queda pendiente de gAto confirmar si desea cerrar formalmente la designación de coordinación general.
