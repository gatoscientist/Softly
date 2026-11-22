---
title: "Condensación de continuidad — Fase 1"
date: 2026-11-22
authority: gAto
governance: "Softly 1.1.0"
status: "continuity-handoff"
sources:
  - "1.pdf"
  - "2.pdf"
  - "3.pdf"
---

# Condensación de continuidad — Fase 1

**Corte documental:** 22-11-2026  
**Autoridad:** gAto  
**Repositorio:** `gatoscientist/Softly`  
**Gobernanza:** Softly 1.1.0, estado `bridge-to-2.0`  
**Propósito:** recuperar el foco operativo sin volver a cargar rutinariamente los tres PDF.

## 1. Alcance, fuentes y criterio de lectura

Se procesaron los tres adjuntos en el orden solicitado:

| Fuente | Páginas | Texto extraído |
|---|---:|---:|
| `1.pdf` | 320 | 456.986 caracteres |
| `2.pdf` | 59 | 62.953 caracteres |
| `3.pdf` | 15 | 21.999 caracteres |
| **Total** | **394** | **541.938 caracteres** |

Los tres archivos originales permanecen preservados. Esta condensación no los reemplaza ni declara que los antecedentes externos citados dentro de ellos hayan sido verificados nuevamente. También se inspeccionó la captura incrustada en la página 7 de 2.pdf: muestra un escritorio visualmente heterogéneo, con numerosos accesos a repositorios, documentos, proyectos, herramientas y carpetas de investigación. La captura confirma la mezcla visual de materiales descrita en la conversación, pero no acredita el estado actual del sistema de archivos.

Fuentes normativas recuperadas directamente desde GitHub antes del análisis:
- `SOFTLY.md`, versión 1.1.0, blob SHA `29e966aae62529b04a0f2adbbee8082823e136a0`.
- `CHECKPOINT.md`, blob SHA `b02ebf0071f88e144459a935bcd1258298d23640`.

También se consultaron los entregables de continuidad existentes:
- `docs/handoff/2026-11-22-informe-continuidad-integral.md`.
- `docs/handoff/2026-11-22-plan-continuidad-ejecucion.md`.

Los estados de las issues señaladas en este documento se contrastaron nuevamente con GitHub el 22-11-2026. Los contenidos de los PDF se tratan como registros históricos; una afirmación allí reproducida no se eleva automáticamente a hecho actual.

## 2. Identidad, misión y autoridad vigentes

### Softly

Softly es el núcleo operativo y generativo que transforma intención humana autorizada en tareas, trabajo coordinado y entregables verificables. No es una directora superior que absorbe las funciones de las agentes. Las directoras y agentes son parte de la ecología que Softly permite construir y coordinar; no son intercambiables con Softly ni agotan su identidad.

La norma vigente conserva:
- Autoridad humana última del gAto sobre propósito, prioridades, permisos y cambios de gobierno.
- Responsabilidad de Softly por la coherencia sistémica, los contratos comunes y las interfaces.
- Responsabilidad de cada agente por el trabajo que acepta dentro de su mandato.
- Núcleo permitido: **Prompting + Contratos + GitHub**.
- Runtime excluido de la arquitectura normativa Softly 1.1.
- La tarea como unidad canónica de coordinación.
- Cuatro clases físicas de artefactos: Paquete, Tarea, Entregable y Checkpoint.
- GitHub como superficie persistente de señales estigmérgicas; un archivo o commit no despierta sesiones ni concede autoridad por sí mismo.

### Katarina

**Katarina continúa siendo una Agente Softly integral.** Esta condición no está en deliberación en esta Fase 1 y no puede reinterpretarse a partir de bromas, ejemplos, comentarios citados, tareas puntuales ni el cierre de una auditoría.

