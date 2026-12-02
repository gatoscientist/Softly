---
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
snapshot: 315e06712d28e74455e5d366e11086a90866248e
status: complete_pending_gAto_acceptance
---
# Divergencias materiales sustentadas

Clasificación: **evolución** cuando una decisión posterior sustituye deliberadamente una anterior; **conflicto** cuando dos fuentes actualmente presentadas como aplicables son incompatibles; **histórico** cuando la fuente se preserva pero ya no gobierna; **alcance distinto** cuando las afirmaciones aplican a objetos/fechas distintos; **ambigüedad** cuando falta una regla o el estado no permite resolver; **no verificable** cuando la evidencia disponible no permite concluir.

## D-01. Runtime: norma de retiro frente a artefactos con estado aceptado
**Clasificación:** evolución explícita + referencia administrativa desactualizada.

- **Fuentes:** `SOFTLY.md` declara Runtime excluido de la arquitectura; RESET-CORE-2026-002, adendas 12.1 y 12.2, ordena su retiro de vigencia y cierre administrativo de todos los elementos dependientes. En sentido contrario, `decisions/README.md`, `decisions/ADR-0003-aislamiento-y-ledger-encadenado-mini-0.2.md` y `logs/decisions.jsonl` aún presentan Mini 0.1/0.2 como decisiones aceptadas y protocolos/resultados bajo `experiments/` los describen como ejecutados/probados preliminarmente.
- **Qué puede concluirse:** las ADR son historia de evolución, pero en este snapshot su estado/ubicación no está armonizado con la adenda vinculante de retiro. No deben reactivar Runtime ni imponer pendientes.
- **No hacer:** Briar no borra, reescribe ADRs ni cambia sus estados. Se registra la discrepancia para tratamiento autorizado.

## D-02. Molde universal: ratificación posterior vs índices/modelos heredados
**Clasificación:** evolución explícita + referencias históricas no reconciliadas.

- **Fuentes:** `archive/CHECKPOINT-1.8.0-2026-12-02.full.md`, sección «Molde universal de agentes e control Inose», registra que gAto confirmó el molde como artefacto oficial en producción e indicó que no debe tratarse como propuesta pendiente. En contraste, `agent-generation-mold.md` y `agents/templates/README.md` contienen marcas de obsolescencia heredadas; `docs/operating-model.md`, `docs/architecture/operational-modes-and-autocoordination.md` y `agents/README.md` lo describen como canónico.
- **Impacto:** el archivo y sus índices no presentan un estado único; el checkpoint archivado y el mandato expreso más reciente restauran la autoridad productiva del molde. No se puede inferir qué partes antiguas del propio cuerpo deben restaurarse o excluirse sin reconciliar versión y alcance.
- **Tratamiento:** retirar la afirmación anterior de que el molde está retirado. Documentar la ratificación y la discrepancia de cabeceras, sin cambiar fuentes.

## D-03. Lente de Perspectivas: retiro aceptado vs rastros históricos
**Clasificación:** evolución explícita; no se sostiene el conflicto nuclear anterior.

- **Fuentes:** la orden de retiro de la tarea `934f859d-7223-4138-a28f-402affecbe51.md`, `docs/changes/2026-12-01-retiro-lente-perspectivas.md` y el checkpoint 1.8 registran retiro e implementación. La alineación explícita de gAto en `archive/CHECKPOINT-1.8.0-2026-12-02.full.md` confirma que la decisión fue tomada y la entrega aceptada con observaciones. El perfil antiguo se conserva como antecedente histórico. Las menciones de perspectivas en otros agentes, como la cápsula interna de Katarina, son objetos diferentes.
- **Impacto:** evitar reactivar el mecanismo o tratar su aceptación como pendiente. La matriz de estados debe describir restos documentales por alcance, no afirmar que el núcleo vigente sigue imponiendo el Lente retirado.
- **Tratamiento:** se retira el falso positivo «SOFTLY mantiene sección activa del antiguo Lente»; toda mención residual exige verificar a qué lente/objeto se refiere.

## D-04. Protocolo de consola: activación normativa y referencias desfasadas
**Clasificación:** norma explícita + índices no reconciliados.

- **Fuentes:** `SOFTLY.md` incorpora el protocolo universal de operación de consola como instrucción obligatoria. El checkpoint 1.8 conserva un estado anterior que decía que faltaba la referencia en el núcleo; más adelante, la alineación de gAto confirma que está incorporado en la norma. `docs/console-operation-protocol.md`, `agents/README.md` y otros índices conservan `proposed_pending_core_reference` o pendiente.
- **Impacto:** el núcleo ya contiene la obligación y los índices/documento auxiliar no actualizan el estado. No corresponde presentar la activación como pendiente.
- **Tratamiento:** registrar el rezago de referencias; no cambiar la norma ni su alcance desde esta auditoría.

