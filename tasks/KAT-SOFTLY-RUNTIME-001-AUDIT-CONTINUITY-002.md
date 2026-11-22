# KAT-SOFTLY-RUNTIME-001 — Informe de continuidad 002

**Tipo:** actualización versionada de auditoría  
**Repositorio:** gatoscientist/Softly  
**Rama de entrega:** audit/kat-softly-runtime-001  
**Corte de referencias:** 2026-11-22  
**Estado:** cobertura documental de refs casi completa; nueve blobs PDF pendientes de lectura binaria. No declarar auditoría terminada.

## 1. Aceptación y reconciliación del mandato

Se acepta KAT-SOFTLY-RUNTIME-001-CONTINUITY-002. La aceptación y el inicio de ejecución quedaron registrados en Softly Issue #14, comentario 7077744822.

| Artefacto | Ref | Blob SHA | Resultado |
|---|---|---|---|
| SOFTLY.md | main y audit/kat-softly-runtime-001 | 29e966aae62529b04a0f2adbbee8082823e136a0 | Coinciden; Softly 1.1.0, Prompting + Contratos + GitHub, Runtime excluido. |
| CHECKPOINT.md | main y audit/kat-softly-runtime-001 | cc3e1804b461167d797cc80598de25f070e9fb1a | Coinciden; mantiene exclusión y cierre administrativo. |
| Papiro original KAT-SOFTLY-RUNTIME-001 | audit/kat-softly-runtime-001 | ca71c0e84cf6f04cfc469206ecff32c520ee5ec0 | Leído íntegramente. |
| Continuidad 002 | audit/kat-softly-runtime-001 | 468192c341fd26e9c97b321b3ff64f0d535adaf9 | Leído íntegramente. |
| Informe de auditoría anterior | audit/kat-softly-runtime-001 | 88916a16e98c93f6d3239e679e114e8df2b27f7c | Conservado como versión anterior; sus conteos de cobertura quedan supersedidos por este informe. |

**Issue #14:** abierta; sin assignees ni labels visibles en la consulta.  
**PR #16:** abierto, Draft, no fusionado; 13 commits, 8 archivos cambiados; base main SHA 46a6c8fada0f01e9a1c67ea37da72b7a19561179; head audit/kat-softly-runtime-001 SHA aa94c6dbc8caad065ae5f4a9e2c12e1bde05a4e2 al corte pre-publicación de esta actualización. La bandera mergeable fue devuelta como false. No se intentó fusionar.

El PR contiene seis archivos iniciales de auditoría, más el informe versionado de continuidad y el papiro CONTINUITY-002: ocho archivos en total. Los ocho fueron leídos y sus parches inspeccionados. Los enlaces relativos comprobables en los índices modificados resuelven correctamente.

## 2. Inventario reproducible de refs

Se consultaron las referencias de ramas, pull requests y tags. Todos los árboles recursivos consultados devolvieron truncated=false.

### 2.1 Ramas

| Ref | HEAD commit SHA | Entradas / blobs / directorios | Ahead / behind respecto de main |
|---|---|---:|---:|
| main | 46a6c8fada0f01e9a1c67ea37da72b7a19561179 | 212 / 175 / 37 | base |
| cleanup/stigmergic-softly-2026-11-16 | 762fe1e94d748dbe60fe3582ee13517813972a9b | 289 / 240 / 49 | 1 / 68 |
| fix/f03-recover-ledger | dc10693e48d2319b6f774e3a3b490a8683996d36 | 152 / 117 / 35 | 5 / 519 |
| fix/registry-v2-regv2-2026-11-16 | 1e7ab79364e5efe34554adaae47243226d266e07 | 281 / 231 / 50 | 16 / 104 |
| governance/continuity-preservation-reset-002 | 4739ec3562b3229a32163b167630a39386dfa1e5 | 287 / 238 / 49 | 1 / 70 |
| governance/reset-002-continuity-preservation | 14c91c514cdc73e86cab51d4c5e127ed9e4383a1 | 287 / 238 / 49 | 1 / 70 |
| maintenance/softly-housekeeping-2026-11-20 | e8c03c0e2476ecdc7021b5c8b50a91064303aae2 | 209 / 173 / 36 | 1 / 17 |
| migration/registry-v2-reset-core-002 | 9ed9fabcd44aa33d3e5f25b54c88751ef42c3ed2 | 280 / 230 / 50 | 13 / 104 |
| recovery/AUD-20261116-001 | 8ea5952b657d26ff7fd8b5dd7cdcb5fa6eb5651d | 248 / 201 / 47 | 3 / 267 |
| audit/kat-softly-runtime-001 | aa94c6dbc8caad065ae5f4a9e2c12e1bde05a4e2 | 215 / 178 / 37 | rama de entrega al corte pre-publicación |

