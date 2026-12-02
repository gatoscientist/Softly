---
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
snapshot: 315e06712d28e74455e5d366e11086a90866248e
status: draft_analytical_deliverable
---
# Divergencias materiales sustentadas

Clasificación: **evolución** cuando una decisión posterior sustituye deliberadamente una anterior; **conflicto** cuando dos fuentes actualmente presentadas como aplicables son incompatibles; **histórico** cuando la fuente se preserva pero ya no gobierna; **alcance distinto** cuando las afirmaciones aplican a objetos/fechas distintos; **ambigüedad** cuando falta una regla o el estado no permite resolver; **no verificable** cuando la evidencia disponible no permite concluir.

## D-01. Runtime: norma de retiro frente a artefactos con estado aceptado
**Clasificación:** evolución explícita + conflicto de estado residual.

- **Fuentes:** `SOFTLY.md` declara Runtime excluido de la arquitectura; RESET-CORE-2026-002, adendas 12.1 y 12.2, ordena su retiro de vigencia y cierre administrativo de todos los elementos dependientes. En sentido contrario, `decisions/README.md`, `decisions/ADR-0003-aislamiento-y-ledger-encadenado-mini-0.2.md` y `logs/decisions.jsonl` aún presentan Mini 0.1/0.2 como decisiones aceptadas y protocolos/resultados bajo `experiments/` los describen como ejecutados/probados preliminarmente.
- **Qué puede concluirse:** las ADR son historia de evolución, pero en este snapshot su estado/ubicación no está armonizado con la adenda vinculante de retiro. No deben reactivar Runtime ni imponer pendientes.
- **No hacer:** Briar no borra, reescribe ADRs ni cambia sus estados. Se registra la discrepancia para tratamiento autorizado.

## D-02. Molde universal: obsoleto vs referido como canónico
**Clasificación:** conflicto documental de vigencia.

- **Fuentes:** `CHECKPOINT.md` y `agents/templates/agent-generation-mold.md` dicen OBSOLETO/fuera de ruta. `docs/operating-model.md` y `docs/architecture/operational-modes-and-autocoordination.md` aún indican aplicar el molde como canónico; `agents/README.md` también remite a él como fuente vigente.
- **Impacto:** instrucciones de arranque/creación pueden hacer que una instancia siga una plantilla retirada.
- **Tratamiento:** marcar los documentos de coordinación como divergentes; requiere actualización bajo autoridad, no reinterpretación local.

## D-03. Lente de Perspectivas: retiro declarado vs sección en núcleo
**Clasificación:** evolución registrada + conflicto de consistencia.

- **Fuentes:** CHECKPOINT v2.0 registra retiro completo al 2026-12-01; `docs/changes/2026-12-01-retiro-lente-perspectivas.md` y `agents/profiles/softly-perspective-lens.md` lo identifican como retirado/histórico. `SOFTLY.md` todavía contiene la sección “Lente de Perspectivas de Katarina” con comportamiento operativo.
- **Impacto:** la fuente normativa principal conserva instrucciones incompatibles con la decisión de retiro.
- **Clasificación temporal:** el perfil lens es histórico; la sección en SOFTLY no está marcada como tal.

## D-04. Protocolo de consola: obligatorio en núcleo vs pendiente de incorporación
**Clasificación:** conflicto de activación normativa.

- **Fuentes:** `SOFTLY.md` establece consulta obligatoria previa a toda operación de consola. `docs/console-operation-protocol.md` se declara `proposed_pending_core_reference` y afirma que activación universal espera modificación por gAto; CHECKPOINT v2.0 mantiene esa decisión pendiente; `agents/README.md` también dice que la activación formal sigue pendiente.
- **Impacto:** el cuerpo del núcleo ya incorpora obligación, mientras el propio protocolo y checkpoint sostienen que aún no está formalizada.
- **Tratamiento:** no elegir unilateralmente qué fuente prevalece; escalar como contradicción normativa a gAto.

## D-05. Catálogo taxonómico 1.1.0 vs tres identidades vigentes
**Clasificación:** evolución de registro + estado residual.

- **Fuentes:** RESET-CORE-002 define tres identidades operativas (Softly, Katarina, Audeline); CHECKPOINT v2.0 refleja la estructura. `schemas/agent-taxonomy-registry.json` 1.1.0 conserva varias entradas `active-standby` (Tiffany, Tara, Thea, Tabata, Katarina 1.1.0, Melina, Audeline, Aurora, Autumn) y Camila con availability unknown. `schemas/README.md` describe el registro v2 como referencia no canónica/PR #8 NO-GO.
- **Impacto:** un consumidor del registry 1.1.0 puede interpretar agentes retirados como disponibles; la evidencia del campo dice disponibilidad declarada, no proceso activo, pero el conjunto tampoco representa el reset vigente.
- **Tratamiento:** identificar 1.1.0 como histórico/legacy o revisar el vínculo de catálogo por decisión de gAto; no modificar aquí.

## D-06. Handoff: tarea central vs esquema no exige vínculo de tarea
**Clasificación:** desajuste contractual/ambigüedad.

- **Fuentes:** `SOFTLY.md` y `contracts/README.md` hacen de la tarea la unidad canónica; `agents/templates/handoff.md` requiere incluir `TASK_ID` si existe. `schemas/handoff.schema.json` lo describe como ID estable “cuando” está vinculado, pero `task_id` no figura en la lista `required`, mientras sí exige `assignment_id`.
- **Impacto:** el schema permite transferencias no ligadas a una tarea y no fuerza trazabilidad de ciclo de vida.
- **Clasificación:** no necesariamente contradicción si se permiten handoffs ad hoc; falta una regla de excepción explícita frente al mandato task-centric.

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

## D-12. Cobertura de auditoría declarada
**Clasificación:** limitación verificable, no contradicción de fuentes.

- El tree recursivo completo se verificó; la inspección de contenido en esta interacción fue selectiva. Los documentos de investigación previos también distinguen inspección de árbol de lectura selectiva (p.ej., coordinación universal).
- El inventario separa lectura directa (R) y metadata-only (M). No se declara contenido íntegro revisado para rutas M. Esta limitación impide aceptar el criterio de “cada documento leído y contrastado” aunque sí permite evidenciar divergencias materiales de alto impacto.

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


## D-16. Obligaciones universales de hilo/incidencia sobreviven en índice de logs
**Clasificación:** conflicto entre regla histórica y molde actualizado.

- `logs/threads/README.md` contiene una sección que declara que agentes nuevos/migrados deben cumplir universalmente «Guarda esta incidencia» y «Cierra el Hilo», incluyendo Softly.
- `agents/templates/agent-generation-mold.md` marca explícitamente como obsoleta la herencia universal de esas capacidades y prohíbe activarla como requisito de agentes nuevos o trabajos actuales.
- El README de logs es un índice de uso vigente (no se identifica como snapshot histórico) y puede imponer obligaciones retiradas. Debe distinguirse la regla histórica del procedimiento actual; Briar no edita el índice ni resuelve el mandato.