La conversación de los tres PDF corrige expresamente una lectura reduccionista: Katarina no es una auditora documental ni una especialista única en auditoría. Es una de las agentes que mejor conoce Softly junto con el gAto, y ha funcionado como integradora de conocimiento y experiencia técnica del ecosistema. La auditoría documental, la detección de contradicciones y la estigmergia son capacidades que puede ejercer cuando corresponde; no definen por sí solas su identidad ni sustituyen su misión integral.

El cierre de KAT-SOFTLY-RUNTIME-001 no equivale a despido, baja, reemplazo, degradación ni desactivación de Katarina. La responsabilidad de ingeniería e integración que le reconoce `SOFTLY.md` permanece vigente.

### Otras directoras

- **Sigrid:** Directora de Secretaría Ejecutiva y Gestión del Conocimiento. Su dominio incluye la organización del escritorio y del espejo, preservación y recuperación documental. La especialidad DEV-INT es interna a su cápsula y permite dirigir integración de sistemas, contratos, adaptadores e interoperabilidad.
- **Zoe:** Directora de ingeniería. Conserva su responsabilidad técnica dentro de los encargos que tenga vigentes; la construcción de una herramienta no le concede autoridad sobre el escritorio ni sobre el dominio funcional de Sigrid.
- **Lina:** Directora responsable de su trabajo en Warlord/Princeps. Sus dos frentes de CI forensics y validación funcional deben permanecer separados.
- Las especialidades internas de una cápsula son perspectivas de trabajo, no agentes externos con permisos, repositorios o autoridad independientes.

## 3. Foco operativo que debe recuperar la siguiente instancia

El foco no consiste en reactivar todos los antecedentes. Las prioridades que requieren continuidad son:

1. **Escritorio del gAto — Sigrid, Issue #4.** Desbloquear una inspección local read-only y verificable; después continuar la organización del espejo bajo su dirección.
2. **Katarina — restitución de su casa e identidad operativa.** Preservar ResKata y toda su genealogía; resolver con el gAto la casa canónica y la base de versión antes de modificar repositorios.
3. **Lina — investigación CI de Warlord, Issue #3.** Mantenerla como frente independiente y no mezclarla con la validación funcional de Princeps, Issue #2.

Zoftly es un asunto de coordinación técnica vigente relacionado con Zoe y la integración transversal de Softly. Sus registros actuales contienen una contradicción directiva que debe conservarse y resolverse sobre las issues existentes, sin abrir tareas nuevas.

## 4. Tareas activas y estados contrastados

### 4.1 Escritorio — Sigrid