Ahead/behind corresponde a la comparación Git de cada head contra main; no equivale a cantidad de archivos exclusivos ni a estado de aceptación.

### 2.2 Pull refs y tags

La enumeración de refs devolvió diez heads de rama, nueve refs pull y cero tags.

- refs/pull/4/head → 8ea5952b657d26ff7fd8b5dd7cdcb5fa6eb5651d.
- refs/pull/8/head y refs/pull/8/merge → 9ed9fabcd44aa33d3e5f25b54c88751ef42c3ed2 y a7c635d19760f90ffd2f5a1f7afdd627bb24f716.
- refs/pull/9/head y refs/pull/9/merge → 4739ec3562b3229a32163b167630a39386dfa1e5 y 18127c68dd6e33152888b30a220a29ea17031522.
- refs/pull/10/head y refs/pull/10/merge → 1e7ab79364e5efe34554adaae47243226d266e07 y 29e3892bf6e627a73dbd24fd64b9d3a68e17c3ef.
- refs/pull/16/head y refs/pull/16/merge → aa94c6dbc8caad065ae5f4a9e2c12e1bde05a4e2 y a5616db3281c4a236e6bda6afa7dda5d19aa8a62.

Los cuatro árboles merge consultados respondieron truncated=false. Los árboles de PR #9, #10 y #16 no aportaron blobs nuevos respecto de los heads ya inventariados. El árbol sintético refs/pull/8/merge sí contiene un blob adicional: CHECKPOINT.md SHA deb196e844db8291c0a6f4a74708602f83862e04. Se leyó; confirma Prompting + Contratos + GitHub y Runtime excluido. No introduce código Runtime. Este blob se cuenta una sola vez en la deduplicación total.

