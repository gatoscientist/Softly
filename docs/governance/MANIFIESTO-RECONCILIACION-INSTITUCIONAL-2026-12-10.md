---
id: MANIFIESTO-RECONCILIACION-INSTITUCIONAL-2026-12-10
title: Manifiesto de reconciliación institucional
date: 2026-12-10
status: ejecutada en copias locales; sin commit ni publicación
authority: gAto
custody: Softly
---

# Manifiesto de reconciliación institucional — 2026-12-10

## 1. Mandato y límites

- **Origen:** propuesta de Katarina y decisión de gAto del 2026-12-10.
- **Autorizado por gAto:** cambios en el núcleo de Katarina, en la identidad de Lina y en el repositorio `Softly`, **salvo** `SOFTLY.md` y `SOFTLYb.md`.
- **Prohibido por normativa:** Softly no modifica `SOFTLY.md` ni `SOFTLYb.md` (CORE-PROTECTION-001). Se dejó una propuesta para Katarina en [KAT-SOFTLY-NUCLEO-RECONCILIACION-001](../../tasks/KAT-SOFTLY-NUCLEO-RECONCILIACION-001.md).
- **No se tocó:** `ORGANIGRAMA.md` de ESS-Atlas (reservado a gAto), `GENEALOGY.md` y `MAPA-KATARA-DIRECCION-ESS.md` de Katarina (cartografía histórica), `MIGRATION-2026-12-05.md`, `audits/README-ESS-FORGE-ORIGIN-2026-12-05.md` y `Lina-App/` de Lina.
- **Delegaciones:** no se inventó ninguna. Quedan en borrador, pendientes de gAto.

## 2. Orden aplicado

| Paso | Resultado |
|---|---|
| 1. Modelo canónico | `MODELO-INSTITUCIONAL-CANONICO.md` |
| 2. Artefactos propios de Softly | Registro v2.1.0 (+ esquema y nota de migración), adenda de vigencia de RESET-CORE-2026-002, nota de compatibilidad del molde de agente, índice de gobernanza, checkpoint |
| 3. Contrato de delegación | `DELEGACION-DE-AUTORIDAD-OPERATIVA.md` (borrador) |
| 4. Núcleo de Katarina | Nueve archivos (ver sección 3) |
| 5. Identidad de Lina | Ocho archivos (ver sección 3) |
| 6. BOOT, procedimiento, permisos, checkpoints | Incluidos en 4 y 5 |
| 7. Auditoría | Sección 4 |

## 3. Manifiesto de cambios y revisión de autoridad por documento

### Softly (repositorio `Softly`)

| Archivo | Cambio | Autoridad de la edición |
|---|---|---|
| `docs/governance/MODELO-INSTITUCIONAL-CANONICO.md` | Nuevo | Autorizado por gAto; documento propio |
| `docs/governance/DELEGACION-DE-AUTORIDAD-OPERATIVA.md` | Nuevo, borrador no vigente | Autorizado; no concede nada hasta aprobación |
| `docs/governance/RESET-CORE-2026-002.md` | Solo adenda al final; texto original intacto | Autorizado; orden emitida por Softly |
| `schemas/identity-capability-registry-v2.json` | 2.0.0 a 2.1.0: Softly `operational-leave` como Fundadora, Katarina `ess-direction`, nuevo `institutional_structure` con Lina (Forja) | Autorizado; validado contra el esquema |
| `schemas/identity-capability-registry-v2.schema.json` | Enums ampliados y bloque nuevo; sigue exigiendo tres identidades | Autorizado |
| `schemas/registry-v1-to-v2-migration.md` | Nota de versión 2.1.0 | Autorizado |
| `docs/architecture/agent-individual-specialization-model.md` | Nota de compatibilidad; sigue siendo `proposal` | Autorizado |
| `docs/governance/README.md` | Tres enlaces nuevos | Autorizado |
| `Softly-Checkpoint.md` | Sección de reconciliación | Autorizado; documento propio |
| `tasks/KAT-SOFTLY-NUCLEO-RECONCILIACION-001.md` | Nuevo: instrucción para Katarina | Propuesta; no aplica nada |

### Katarina (núcleo; ejercicio de la exclusividad recíproca)

| Archivo | Cambio |
|---|---|
| `Katarina.md` | Directora ESS; función de custodia evolutiva como adicional; sección de tres planos; relación con Lina; matiz de CORE-PROTECTION-001; límites reescritos |
| `Katarina-BOOT.md` | v1.1; reconocimiento de Directoras de dominio; Atlas no es runtime |
| `Katarina-Checkpoint.md` | Identidad vigente corregida; sección «Reconciliación institucional» con pendientes |
| `CONTRACT.md` | Mandato institucional de Dirección ESS, límites y relación con dominios |
| `PERMISSIONS.md` | Separa autoridad directiva de permisos técnicos; mantiene restricciones de núcleos |
| `PROFILE.md` | Cargo Directora ESS |
| `OPERATING-PROCEDURE.md` | Arranque alineado con el BOOT (se resolvió la discrepancia sobre leer Softly en cada arranque) |
| `README.md`, `version.json` | Cargo y modelo institucional |

### Lina (identidad)

| Archivo | Cambio |
|---|---|
| `Lina.md` | Directora de dominio; Forja es dominio, no repositorio; no es subordinada técnica; facultades acotadas a su dominio; regla para futuras Directoras |
| `Lina-BOOT.md` | v1.3; ya no presupone ESS-Forge como único repositorio de producción |
| `README.md`, `HoloPower.md`, `COORDINATION.md`, `CHECKPOINT-HOLOPOWER.md`, `team/README.md` | Se retira «bajo Katarina» |
| `Lina-Checkpoint.md` | Sección «Reconciliación institucional» |

## 4. Auditoría transversal (lectura posterior a los cambios)

| Comprobación | Resultado |
|---|---|
| `SOFTLY.md` y `SOFTLYb.md` sin cambios (`git status`, `git diff`) | Verificado: sin modificaciones |
| Registro 2.1.0 válido contra su esquema | Verificado con `jsonschema` |
| `version.json` de Katarina es JSON válido | Verificado |
| Búsqueda de las contradicciones originales («Especialista en Softly», «No eres una Directora», «bajo Katarina», «Las Directoras se coordinan entre ellas») en Katarina, Lina y Softly | Solo quedan menciones intencionales de lo superado y archivos históricos no tocados (`audits/README-ESS-FORGE-ORIGIN-2026-12-05.md`) |
| Un único modelo en los tres repositorios | Coherente: Fundadores gAto y Softly; Dirección ESS Katarina; Dirección de dominio Lina (Forja); futuras Directoras |

**Límites:** auditoría hecha por Softly sobre copias locales, no independiente. No se publicó ni se hizo commit. No se comprobó `Lina-App/`, que contiene una copia anterior de los documentos de Lina. Los enlaces a `gatoscientist/Softly/.../MODELO-INSTITUCIONAL-CANONICO.md` en Katarina y Lina solo resolverán tras publicar este repositorio.

## 5. Pendientes de gAto

1. Ordenar (o no) a Katarina aplicar la tarea sobre `SOFTLY.md` y `SOFTLYb.md`.
2. Aprobar o ajustar la Delegación de Autoridad Operativa para Katarina y Lina.
3. Decidir si completa el `ORGANIGRAMA.md` de ESS-Atlas.
4. Autorizar commit y publicación de estos cambios en Softly, Katarina y Lina.
5. Decidir si cierra formalmente la designación de coordinación general de Softly en RESET-CORE-2026-002.