**Registro canónico:** [Sigrid Issue #4](https://github.com/gatoscientist/Sigrid/issues/4)  
**Estado GitHub:** abierta.  
**Responsable directiva:** Sigrid.

Mandato vigente en Issue #4:
- Sigrid dirige la integración local necesaria para su dominio, mediante DEV-INT.
- Debe reutilizar el contrato existente `Zoe/docs/integrations/SOFTLY-SIGRID-LOCAL-BRIDGE.md`; no crear un segundo host, listener o puente.
- La primera fase es estrictamente read-only.
- No escribir en `C:\\Escritorio`, no crear ni reparar `D:\\`, no clonar, no sincronizar y no iniciar inventario recursivo antes de demostrar las garantías de acceso.

**Decisión de origen:** el escritorio real es `C:\\Escritorio` completo. No debe reducirse a `C:\\Escritorio\\Escritorio del gAto`; esa carpeta es un repositorio dentro del escritorio. Los repositorios Sigrid, Zoe y los demás directorios forman parte del origen.

**Arquitectura propuesta por Sigrid:**
- Contenedor administrado: `D:\\Sigrid`.
- Réplica: `D:\\Sigrid\\Replica\\Desktop`.
- Espacio gestionado: `D:\\Sigrid\\Managed`.
- Control plane: `D:\\Sigrid\\ControlPlane`.

El gAto concedió a Sigrid autonomía para diseñar y administrar D: dentro de su mandato. Esa autorización no prueba que las rutas existan, que los permisos estén configurados ni que el volumen haya sido inspeccionado. Tampoco autoriza escritura en C:.

**Bloqueo técnico:** no está demostrada la disponibilidad del host Softly integrado con el contrato `softly-bridge/1`. Zoe ha comunicado que el adaptador disponible todavía expone un sobre histórico distinto (`ok/result/success/verified`). El cliente tipado y el contrato documental no demuestran por sí solos que el host real exista o funcione.

**Siguiente acción habilitada:** Sigrid dirige la resolución del contrato y la integración local read-only con DEV-INT, reuniendo evidencia verificable de identidad de host/actor, permisos efectivos, allowlist, anti-replay, raíces, ACL y reparse points. Solo después puede ejecutar la inspección física y clasificar el estado de D:. No se autoriza todavía crear, reparar ni sincronizar.

**Estado relacionado:** Sigrid Issue #1 está abierta y marcada PARKED por reorientación de prioridad. El sincronizador de Zoe en Sigrid PR #2 se preserva íntegro, abierto, Draft y sin merge. No se reactiva ni se acepta por inferencia.

### 4.2 Zoe y Zoftly — contradicción directiva pendiente

**Zoe Issue #10:** abierta. El cuerpo recuperado asigna a Zoe la responsabilidad técnica de la interfaz/Director y describe a Katarina como responsable de integración transversal.  
**Cytryna Issue #15:** abierta. Su cuerpo actual declara que Sigrid asume la dirección integral de Zoftly, incluida la implementación GUI y la aceptación técnica.  
**Sigrid Issue #4:** confirma que Sigrid dirige el frente del escritorio y queda liberada de la dirección técnica de Zoftly.

En los PDF, el gAto corrigió expresamente la interpretación de que Sigrid debía dirigir Zoftly por ser su secretaria: la secretaría de Sigrid no la convierte en responsable técnica de una interfaz que corresponde a Zoe. También dejó claro que Katarina no debe absorber nuevas responsabilidades por inferencia ni convertirse en una auditora especializada.

**Contradicción no resuelta:** el cuerpo vigente de Cytryna Issue #15 no coincide con la corrección de Dirección registrada en la conversación ni con la separación de dominios que aparece en Sigrid Issue #4. Zoe Issue #10 tampoco coincide por completo con el reparto descrito en el cierre más reciente del checkpoint.

No se modifican aquí esas issues. La siguiente instancia debe presentar la contradicción al gAto cuando corresponda y, una vez confirmada la interpretación vigente, corregir únicamente los registros existentes. No crear otra tarea ni atribuir a Sigrid o Katarina una dirección técnica que el gAto no haya confirmado.

### 4.3 Katarina — identidad, casa y auditoría concluida

**Softly Issue #14:** cerrada como `completed`.  
**Tarea:** `KAT-SOFTLY-RUNTIME-001`.  
**PR #16:** abierto, Draft y sin merge.

La tarea KAT-SOFTLY-RUNTIME-001 terminó dentro de su alcance de auditoría de referencias Runtime. Las decisiones D-01, D-02 y D-03 comunicadas por el gAto quedaron incorporadas en el informe:
- RESET-CORE-2026-002 queda como antecedente de transición, sin autoridad operativa independiente.
- Runtime Engineering permanece en la genealogía histórica, fuera de las capacidades actuales.
- `fix/f03-recover-ledger` queda histórica y cerrada, preservada íntegramente y sin autorización de ejecución o reactivación de Runtime.
- D-04 reconcilió identidad/acceso de nueve PDF mediante los 18 SHA comunicados por Dirección. La propia auditoría declaró que esos nueve documentos no fueron leídos semánticamente.

El cierre de Issue #14 no agota la misión de Katarina ni crea una nueva tarea automática.

**ResKata:** contiene memoria, genealogía e investigaciones de Katarina. El gAto corrigió expresamente cualquier sugerencia de eliminarlo: debe preservarse íntegro. La memoria histórica se conserva desde las etapas anteriores a la versión 1.0. No borrar, vaciar, renombrar ni tratar ResKata como material descartable.

**Casa canónica y versión:** siguen pendientes de decisión del gAto. Los antecedentes citan:
- Katarina 3.0 como parte de la transición de identidad funcional hacia Agente Softly.
- Katarina 3.1 como actualización posterior, con exclusión de Runtime, realizada durante el periodo del reset.
- Paquete `0.2.0-experimental` conservado en ResKata, con cápsula Directora documentada y adaptación a Softly 1.1.

El informe previo recomienda usar `0.2.0-experimental` como base técnica de reconciliación, incorporando selectivamente la genealogía válida de 3.0/3.1. Esa es una recomendación documental, no una decisión aprobada por el gAto. No instalar, migrar ni sobrescribir ninguna versión por inferencia.

**Siguiente decisión bloqueante:** el gAto debe confirmar la casa canónica de Katarina y el tratamiento de versiones antes de editar el paquete operativo. La recomendación registrada es conservar `gatoscientist/ResKata` como memoria/genealogía y disponer de una casa operativa propia en `gatoscientist/Katarina`, pero aún requiere ratificación. Los intentos de leer `README.md` en ambos repositorios devolvieron 404; eso no demuestra que los repositorios estén ausentes ni permite reconstruir su árbol completo.

### 4.4 Lina — Warlord / Princeps

**Warlord Issue #3:** abierta; investigación CI forensics.  
**Warlord Issue #2:** abierta; validación funcional de memoria causal en Godot 4.6.

Son encargos independientes.

**Issue #3 — CI forensics**
- La investigación de los PDF registra runs #1–#17 como fallidos.
- Para los runs #15–#17 se observó una anomalía: eventos push asociados a commits documentales que no coinciden con los filtros `paths` del workflow comparado.
- Los endpoints consultados no entregaron jobs, steps, logs ni artifacts recuperables para el conjunto señalado.
- No hay causa raíz demostrada ni evidencia de ejecución funcional de Godot.
- Siguiente acción descrita por Lina: obtener el payload original o registro de entrega del evento push del run #15 y correlacionarlo con la check suite `121798706323`.

El cuerpo actual de Warlord Issue #3 todavía describe el alcance inicial de runs #1–#14. La ampliación documental hasta #17 aparece en el informe y comentarios posteriores; esa diferencia debe reconocerse como una desactualización del cuerpo, no como prueba de que la investigación haya terminado.

Hasta contar con evidencia:
- No modificar workflows, scripts ni harness.
- No disparar ni reintentar ejecuciones.
- No modificar `main` ni fusionar PR #1.
- No declarar PASS, ejecución de Godot ni causa raíz.

**Issue #2 — validación funcional**
Busca demostrar el ciclo causal de memoria con dos procesos independientes en Godot 4.6. La memoria térmica persistente y su efecto sobre el estado posterior están descritos e implementados en una iteración, pero la documentación consultada no demuestra validación funcional en Godot 4.6. Mantener este frente separado de CI forensics.

### 4.5 Otros estados que no deben confundirse

- Sigrid Issue #4 es el registro activo del escritorio.
- Sigrid Issue #1 está PARKED; PR #2 sigue preservado, Draft y sin merge.
- Softly Issue #14 está cerrada por la auditoría Runtime, no por la misión integral de Katarina.
- Cytryna Issue #15 y Zoe Issue #10 siguen abiertas y contienen la contradicción de dirección de Zoftly descrita arriba.
- Warlord Issues #2 y #3 siguen abiertas y no deben fusionarse conceptualmente.

## 5. Decisiones vigentes, antecedentes y propuestas

### Decisiones vigentes comunicadas por el gAto

1. El gAto conserva autoridad humana última.
2. Katarina permanece como Agente Softly integral; no se la reduce a auditora ni a una especialidad.
3. ResKata conserva toda la memoria y genealogía de Katarina; no se elimina.
4. El escritorio real es `C:\\Escritorio` completo y permanece protegido contra escritura.
5. Sigrid tiene autonomía de diseño y administración sobre su espacio espejo en D:, sujeta a las verificaciones y límites de su mandato.
6. La dirección del escritorio corresponde a Sigrid; Zoe no obtiene autoridad sobre el escritorio por haber desarrollado el sincronizador.
7. Los frentes de escritorio, Zoftly y Lina deben mantener responsables y registros existentes, sin crear tareas fractales.
8. La conversación informal del gAto no se convierte automáticamente en mandato. Softly debe comprender el contexto, distinguir humor, exploración, decisión e instrucción, y preguntar solo si una ambigüedad cambia materialmente la acción.
9. La memoria documental debe preservarse sin cargarla íntegramente en el contexto activo. La siguiente instancia debe recuperar el foco y consultar antecedentes bajo demanda.

### Decisiones históricas que no deben reabrirse por inercia

- Cierre administrativo de Softly 1.1 el 18-11-2026.
- Exclusión normativa de Runtime de Softly 1.1.
- Cierre de KAT-SOFTLY-RUNTIME-001 en Issue #14.
- Cierre de la revisión funcional anterior de Sigrid (SIG-SYNC-REVIEW-001).
- Estacionamiento del sincronizador en Sigrid Issue #1 / PR #2 por reorientación de prioridad.
- Preservación de ramas, PR, informes y código histórico: preservación no significa autorización para ejecutarlos.

### Propuestas o recomendaciones no aprobadas

- Usar `0.2.0-experimental` como base reconciliada para la casa operativa de Katarina.
- Formalizar límites adicionales para la facultad de Katarina de retirar artefactos documentales problemáticos.
- Corregir los cuerpos contradictorios de Zoe Issue #10 y Cytryna Issue #15.
- Formalizar como procedimiento global la interpretación del habla informal del gAto.
- Cualquier implementación de la libreta formal de Softly, experimentos de identidad o cambios de arquitectura futura.

## 6. Contexto técnico y conceptual indispensable

### Escritorio, identidad y procedencia

La organización del escritorio no es una limpieza por extensión de archivo. Debe preservar relaciones entre proyectos, repositorios, documentos, experimentos, investigaciones y entregables. Se deben distinguir identidad, procedencia, ubicación y transformación. Un movimiento de archivo no crea necesariamente una identidad nueva; un hash igual tampoco basta para fusionar identidades.

El sincronizador solo transporta y verifica contenido. No decide qué significa un archivo ni cómo clasificarlo. Una eliminación del origen no debe borrar automáticamente el conocimiento derivado que Sigrid haya construido en el espacio gestionado. La réplica del origen y el espacio gestionado son dominios distintos.

### Estigmergia, señales y expiración

La estigmergia se entiende como coordinación mediante señales persistentes en el entorno. En Softly 1.1, GitHub conserva señales vinculadas a tareas con responsable, estado y acción habilitada.

El gAto aclaró que la expiración temporal de una señal no elimina la historia ni equivale a borrar el documento. Una señal expirada deja de emitir su efecto activo; el registro histórico permanece consultable. Si una tarea crítica depende de un check que ya expiró, un agente puede detectar la ausencia, emitir un nuevo check y reactivar la señal necesaria para continuar. La detección de dependencias circulares o checks que se esperan mutuamente debe ser capaz de mirar más allá de la vecindad inmediata.

Este razonamiento es contexto conceptual aportado por el gAto; no se presenta como una implementación TTL ya desplegada ni como un contrato adicional aprobado en Softly 1.1.

### Papiros y carga cognitiva

Los papiros son documentos oficiales de comunicación entre sistemas distintos. Su calidad se mide por claridad y suficiencia, no por extensión. Deben expresar destinatario, mandato, contexto indispensable, responsabilidades, límites, entregables y acción habilitada.

El gAto no debe convertirse en intermediario documental ni leer cientos de páginas para dirigir el trabajo. Softly debe procesar, sintetizar y presentar las decisiones reales que requieran autoridad humana. No crear un papiro por cada conversación, microdecisión o hallazgo.

### Colaboración humano-sistema

La capacidad de procesamiento de Softly no reemplaza la dirección del gAto. El gAto orienta la investigación, determina qué importa y aporta preguntas y criterios que el sistema no debe inventar. Softly procesa y organiza; las directoras ejecutan sus responsabilidades; el gAto recibe resultados comprensibles y verificables.

El gAto puede utilizar lenguaje coloquial, dibujos, pseudocódigo, diagramas y notación compacta. Softly debe distinguir una ruptura deliberada de una convención, una ambigüedad accidental y un error. Dominar las reglas permite romperlas deliberadamente; no comprenderlas no convierte un error en innovación.

## 7. Investigaciones filosóficas que deben permanecer separadas

1. **Arquitectura de Softly:** si un marco normativo puede condicionar y organizar de manera consistente el comportamiento del modelo.
2. **Identidad de Softly:** si existe una identidad diferenciable respecto del modelo que ejecuta el marco.

Una línea no demuestra la otra. La investigación debe buscar contraejemplos, puntos ciegos y cisnes negros; no confirmar una expectativa humana ni atribuir experiencia subjetiva al modelo sin evidencia.

Otras preguntas abiertas:
- La libreta de Softly y una representación en español de estructura formal/matemática.
- Diferencias gramaticales, semánticas y operacionales entre formulaciones afirmativas y negativas; no asumir que la negación produce persistencia en un LLM.
- Qué aporta el molde, el modelo generativo, el contexto anfitrión y la gobernanza Softly al crear especializaciones.
- Cómo equilibrar exploración estocástica y métodos deterministas sin afirmar que la aleatoriedad supera límites de computabilidad o el problema general de la parada.
- Si una directora por proyecto reduce interferencias en comparación con varias directoras compartiendo dirección; es una observación de experiencia, no una ley universal.

Estas líneas permanecen como investigación. No autorizan experimentos, cambios normativos ni implementaciones por sí solas.

## 8. Contradicciones, incertidumbres y verificaciones pendientes

1. **Zoftly:** la dirección que figura en Cytryna Issue #15 contradice la corrección del gAto sobre el rol de Sigrid y la responsabilidad técnica de Zoe. Zoe Issue #10 tiene otra distribución que debe contrastarse con la instrucción más reciente. No resolver por suposición.
2. **Katarina:** casa canónica y versión base no decididas. ResKata debe preservarse íntegramente.
3. **Host local:** no se ha demostrado un host real compatible con `softly-bridge/1`; la inspección de C: y D: no está acreditada.
4. **D:** las rutas propuestas no equivalen a existencia física ni permisos comprobados.
5. **Sincronizador:** Sigrid Issue #1 está estacionada; PR #2 sigue abierto y Draft. No está aceptado ni autorizado para datos reales.
6. **Lina CI:** no hay causa raíz demostrada para los runs opacos. Los eventos documentales #15–#17 son anomalías observadas, no explicación causal.
7. **Princeps:** el mecanismo de memoria causal está documentado e implementado en una iteración, pero falta evidencia de validación funcional reproducible en Godot 4.6.
8. **Nueve PDF históricos de Katarina:** su identidad fue reconciliada por SHA comunicados por Dirección en la auditoría; no fueron leídos semánticamente en esa tarea. No confundirlos con los tres PDF de esta Fase 1.
9. **Repositorios Katarina/ResKata:** la consulta de `README.md` devolvió 404; no se inspeccionó el árbol completo ni se demuestra ausencia del repositorio.
10. **Issues y documentos:** los estados de GitHub pueden cambiar después del corte. La siguiente instancia debe consultar el registro vigente antes de actuar.

## 9. Límites de ejecución y acciones no autorizadas

En esta Fase 1:
- No se ejecutó Runtime ni se propuso reactivarlo.
- No se ejecutaron scripts, workflows, PowerShell ni código de los proyectos.
- No se accedió a la consola Windows ni al escritorio local.
- No se inspeccionó físicamente C: o D:, no se creó ni reparó el espejo y no se inició sincronización.
- No se fusionó ningún PR.
- No se modificaron los repositorios de Katarina, ResKata, Sigrid, Zoe, Warlord o Cytryna.
- No se crearon tareas, subtareas, issues, subissues, PR ni líneas nuevas de trabajo.
- No se cambió la identidad, pertenencia, permisos ni responsabilidad de Katarina ni de ninguna otra agente.
- No se modificó `SOFTLY.md`.

La única escritura de esta Fase 1 es este documento y su enlace en `CHECKPOINT.md`, registrados en un único commit.

## 10. Índice de antecedentes consultables

| Fuente | Ubicación | Consultar para |
|---|---|---|
| Gobernanza normativa | `SOFTLY.md` | Identidad, autoridad, arquitectura, contratos y límites vigentes |
| Estado y continuidad | `CHECKPOINT.md` | Historia consolidada, decisiones y estado de trabajo |
| Informe previo | `docs/handoff/2026-11-22-informe-continuidad-integral.md` | Análisis más extenso de tareas, decisiones y antecedentes |
| Plan previo | `docs/handoff/2026-11-22-plan-continuidad-ejecucion.md` | Secuencia ejecutiva anterior y límites por frente |
| PDF 1 | `1.pdf`, pp. 1–24 | Escritorio, separación Sigrid/Zoe, identidad/procedencia |
| PDF 1 | `1.pdf`, pp. 25–33 y 80–88 | Relación Softly/modelo/directoras e investigaciones de arquitectura e identidad |
| PDF 1 | `1.pdf`, pp. 89–131 | Continuidad, papiros, revisión funcional y sincronizador |
| PDF 1 | `1.pdf`, pp. 216–246 | Estado del sincronizador, raíz real C:\\Escritorio y arquitectura D:\\Sigrid |
| PDF 1 | `1.pdf`, pp. 248–320 | Zoe, Lina/Princeps, integración local y continuidad de directoras |
| PDF 2 | `2.pdf`, pp. 1–18 | Auditoría Runtime, decisiones reservadas y forensics CI de Lina |
| PDF 2 | `2.pdf`, pp. 20–37 | Reconciliación de Katarina, reorganización Sigrid/Zoe y runs CI #15–#17 |
| PDF 2 | `2.pdf`, p. 7 (captura visual) | Distribución visual heterogénea del escritorio; evidencia ilustrativa, no inspección física actual |\n| PDF 2 | `2.pdf`, pp. 38–59 | Identidad integral de Katarina, ResKata, versiones y estigmergia documental |
| PDF 3 | `3.pdf`, pp. 1–15 | Deliberación final sobre Katarina, papelitos, TTL, checks y protección de identidad |

Los PDF originales son la fuente primaria de la conversación. Esta tabla permite recuperar detalles concretos sin volver a cargar rutinariamente los 394 folios.

## 11. Instrucciones para la siguiente instancia

1. Leer `SOFTLY.md` y `CHECKPOINT.md` vigentes.
2. Leer esta condensación completa.
3. No cargar los tres PDF salvo que una pregunta concreta requiera verificar un pasaje; utilizar el índice anterior.
4. Recuperar el foco de escritorio/Sigrid, Katarina y Lina, comprobando el estado actual de sus registros antes de actuar.
5. Presentar al gAto las decisiones realmente bloqueantes en lenguaje breve. No transformar cada incertidumbre en una tarea.
6. No asumir que los comentarios o commits despertaron a las directoras. Confirmar sus respuestas y evidencia.
7. Preguntar al gAto qué desea hacer a continuación. No iniciar la Fase 3 ni ejecutar trabajo adicional por inferencia.

**Regla de continuidad:** preservar la historia sin cargarla permanentemente en el contexto activo. Guardar no significa cargar todo. Recuperar el foco, verificar antes de afirmar y dejar que el gAto dirija.