## D-05. Catálogo taxonómico 1.1.0 vs tres identidades vigentes
**Clasificación:** evolución de registro + estado residual.

- **Fuentes:** RESET-CORE-002 define tres identidades operativas (Softly, Katarina, Audeline); CHECKPOINT v2.0 refleja la estructura. `schemas/agent-taxonomy-registry.json` 1.1.0 conserva varias entradas `active-standby` (Tiffany, Tara, Thea, Tabata, Katarina 1.1.0, Melina, Audeline, Aurora, Autumn) y Camila con availability unknown. `schemas/README.md` describe el registro v2 como referencia no canónica/PR #8 NO-GO.
- **Impacto:** un consumidor del registry 1.1.0 puede interpretar agentes retirados como disponibles; la evidencia del campo dice disponibilidad declarada, no proceso activo, pero el conjunto tampoco representa el reset vigente.
- **Tratamiento:** identificar 1.1.0 como histórico/legacy o revisar el vínculo de catálogo por decisión de gAto; no modificar aquí.

## D-06. Handoff: opcionalidad conceptual vs obligatoriedad estructural
**Clasificación:** conflicto de contrato/interoperabilidad.

- **Fuentes:** `docs/architecture/task-centric-coordination.md`, sección 4, dice que `task_id` es opcional cuando el handoff no está vinculado a una tarea registrada. `schemas/handoff.schema.json`, en cambio, lo incluye en `required` y exige string no vacío.
- **Impacto:** un handoff ad hoc permitido por el contrato conceptual no puede validarse con el schema vigente. La obligación de task_id cuando sí existe tarea está correctamente expresada; falta representar la excepción.
- **Tratamiento:** se registra como brecha de serialización; la auditoría no cambia schema ni contrato.

## D-07. Checkpoint de Briar: bloqueo antiguo frente a nueva instrucción de acceso
**Clasificación:** evolución de tarea / checkpoint desactualizado.

- **Fuentes:** TASK.md actualizado incorpora protocolo de Git Trees API, afirma que la consulta recursiva funciona y aporta snapshot con 261 entradas y `truncated:false`; TASK-CHECKPOINT anterior registra como bloqueo la imposibilidad de enumerar árbol.
- **Impacto:** la huella de continuidad no refleja el mandato y evidencia recién incorporados; seguirla literalmente detendría trabajo que la tarea ordena continuar.
- **Corrección de ejecución:** se revalidó el endpoint y el árbol, por lo que el bloqueo anterior queda refutado para la ruta Git Trees API. El checkpoint se debe actualizar con el resultado actual.

## D-08. ADR y README de decisiones no representan un único estado
**Clasificación:** conflicto de índice y procedencia.

- `decisions/README.md` lista ADR-0001/0002/0003 y afirma 0002 aceptada actualizando el alcance de runtime, aunque el núcleo y reset posterior excluyen Runtime.
- `logs/decisions.jsonl` preserva decisiones anteriores y marca auditoría independiente pendiente.
- El archivo ADR-0003 identifica corte y resultado reportado, y correctamente niega validación de producción; no obstante, no incluye la clasificación posterior de cierre administrativo.
- El historial es válido; el índice debe distinguir explícitamente antecedente sustituido de decisión vigente.

## D-09. Estados de investigación y artefactos vacíos de evaluación
**Clasificación:** alcance distinto; sin conflicto directo.

- `research/coordination/README.md` y la decisión de gAto indican que Alternativa B es dirección de investigación, no implementación ni piloto.
- `experiments/README.md` y `evaluations/README.md` declaran que los subdirectorios contienen solo README de preparación, sin protocolos/resultados nuevos del área de coordinación.
- Esto es consistente con la norma de no inferir ejecución desde diseño; debe conservarse como estado “diseñado/no ejecutado”.

## D-10. Versiones y estados de paquetes/identidades
**Clasificación:** histórico/alcance distinto, con verificabilidad parcial.

- Handoff Katarina 2.0.0 (2026-11-15) describe diseño acordado y paquete aún no actualizado en ese corte. RESET-CORE-002 y registry v2 refieren Katarina 3.1.0; el checkpoint actual describe Katarina activa sin detallar versión en la misma línea.
- Son cortes temporales y repositorios distintos, no conflicto automático. Requiere comparar paquete canónico de Katarina y registro v2 fuera de este repositorio para verificar versión actual.
- Softly en registry v2 aparece 1.0.0 mientras SOFTLY.md está versionada 2.0.0; podría representar versión de identidad y versión de documento, pero no hay explicación explícita en el registro: ambigüedad de semántica.

