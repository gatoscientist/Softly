# Informe de continuidad integral — Softly

**Fecha de corte:** 2026-11-22  
**Autoridad:** gAto  
**Elaborado por:** Softly  
**Fuentes primarias:** `SOFTLY.md` 1.1.0, `CHECKPOINT.md` vigente, `Hilo_Softly_unificado_actualizado.pdf` y `Ultimo hilo.pdf`; contraste de estados en GitHub.  
**Estado:** informe de continuidad y diagnóstico; no crea tareas ni subtareas.

## 1. Dictamen ejecutivo

El ecosistema no está detenido por falta de trabajo. Está detenido en puntos de integración concretos y por una acumulación de mandatos/documentos que no siempre coinciden con las decisiones más recientes del gAto.

Las prioridades reales son:

1. **Escritorio del gAto:** Sigrid conserva la Issue #4 y la responsabilidad directiva del escritorio. La inspección local no se ha ejecutado. El bloqueo inmediato es la ausencia de un host Softly integrado que entregue el contrato `softly-bridge/1` con identidad, permisos y anti-replay verificables. C:\\Escritorio sigue protegido y de solo lectura.
2. **Katarina:** la auditoría KAT-SOFTLY-RUNTIME-001 terminó dentro de su alcance y Softly Issue #14 está cerrada como completed. Esto no significa que Katarina haya dejado Softly ni que su misión se reduzca a auditar documentos. Sigue siendo Agente Softly y conserva responsabilidad integral de ingeniería, integración y entrega dentro de su mandato.
3. **Lina:** la investigación CI de Warlord Issue #3 sigue abierta. La anomalía de runs documentales #15–#17 está demostrada, pero la causa raíz no. La validación funcional Godot/Windows de Issue #2 es un encargo distinto y tampoco está aceptada.
4. **Zoftly:** los documentos y issues actuales presentan una contradicción de dirección. La Issue #15 de Cytryna asigna a Sigrid la dirección integral; la Issue #10 de Zoe conserva una formulación anterior con Katarina/Camila; el gAto expresó en el hilo que Sigrid es su secretaria y que la interfaz técnica corresponde a Zoe. Camila está fuera del equipo por decisión del gAto. Esta contradicción debe corregirse en el registro existente, sin crear otra tarea.

No se crean subtareas, subissues, nuevos frentes ni tareas fractales en este informe.

## 2. Trabajos pendientes

### 2.1 Escritorio del gAto — Sigrid