No se encontró refs/tags/* en la consulta de tags.

### 2.3 Deduplicación por SHA

Corrección metodológica del informe anterior:

- Ocho ramas preexistentes no principales: 1.668 apariciones de blobs en sus árboles.
- Esas apariciones se reducen a 160 contenidos únicos fuera de main al deduplicar por SHA.
- La rama de auditoría aporta ocho blobs únicos de los ocho archivos que aparecen en el diff de PR #16.
- refs/pull/8/merge aporta un blob adicional, CHECKPOINT.md SHA deb196e844db8291c0a6f4a74708602f83862e04. refs/pull/16/merge aporta otro blob adicional y obsoleto: el informe de continuidad con SHA 66ba3867f57232d601e116539978f3f0b62f028f, anterior al blob actual 21e4ec8283a282b39bf43b4438dec44268286ebe.
- Total: 345 contenidos únicos en los heads y merge refs examinados, incluidos 175 blobs de main.
- 336/345 contenidos únicos fueron leídos: 175 de main y 161 fuera de main.
- Los nueve contenidos restantes son PDF binarios. Por tanto, no quedan 1.651 documentos distintos pendientes: esa cifra anterior contaba apariciones repetidas entre árboles.

Distribución de los 170 contenidos únicos fuera de main: 144 Markdown, 9 PDF, 1 TXT, 4 JSONL, 7 JSON, 1 archivo .head y 4 Python. Los cuatro Python son las dos versiones de runtime.py y test_runtime.py en las ramas F-03 y recovery.

## 3. Clasificación de hallazgos nuevos y reconciliados

### A — Superficie activa: exclusión normativa correcta

| Hallazgo | Ruta y SHA | Contexto | Fundamento | Acción |
|---|---|---|---|---|
| A-18 | main/SOFTLY.md — 29e966aae62529b04a0f2adbbee8082823e136a0; main/CHECKPOINT.md — cc3e1804b461167d797cc80598de25f070e9fb1a | El núcleo permitido es Prompting + Contratos + GitHub y Runtime está excluido. Los mismos SHA aparecen en la rama de auditoría. | Fuente normativa actual, consistente y verificada en ambas refs. | Preservar sin cambios. |
| A-19 | PR #16: decisions/README.md — 7e98826e5ccba079420974c1ba766e8c302e3efd; experiments/protocols/README.md — 2cbbe11d5b31e4c52ba7b57f3b316997b4d02786; experiments/results/README.md — e5b8177334eabd07a455fb397ea9c77e81499927; research/coordination/README.md — e0d24b95b711de4aec742fc11140f6513ca0c886; archive/README.md — 6567622ae372de787b21cb72ca55fd3eb92d4b2e | Los índices corregidos identifican Runtime Mini como historia, aclaran archivos ausentes, distinguen investigación no normativa y arreglan referencias cruzadas. | El contenido no presenta Runtime como vigente; los parches fueron revisados. El PR sigue Draft y no integrado. | Mantener en PR #16 para revisión; no fusionar. |
| A-20 | refs/pull/8/merge: CHECKPOINT.md — deb196e844db8291c0a6f4a74708602f83862e04 | Snapshot sintético de merge; líneas 25-26 excluyen Runtime de Softly 1.1. | Referencia negativa consistente, no implementación. | Preservar como ref sintética; no confundir con merge aceptado. |

### B — Legado histórico preservado

| Hallazgo | Ruta y SHA | Contexto | Fundamento | Acción |
|---|---|---|---|---|
| B-18 | recovery/AUD-20261116-001/softly-runtime/runtime.py — 77eac417b7a2b5a612b33803069997b13fe8bb61; test_runtime.py — 3bc068907c7c2e5d061b90dbc9bdd35344fe7b7c; manifest.json — 5ccf4e2969c0c548c8b755ed31a8822987e00880; events.head — 5e3f8f7bb1d656dedade88879ddf86a95550fea9; events.jsonl — e69de29bb2d1d6434b8b29ae775ad8c2e48c5391 | Runtime Mini 0.2 y sus pruebas permanecen en la rama recovery. | PR #4 está cerrado, sin merge, con título SUPERSEDIDO; su descripción declara cierre por supersesión documental y preservación de la rama. README/SOFTLY/CHECKPOINT de esa línea de historia distinguen documentación, cierre y no disponibilidad operativa. | Preservar íntegramente rama, PR, código y evidencia. No ejecutar ni borrar. |
| B-19 | recovery/AUD-20261116-001/decisions/ADR-0001-laboratorio-documental-antes-de-runtime.md — 035e368f1dbefda9c64d0ee4af6838fa564c2661; decisions/ADR-0002-incorporacion-runtime-mini-0.1.md — 0209612a63d0f10cddd499f8aaa5f8b5073dac95; experiments/protocols/EXP-20261114-001-runtime-mini-enforcement.md — 75483596210065dcb1e6eae17f8faec725f668e2; EXP-20261114-002-runtime-mini-0.2-isolation-ledger.md — ef6f84644b555775a97b01e6bf2de5154c2b7bc7; experiments/results/RES-20261114-001-runtime-mini-katarina.md — ca6aaf53c3bf349cbaa9f0932fee83ee7ad5f173; RES-20261114-002-runtime-mini-0.2-katarina.md — dc1eaf2fbe73c754718d5ca395318c553c15f59d | Decisiones, protocolos y resultados de Mini 0.1/0.2, incluidos reportes de pruebas preliminares y sus límites. | Artefactos históricos de una etapa anterior; no son normativa vigente ni prueban un servicio Runtime disponible en main. | Preservar; no reescribir ni reactivar. |
| B-20 | cleanup/stigmergic-softly-2026-11-16/Katarinasay/inbox/ORDEN-RETIRADA-NO-RUNTIME-RESET-CORE-002.md — fa1da775bb0d31a1407bddf58fdbaffc4e0351e2; Audelinesay/inbox/ENCARGO-AUDITORIA-RETIRO-NO-RUNTIME-RESET-CORE-002.md — 06e5e4fbe05270917490a3c3031c280c9671e758 | Orden y encargo históricos que prohíben Runtime y exigen preservar ramas/evidencia. | Documentación de retiro no integrada; no contiene componente ejecutable. | Preservar. |
| B-21 | cleanup/stigmergic-softly-2026-11-16/docs/governance/INFORME-EJECUCION-LIMPIEZA-ESTIGMERGICA-2026-11-16.md — c39fcf65a919c36d3f8eaa576eeb8cc53be3054b | El informe declara que no intervino Runtime ni KAT-006 y que no había base probatoria para borrar ramas. | Registro de mantenimiento histórico, no mandato actual adicional. | Preservar. |
| B-22 | maintenance/softly-housekeeping-2026-11-20/SOFTLY.md — 25a6ee8eb277983440d11f285573fca674e8b4f5; CHECKPOINT.md — 8272fc0ed46ad92cd1ab97826eb1ed8a03b8786e | Snapshot de Softly 1.1 que excluye Runtime y mantiene KAT-006 cerrado administrativamente. | Rama de mantenimiento divergida, sin PR asociado; no cambia main. | Preservar como snapshot de rama; no tratar como autoridad adicional. |

| B-23 | refs/pull/16/merge/tasks/KAT-SOFTLY-RUNTIME-001-AUDIT-CONTINUITY-002.md — 66ba3867f57232d601e116539978f3f0b62f028f | El merge ref sintético conserva una versión anterior del informe, mientras el head actual contiene SHA 21e4ec8283a282b39bf43b4438dec44268286ebe al corte de inspección. | Snapshot de PR no fusionado y desfasado; no es la versión actual del entregable ni altera main. | Preservar como evidencia de la ref pull; no tratarlo como estado actual ni intentar fusionar. |

### C — Investigación o propuestas no normativas

| Hallazgo | Ruta y SHA | Contexto | Fundamento | Acción |
|---|---|---|---|---|
| C-11 | fix/registry-v2-regv2-2026-11-16/schemas/agent-taxonomy-registry.json — 079481b0bf19c6cf160757d4357b2ab1c6c5feeb; schemas/agent-taxonomy.schema.json — 0f7c7da25a7de0846705594c090fc555a30c64b4; migration/registry-v2-reset-core-002/schemas/agent-taxonomy-registry.json — 8057b3d1666f3781a212f1858843db2569f27c65; schemas/agent-taxonomy.schema.json — 670d2d94f13ccbedc2c0688afaadb18f5978d87b | Los esquemas v2 incluyen runtime_policy = excluded-and-administratively-closed. PR #8 está abierto sin merge y PR #10 abierto Draft sin merge. | Propuestas de registro no integradas; expresan exclusión, no Runtime operativo. Los cuatro JSON son sintácticamente válidos. | Preservar; no modificar schemas ni inferir aprobación de su presencia en PR. |
| C-12 | governance/continuity-preservation-reset-002/docs/governance/PRINCIPIO-CONTINUIDAD-PRESERVACION-RESET-CORE-002.md — 0e6eb0160cb9decad70977e8ebc5405c59629d7d; governance/reset-002-continuity-preservation/docs/governance/RESET-CORE-2026-002-PRINCIPIO-CONTINUIDAD-PRESERVACION.md — 681075ff94cb07849b33f5c26ff908337979e0fc | Principios documentales de continuidad que expresamente dicen que no reabren Runtime ni KAT-006. | Ramas no integradas; no cambian la norma de main. | Preservar como propuestas documentales. |
| C-13 | fix/f03-recover-ledger/research/syntheses/2026-11-13-de-agentes-que-construyen-agentes.md — 1872a1553682e7e2823476a53f663f714a679a6d; cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-diagnostico-capacidad-y-matriz-dependencias-softly.md — e019c55617bc07459f2e6ed1a3496434b89e15c5; cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-informe-final-investigacion-trabas-futuras-softly.md — c7ec5394a29d3320bafc70d6f33f1569e33d8175; cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-registro-evidencia-y-contrastes-softly-audeline-katarina.md — 5304093757486b081f2a97bf6bdd76eb029dbd0b | Describen Runtime Mini como artefacto experimental en cortes de noviembre y distinguen código de integración, despliegue y capacidad disponible. También comparan runtimes de TITAN/Cytryna. | Informes de investigación y revisión, no autoridad normativa. No autorizan reintroducir Runtime en Softly 1.1. | Preservar como investigación consultable. |
| C-14 | cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-informe-inicial-softly-arquitectura-minimalista.md — 9c81cb2e2a8603d991f531149bab64e65f0d4383; cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-investigacion-preliminar-trabas-futuras-softly.md — bea2c4d1c03b0177f315feca88338af178ca1c83; cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-registro-evidencia-y-contrastes-softly-audeline-katarina.md — 5304093757486b081f2a97bf6bdd76eb029dbd0b; cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-respuesta-softly-handoff-kat-002-fase-IV.md — 7699facada54647233657c932923cfc101bc9915; cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-revision-critica-softly-reconstruccion-integrada-fase-IV-v0.1.md — 2268ae6e2355cfdcdb923cebf1dab891334ef1b3; cleanup/stigmergic-softly-2026-11-16/Softlysay/entregable/2026-11-16-revision-final-softly-reconstruccion-integrada-fase-IV-v0.2.md — e3612d0855a79482ffd8f997c49007e0e38983af | Deliberaciones sobre arquitectura minimalista, definición/coordinación/ejecución, runtime de otros productos y límites de automatización. | Investigación conceptual y contrastes históricos. Distinguen documento, activación, ejecución y evidencia. | Preservar; no elevar propuestas a norma. |
| C-15 | migration/registry-v2-reset-core-002/docs/governance/MIGRACION-REGISTRO-IDENTIDADES-V2-RESET-CORE-002.md — 12e21458b8dbae972b5fe9000724f7aca29e9099; PROPUESTA-REGISTRO-IDENTIDADES-CAPACIDADES-RESET-CORE-002.md — 00769de95deefb4c0effb8c25989ef1c6ef08e00 | El modelo v2 declara Runtime cerrado y la propuesta anterior como supersedida; no incorpora una entidad Runtime. | Propuesta documental en PR #8, sin merge. | Preservar; no modificar ni asumir aprobación. |

### D — Ambiguo o pendiente de evidencia/decisión

| Hallazgo | Ruta y SHA | Contexto | Fundamento | Decisión/acción |
|---|---|---|---|---|
| D-03 (continúa abierto) | fix/f03-recover-ledger/softly-runtime/runtime.py — 07e0accab4398d984d7df8c4dda8bd44ebf0b4aa; test_runtime.py — a5eb42d1ca29151728f270a2480005033cd4ecf4; manifest.json — 5ccf4e2969c0c548c8b755ed31a8822987e00880; events.head — 5e3f8f7bb1d656dedade88879ddf86a95550fea9; events.jsonl — e69de29bb2d1d6434b8b29ae775ad8c2e48c5391; README.md — e69fbb8096abcbc17aef3cd9f9d7a87991c6cfd8; SOFTLY.md — 506e5238ec07e0060bccdfc8bf03a0a11326e951; F-03 review — 6360e22271b62691f84e3e5bb2915daa5b2d736d; hilo F-03 — 562bf3e82ab25bc818ec333ae3f21b4ed4b7305c; ADR-0002 — 0209612a63d0f10cddd499f8aaa5f8b5073dac95; EXP-002 — ef6f84644b555775a97b01e6bf2de5154c2b7bc7; RES-002 — dc1eaf2fbe73c754718d5ca395318c553c15f59d | README línea 3 y 58 y SOFTLY líneas 4, 11 y 94 presentan Mini 0.2 como prototipo incluido en el alcance de esa rama, con 6/6 pruebas reportadas, pero expresamente no Validado ni Operativo para producción. F-03 review dice que no ejecutó unittest ni py_compile sobre los blobs exactos y que F-03 no estaba listo para retest/cierre. La rama tiene HEAD dc10693..., 5 commits ahead / 519 behind main, y no aparece asociada a PR. | Hay una afirmación positiva de alcance Runtime en una rama divergida y código presente, pero no evidencia de despliegue ni autorización vigente. La limpieza de otra rama la llama histórica, pero esa rama no está integrada y no resuelve el estado formal de fix/f03. | Mantener D-03 sin resolver. gAto debe confirmar si la rama es legado cerrado a preservar o si conserva algún mandato activo. No modificar, ejecutar ni borrar. |
| D-04 | Nueve blobs PDF bajo eL arenero del gAto (ver lista abajo). | El conector GitHub no pudo entregar el contenido binario: fetch_blob falla al decodificarlo; fetch_file con encoding base64 devuelve contenido vacío. Las consultas raw tampoco pudieron recuperar el archivo. | Las rutas y documentos que los citan sugieren material de investigación de Softly/TITAN/Cytryna, pero no he leído su contenido. No es correcto asignarles C definitivo solo por el nombre. | Requiere acceso binario o que gAto adjunte los nueve PDF para lectura. Hasta entonces, D-04 bloquea la cobertura documental completa. |

| D-05 | refs/pull/16/head — aa94c6dbc8caad065ae5f4a9e2c12e1bde05a4e2; refs/pull/16/merge — a5616db3281c4a236e6bda6afa7dda5d19aa8a62; árbol merge, tasks/KAT-SOFTLY-RUNTIME-001-AUDIT-CONTINUITY-002.md — 66ba3867f57232d601e116539978f3f0b62f028f | El head actual y el merge ref no coinciden en el blob del informe; el PR devuelve mergeable=false. | La ref sintética no se ha actualizado al último contenido del head. No se puede asumir que el merge snapshot represente el diff actual. | No fusionar ni rebasar. Mantener Draft y revisar la sincronización de refs antes de cualquier decisión futura de integración. |

#### D-04 — Inventario exacto de PDF pendientes

| Ruta | Blob SHA | Tamaño | Presencia |
|---|---|---:|---|
| eL arenero del gAto/Arquitectura de Agentes Blandos.pdf | c8d45d2e48d4605d75671f1afc0f635dad16303c | 2,270,214 bytes | 7 refs |
| eL arenero del gAto/Auditoría TITAN.pdf | f16511bace92cb0ba75a077f8110837f89952409 | 314,786 bytes | 7 refs |
| eL arenero del gAto/Auditoría de Fusión de Agentes.pdf | cfd3479003c1b34d7f8a4682473812f051248096 | 280,377 bytes | 7 refs |
| eL arenero del gAto/Auditoría y refactorización de código Titan.pdf | 2fb15f8097cf866164088dcf3514ffaa06fc9eb7 | 214,535 bytes | 7 refs |
| eL arenero del gAto/Cytryna fusión de agentes blandos en el agente duro y costo de limpieza.pdf | f771ad179983f2bfcbbef35b62e2ef774f7f702d | 164,558 bytes | 7 refs |
| eL arenero del gAto/Informe_Auditoria_TITAN_2026-11-12.pdf | 0bb722f46ca991d833221c76b8c268736e02661b | 44,362 bytes | 7 refs |
| eL arenero del gAto/Manual de Onboarding Multidisciplinario — Proyecto TITAN.pdf | 1f05e1c5e1615f510908f3148c5a4c8a9dbf792b | 568,084 bytes | 7 refs |
| eL arenero del gAto/Revisión de código y consejos - Claude.pdf | 1ca24f0f994762aa475b3a2e19363afda4e793aa | 116,916 bytes | 7 refs |
| eL arenero del gAto/Revisión de código y consejos.pdf | da9d4f097c29139a61c7ff16c91f964280f85c27 | 120,359 bytes | 7 refs |

Los nueve PDFs son nueve contenidos únicos, aunque cada SHA aparezca en siete ramas. No se contabilizaron siete copias como siete documentos distintos.

### D-01 y D-02

D-01 y D-02 permanecen exactamente como en el informe anterior. La revisión de ramas no aporta autoridad nueva para resolverlos. No se modificaron docs/governance/, SOFTLY.md, CHECKPOINT.md, schemas ni contratos canónicos. Las decisiones siguen reservadas al gAto.

## 4. Estado de PRs y referencias relacionadas

| PR | Estado | Rama | Relevancia para Runtime |
|---|---|---|---|
| #4 | Cerrado, sin merge; título SUPERSEDIDO | recovery/AUD-20261116-001 | Conserva evidencia Runtime Mini; clasificación B. |
| #8 | Abierto, no Draft, sin merge | migration/registry-v2-reset-core-002 | Migración de registro; Runtime permanece cerrado. |
| #9 | Abierto Draft, sin merge | governance/continuity-preservation-reset-002 | Principio de preservación; no reabre Runtime. |
| #10 | Abierto Draft, sin merge | fix/registry-v2-regv2-2026-11-16 | Correcciones de schema; política Runtime excluida. |
| #16 | Abierto Draft, sin merge, no mergeable | audit/kat-softly-runtime-001 | 8 archivos, 13 commits; el merge ref está desfasado respecto del head. |

No se encontró un PR asociado a fix/f03-recover-ledger. Los merge refs de PR #8/#9/#10/#16 son árboles sintéticos no fusionados. refs/pull/8/merge aporta el CHECKPOINT SHA deb196... y refs/pull/16/merge conserva el informe anterior SHA 66ba...; ambos contenidos se leyeron y no se confunden con los blobs actuales de las ramas.

## 5. Verificaciones estáticas

1. Los diez árboles de ramas y los cuatro árboles de merge refs respondieron truncated=false.
2. Se reconciliaron SHA de main, rama de auditoría, papiros, PR y refs pull.
3. Deduplicación reproducible por Git Blob SHA: 345 contenidos únicos; 336 leídos; nueve PDF sin lectura binaria.
4. Los 175 blobs de main fueron leídos en la auditoría inicial.
5. Los 161 blobs textuales únicos fuera de main fueron leídos en esta continuidad: 151 procedentes de ramas preexistentes, ocho archivos del diff de PR #16 y dos blobs de merge sintéticos, uno de ellos obsoleto.
6. Los siete JSON únicos fuera de main son sintácticamente válidos: 7/7.
7. Los tres JSONL de actividad de ramas contienen 37/37 registros válidos; events.jsonl es un blob vacío, con cero registros. En main ya constaban 10/10 JSON y 29/29 registros JSONL válidos.
8. Los enlaces locales de los índices modificados en PR #16 fueron verificados: 15/15 destinos enlazados existentes; el índice de protocolos no contiene enlaces Markdown.
9. No se ejecutó Runtime, ni se importó, probó, compiló o desplegó. La revisión del código fue estática y de solo lectura.
10. No se modificó main, ninguna rama preexistente, schemas, contratos, gobernanza, archive/v1.0-legacy/, KAT-006, Cytryna ni gAtoSD. No se borraron refs, no se reescribió historia y no se fusionó PR.

## 6. Corrección expresa del informe anterior

El informe KAT-SOFTLY-RUNTIME-001-AUDIT.md conserva su corte original, pero sus cifras de cobertura de ramas quedaron supersedidas:

- Su HEAD de auditoría 8a1cc91... ya no es el HEAD actual; la rama está en cc75cda...
- El árbol de auditoría actual tiene 178 blobs; el corte previo registraba 176 y quedó supersedido por los cambios posteriores de continuidad.
- Las 1.651 apariciones indicadas como pendientes no eran 1.651 contenidos únicos. La deduplicación actual identifica 343 SHA únicos entre los refs examinados y deja nueve blobs PDF sin lectura.

Esta adenda no reescribe el informe anterior: aporta un corte versionado y reproducible.

## 7. Decisiones y bloqueos

**Decisiones reservadas al gAto, sin resolver:**
- D-01: vigencia formal de RESET-CORE-2026-002 frente a su clasificación histórica.
- D-02: tratamiento del registro de taxonomía Katarina 1.1.0 con la antigua especialidad Runtime Engineering.
- D-03: estado formal de fix/f03-recover-ledger.

**Bloqueo técnico real:**
- D-04: no hay acceso binario utilizable a los nueve PDF desde las acciones GitHub disponibles en esta sesión. Se necesita acceso a sus bytes o copias adjuntas para completar la clasificación de contenido.

## 8. Dictamen de continuidad

La exclusión normativa de Runtime en main está confirmada. No se encontró Runtime en la superficie activa de main ni en los árboles sintéticos de los PR abiertos #8, #9, #10 y #16. La rama recovery/AUD-20261116-001 conserva Runtime como legado de un PR cerrado y supersedido. La rama fix/f03-recover-ledger conserva código y documentos que presentan Mini 0.2 como prototipo de aquella etapa, pero su estado formal sigue ambiguo y requiere decisión explícita de gAto.

La cobertura de texto de las refs consultadas está completa y deduplicada por SHA. La auditoría **no está terminada**: quedan nueve PDFs sin leer y D-01/D-02/D-03 pendientes de Dirección. No se declara ausencia de Runtime en refs o artefactos que no fueron accesibles.

**Siguiente acción habilitada:** obtener los nueve PDF en formato legible, clasificarlos y actualizar este informe en una nueva versión. Mantener intactas las ramas y los artefactos Runtime mientras D-03 siga sin resolución.

*Nota pesadita de trazabilidad: un blob repetido siete veces sigue siendo un solo contenido; un PDF cuyo nombre parece obvio sigue sin estar leído.*