## D-11. Cierre/aceptación de tareas
**Clasificación:** estado histórico no actualizado.

- TASK-000 está `delivered` y pendiente de aceptación de gAto; no se debe inferir aceptada por su entrega o antigüedad.
- TASK-2026-003 está `ready`, con siguiente acción en deliberación directa y dependencias de archivos ESS-Lab no presentes en el árbol Softly. Estado ready no demuestra recepción/inicio.
- Tareas del reset y cierres administrativos deben distinguirse de aceptación técnica conforme a sus contratos.

## D-12. Cobertura de lectura y alcance de los resultados
**Clasificación:** cobertura semántica completa de blobs del snapshot verificada.

- El árbol contiene 216 blobs: 201 Markdown, 10 JSON, 4 JSONL y un `.gitattributes`.
- El inventario asigna `R` a los 216 blobs y `M` a 45 entradas de tipo tree (directorios). El contenido textual fue leído desde el ref fijado; los directorios se incluyen como rutas estructurales, no como documentos pendientes.
- La cobertura de lectura no equivale a validación experimental, auditoría externa ni aceptación de gAto. Los informes distinguen esos niveles.

## D-13. RESET-CORE-002 clasificado como legado inactivo
**Clasificación:** conflicto de estado documental.

- `archive/v1.0-legacy/README.md` incluye explícitamente RESET-CORE-2026-002, sus dictámenes y rectificaciones dentro de la superficie histórica inactiva “de Softly 1.1”. En contraste, `docs/governance/RESET-CORE-2026-002.md` se identifica como orden vigente v1.2.0, y CHECKPOINT v2.0 la cita como fuente de identidad/Runtime y continuidad.
- El archivo de archive aclara que su clasificación es semántica/de carga y no mueve ni reescribe fuentes. Aun así, su afirmación de “no prevalece sobre contratos 1.1” puede inducir a tratar la orden actual como no operativa.
- La clasificación histórica no debe aplicarse a la orden vigente sin una actualización explícita del índice, bajo autoridad de gAto.

## D-14. Softly v2.0 se presenta simultáneamente como versión puente 1.1
**Clasificación:** conflicto de versión/continuidad, probablemente transición editorial incompleta.

- Cabecera de `SOFTLY.md`: version 2.0.0, status active. CHECKPOINT v2.0.0 registra la vuelta a operación y cambios de diciembre.
- Sección final “Estado de puente hacia Softly 2.0” afirma que “Softly 1.1 es una versión puente” y deja como siguiente acción deliberar Softly 2.0, lo que parece texto de una versión anterior no actualizado.
- No se infiere qué versión o contenido debía reemplazarlo. Se registra el bloque como posible residuo de transición, sin editar el núcleo protegido.


## D-15. Tarea Runtime explícitamente fuera de norma sigue ready
**Clasificación:** conflicto de estado y mandato, material.

- `tasks/KAT-SOFTLY-RUNTIME-001.md` permanece `ready` y conserva una siguiente acción de auditoría/retirada, aunque RESET-CORE-2026-002 adendas 12.1–12.2 ordenan cierre administrativo inmediato de todo proceso, tarea, espera o estado que requiera Runtime; prohíben mantenerlo como pending/blocked/future y declaran que no requiere ejecución adicional.
- El contenido de KAT-SOFTLY-RUNTIME-001 está fechado bajo SOFTLY 1.1 y es antecedente de la implementación de retiro. Su estado no refleja la adenda superior del reset.
- No reabrir ni ejecutar la tarea por inferencia; la auditoría la registra como un estado local que debería alinearse administrativamente por el responsable/autoridad.


## D-16. Obligaciones heredadas de cierre/incidencia
**Clasificación:** evolución de modelo general y riesgo de referencia cruzada.

- `docs/architecture/agent-model-v0.1.md` incluye Cierra el Hilo y Guarda esta incidencia como protocolos universales. `docs/architecture/general-agent-model-principles-v0.1.md` aclara que los calendarios y responsabilidades son reglas de proceso particulares, no principios transversales universales. `logs/threads/README.md` conserva lenguaje imperativo para agentes nuevos/migrados. La alineación posterior de gAto y el molde vigente ratificado el 2-12 dejan obsoleta la herencia universal anterior.
- **Impacto:** el índice de hilos puede hacer que se importen obligaciones antiguas en contextos donde ya no aplican. No se debe borrar su historia ni generalizar la regla a toda familia de agentes.
- **Tratamiento:** clasificar como referencia heredada que requiere lectura contextual; no como conflicto con el molde actualmente ratificado.