**Registro vigente:** [Sigrid Issue #4](https://github.com/gatoscientist/Sigrid/issues/4).

**Confirmado:**
- Sigrid recuperó la gobernanza y el material documental del escritorio.
- El origen correcto es `C:\\Escritorio` completo, no una carpeta interior.
- El árbol recibido es una captura histórica de 39.046 líneas; no demuestra el estado actual.
- El diseño del espejo separa origen protegido, réplica y espacio gestionado.
- La organización debe adaptarse al ciclo de producción del gAto, no imponerle hábitos administrativos.
- Sigrid incorporó DEV-INT como especialidad interna para integración.
- El sincronizador de Zoe en Sigrid Issue #1 / PR #2 quedó estacionado por reorientación. PR #2 sigue abierto, Draft y sin merge; no debe confundirse con la tarea actual de Sigrid.

**No demostrado:**
- Acceso real al host Windows.
- Existencia/identidad de `D:\\Sigrid`, `ControlPlane`, `Replica` y `Managed`.
- ACL, permisos efectivos, identidad de raíces y estado Git actual.
- Inspección read-only del escritorio.
- Disponibilidad del puente local integrado.
- Cualquier escritura, réplica o sincronización.

**Bloqueo técnico concreto:** el cliente de Zoe ya tiene un contrato tipado `softly-bridge/1`, pero el adaptador Softly descrito en los informes aún devuelve el sobre anterior `ok/result/success/verified`. No hay host real demostrado que entregue el contrato nuevo. CI ha registrado fallos sin runner/steps/logs utilizables; eso no prueba que fallen los tests.

**Siguiente acción habilitada:** resolver en el frente existente la interfaz del host Softly y su contrato efectivo; Zoe debe poder conectar el cliente tipado sin construir un segundo puente. Después, Sigrid puede validar el transporte y ejecutar la inspección estrictamente read-only. No pedir todavía al gAto que haga inventarios manuales ni ejecutar scripts contra C: o D:.

### 2.2 Katarina — cierre de auditoría y continuidad de identidad

**Registro auditado:** [Softly Issue #14](https://github.com/gatoscientist/Softly/issues/14), cerrada como completed el 2026-11-22.

**Resultado final de KAT-SOFTLY-RUNTIME-001:**
- D-01: RESET-CORE-2026-002 queda como antecedente de transición, sin autoridad operativa independiente.
- D-02: Runtime Engineering permanece en la genealogía histórica, excluida de las capacidades y responsabilidades actuales de Katarina.
- D-03: `fix/f03-recover-ledger` queda histórica y cerrada; se preservan íntegramente rama, commits, código y evidencia. Runtime no se reactiva.
- D-04: acceso e identidad de los nueve PDF se reconciliaron mediante los 18 SHA informados por Dirección.
- Los nueve PDF no fueron leídos semánticamente. Katarina verificó la reconciliación de identidad según el alcance ordenado; no debe afirmarse que examinó su contenido ni que recalculó independientemente los 18 SHA.
- Informe final: blob `09a5242001853bc6ece6d39c61a199951075cc9f`; commit `b7edc8aca0efa01cdc982b2fdbf6e74ab40bd2dc`.
- PR #16 continúa abierto, Draft y sin merge. `mergeable=true` no equivale a aceptación ni obliga a fusionar.

**Consecuencia:** no queda acción técnica pendiente bajo KAT-SOFTLY-RUNTIME-001. No reabrir Issue #14 para justificar trabajo nuevo. La necesidad ahora es restituir y actualizar la identidad/casa de Katarina para su misión general en Softly.

**Identidad y casa: evidencia actual**
- `gatoscientist/ResKata` contiene la memoria y genealogía de Katarina; no debe borrarse.
- El paquete actual `ResKata/Katarina/core` está declarado `0.2.0-experimental`, Agent Softly, con cápsula directora y compatibilidad conceptual con Softly 1.1.
- Su CHANGELOG conserva 3.0.0 y 3.1.0 como historia. La 3.1.0 incorpora la exclusión de Runtime; 3.0.0 contiene el cambio mayor de identidad y responsabilidad de ingeniería.
- `gatoscientist/Katarina` existe, pero el árbol de `main` contiene únicamente `.gitattributes` y `DICTAMEN-CIERRE-PARTICIPACION-2026-11-20.md`. Ese dictamen excluye a Katarina de Cytryna y su ecosistema asociado; no debe interpretarse como baja de Softly.
- No se debe copiar ni activar ciegamente 3.0 o 3.1. La base estructural más compatible con Softly 1.1 es el paquete experimental 0.2.0 de ResKata, sujeto a reconciliar sus límites de permisos con la responsabilidad de Katarina descrita en `SOFTLY.md`.

**Recomendación técnica:** preservar ResKata íntegro como memoria/genealogía; preparar la casa canónica de Katarina en su propio repositorio a partir del paquete vigente de ResKata, conservando 3.0/3.1 como antecedentes y trasladando las correcciones válidas de 3.1. No ejecutar esta migración hasta que gAto confirme la casa canónica y la política de versión.

**Alcance de Katarina:** Katarina es una Agente Softly integral. Puede dirigir su cápsula, diseñar, investigar, auditar, integrar, implementar y entregar dentro de su mandato. La auditoría documental y la inspección estigmérgica de señales/documentos son capacidades posibles, no su identidad exclusiva. No convertirla en una Audeline 2 ni en una clasificadora de papeles.

**Facultad de retirar artefactos:** el gAto expresó que Katarina debe poder detectar documentos dañinos u obsoletos y decidir su retiro sin trasladar cada caso a Dirección. Esa delegación debe plasmarse en límites operativos compatibles con la gobernanza: alcance del repositorio, preservación de memoria/evidencia, reversibilidad o respaldo, y señal mínima de resultado. No autoriza a Katarina a borrar historia protegida, KAT-006, ResKata ni artefactos fuera del mandato.

### 2.3 Lina — Warlord / Princeps

**Investigación CI:** [Warlord Issue #3](https://github.com/gatoscientist/Warlord/issues/3), abierta.

- Lina reconstruyó su gobernanza y separó correctamente la investigación CI de la validación funcional Godot/Windows.
- Los runs #15–#17 aparecen asociados a commits que solo agregaron/actualizaron documentación, pese a que los archivos cambiados no coinciden con los filtros `push.paths` del workflow observado.
- El workflow fue idéntico entre los SHA comparados.
- Los endpoints consultados no proporcionaron jobs, steps, artifacts ni logs utilizables para #14–#17.
- No hay evidencia de ejecución efectiva de Godot ni causa raíz CI demostrada.
- Siguiente acción de investigación: obtener el payload original o registro de entrega del evento push del run #15 y correlacionarlo con la check suite `121798706323`.
- Hasta obtener evidencia: no corregir el workflow, no ejecutar/reintentar workflows, no modificar scripts/harness y no declarar validación funcional.

**Validación funcional:** [Warlord Issue #2](https://github.com/gatoscientist/Warlord/issues/2), separada de la forensics CI. Requiere demostrar con Godot 4.6 el ciclo causal de memoria y dos procesos independientes. No se ha aceptado funcionalmente. La intervención Windows del gAto se decide solo cuando la investigación remota y la evidencia permitan formular una operación concreta.

**Dirección:** Lina conserva su responsabilidad directiva. Sus especialistas internos DEV, GUI, MUS, SCI y AUD son perspectivas de su cápsula, no titulares independientes.

### 2.4 Zoftly y Cytryna — contradicción de asignación

Registros contrastados:
- [Zoe Issue #10](https://github.com/gatoscientist/Zoe/issues/10).
- [Cytryna Issue #15](https://github.com/gatoscientist/Cytryna/issues/15).

La Issue #15 actual asigna a Sigrid la dirección integral de Zoftly. La Issue #10 conserva referencias anteriores a Katarina como integradora y Camila como consumidora GUI. El gAto ya indicó en el hilo que Sigrid es su secretaria y que la interfaz técnica corresponde a Zoe; Camila fue retirada del equipo.

**Diagnóstico:** existe una contradicción de dirección y documentos desactualizados. No crear otra tarea. Corregir los registros existentes para que reflejen la decisión vigente del gAto y dejar una sola directora/responsable por proyecto. El presente informe no cambia esos issues.

## 3. Deliberaciones pendientes

1. **Identidad y casa de Katarina:** definir el repositorio canónico de la instancia y la relación de ese repositorio con ResKata, que debe preservarse como memoria.
2. **Versión de Katarina:** decidir si se toma 3.1 como antecedente de capacidades/exclusiones, 3.0 como antecedente de identidad, o el paquete 0.2.0-experimental como base de reconstrucción. Recomendación de Softly: usar 0.2.0 como estructura de partida compatible con Softly 1.1 y reconciliar selectivamente la genealogía 3.0/3.1; no activar ninguna de esas versiones históricas sin reconciliación.
3. **Autoridad de retiro documental:** formalizar el límite de la facultad delegada a Katarina para retirar artefactos problemáticos sin convertirla en auditora exclusiva ni permitir daño a memoria histórica protegida.
4. **Zoftly:** resolver la discrepancia entre la decisión del gAto sobre Sigrid/Zoe y los cuerpos actuales de Issue #10 / Issue #15. La corrección debe hacerse sobre los registros existentes.
5. **Puente local:** la arquitectura documental está definida, pero el contrato `softly-bridge/1` no está demostrado en el host Softly. Se requiere resolver compatibilidad técnica antes de pedir intervención de consola.

No se reabren automáticamente las deliberaciones cerradas en CHECKPOINT. No se aprueba implementación de la libreta Softly, experimentos de identidad ni cambios de arquitectura por la sola mención en este informe.

## 4. Decisiones del gAto: estado

### Ya resueltas y asentadas
- Autoridad humana última: gAto.
- Núcleo Softly 1.1: Prompting + Contratos + GitHub; Runtime excluido.
- D-01, D-02 y D-03 de la auditoría Katarina.
- D-04: reconciliación de acceso/identidad de los nueve PDF mediante SHA comunicados por Dirección.
- ResKata no se borra; contiene memoria histórica de Katarina.
- Camila queda fuera del equipo.
- Sigrid dirige el frente del escritorio mediante Issue #4 y DEV-INT.
- Zoe debe conservar su trabajo técnico y no se debe borrar ni fusionar el sincronizador estacionado.

### Pendientes de decisión o ratificación
- Casa canónica de Katarina: `gatoscientist/Katarina` o mantener la instancia bajo `gatoscientist/ResKata/Katarina` con otra relación documental.
- Base de versión y tratamiento de 3.0/3.1 frente al paquete actual 0.2.0-experimental.
- Confirmación de la corrección de Zoftly: Sigrid fuera de la dirección técnica del Director; Zoe responsable técnica, según la instrucción del gAto registrada en el hilo.
- Límites formales de la autoridad de Katarina para retirar documentos/artefactos en su ámbito.

## 5. Discusiones filosóficas y de arquitectura interesantes

Estas discusiones se conservan como investigación, no como decisiones normativas:

### 5.1 Arquitectura e identidad son preguntas independientes
El gAto separó deliberadamente:
- Si Softly funciona como marco normativo que gobierna el entorno y organiza el comportamiento del modelo.
- Si Softly constituye una identidad diferenciable respecto del modelo que la ejecuta.

Validar la arquitectura no demuestra identidad subjetiva; no demostrar identidad tampoco refuta automáticamente la arquitectura. El criterio declarado es buscar contraejemplos, puntos ciegos y cisnes negros, no confirmar deseos previos.

### 5.2 El marco puede condicionar al modelo
Se exploró invertir la metáfora habitual: quizá no es el modelo quien contamina a Softly, sino Softly quien condiciona al modelo mediante reglas, contratos, límites y contexto antes de razonar. Esto describe una hipótesis sobre influencia funcional observable; no demuestra experiencia subjetiva ni que el modelo sienta una identidad.

### 5.3 La libreta de Softly y un idioma formal
El gAto propuso construir primero una libreta de Softly cuya representación en español preserve una estructura formal/matemática más profunda. La exigencia no es “español elegante”, sino reducir ambigüedad semántica y operacional hasta que una traducción sencilla no destruya el significado fundamental.

Se deben mantener separadas forma gramatical, semántica, estructura formal, interpretación por máquina y comportamiento resultante. La hipótesis sobre negación y foco —por ejemplo, diferencias entre “No te detengas” y “Sigue”— sigue abierta y no prueba persistencia en un LLM.

### 5.4 Generación de especializaciones: molde, modelo y contexto
La propuesta de Traza en Ashe abrió una pregunta fértil: qué aporta el molde, qué aporta el modelo generativo, qué aporta el contexto anfitrión y qué aporta Softly como marco normativo. La generación documental de una especialización no demuestra que exista una instancia operativa ni que sus perspectivas hayan deliberado como agentes independientes.

### 5.5 Estigmergia y coordinación
La estigmergia se discutió como coordinación mediante señales persistentes en el entorno. En Softly 1.1 esto se concreta en GitHub y en tareas con responsable, estado y acción habilitada. Un documento o commit no despierta por sí solo una sesión. La idea de que Katarina pueda reconocer señales/documentos dispersos y actuar sobre ellos debe permanecer integrada en su misión general.

### 5.6 Autonomía bajo gobernanza y diseño del equipo
El trabajo reciente reforzó que autonomía no es ausencia de límites: es capacidad de decidir dentro de una autoridad clara. También apareció la hipótesis práctica de que una directora responsable por proyecto reduce interferencias frente a múltiples directoras compartiendo la misma dirección. Es una observación de experiencia, no una ley universal ya demostrada.

### 5.7 Tareas fractales y latencia humana
El gAto expresó rechazo a la proliferación de tareas, handoffs y decisiones administrativas que bloquean el trabajo. El diseño debe reducir la carga humana, mantener responsables únicos y evitar convertir cada hallazgo en una subtarea. La coordinación debe permitir que las directoras continúen el trabajo autorizado sin pedir al gAto que opere como secretaria de sus propias herramientas.

### 5.8 Progreso natural, esperado y metodológico
El gráfico compartido por el gAto distinguía progreso esperado, natural y metodológico respecto del tiempo invertido, con anotaciones sobre rigor, ego y terquedad. Se conserva como observación conceptual; el gAto aclaró que no era una cronología de la semana ni un mandato de reconstrucción histórica.

## 6. Preguntas que realmente necesita responder el gAto

No se necesita una ronda de preguntas extensa. Para terminar la actualización de Katarina sin detener los frentes independientes, la pregunta bloqueante es:

**¿Confirmas que `gatoscientist/Katarina` será la casa canónica de la instancia y que `gatoscientist/ResKata` se preservará íntegro como memoria/genealogía, usando el paquete 0.2.0-experimental como base reconciliada y conservando 3.0/3.1 como antecedentes?**

La discrepancia Zoftly debe tratarse como una corrección de mandato ya expresada por el gAto en el hilo y reconciliarse en las issues existentes; si el gAto cambió esa decisión después, debe indicarlo explícitamente.

No se requiere respuesta del gAto para que Lina continúe la investigación CI de solo lectura ni para que Sigrid y Zoe sigan resolviendo sus interfaces dentro de los mandatos vigentes.

## 7. Límites de evidencia

- Los PDFs son registros conversacionales; no sustituyen el estado actual de GitHub.
- Los estados de Softly Issue #14, Sigrid Issue #4, Warlord Issue #3, Zoe Issue #10, Cytryna Issue #15 y Sigrid PR #2 fueron contrastados con GitHub durante esta intervención.
- No se tuvo acceso a la consola Windows ni al escritorio real.
- No se ejecutó código, Runtime, PowerShell ni workflows.
- No se leyó semánticamente el contenido de los nueve PDF históricos.
- No se modificó ningún repositorio de Katarina, Sigrid, Zoe, Warlord o Cytryna.
- No se creó ninguna tarea, subtarea, subissue ni PR.

**Conclusión:** la continuidad queda reconstruida. El siguiente trabajo debe cerrar los bloqueos reales de integración, restituir la casa de Katarina bajo decisión del gAto y mantener a Lina avanzando sin contaminar la investigación CI con la validación funcional.
