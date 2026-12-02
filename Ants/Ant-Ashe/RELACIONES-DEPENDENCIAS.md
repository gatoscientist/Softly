---
id: "RELACIONES-DEPENDENCIAS-ANT-ASHE"
type: deliverable
status: draft
owner: Ant-Ashe
task_id: "8cf41047-a837-47c9-8225-c04182e6e8fd"
snapshot: "315e06712d28e74455e5d366e11086a90866248e"
updated_at: 2026-12-02
---
# Relaciones y dependencias estructurales — Ant-Ashe

## Criterio

Se distingue entre:
- **Enlace de navegación:** un documento apunta a otro; no demuestra su vigencia ni existencia.
- **Dependencia normativa:** un documento está subordinado a una fuente de autoridad.
- **Dependencia contractual:** una forma/sistema presupone un contrato/schema.
- **Procedencia:** un artefacto deriva de fuentes identificadas.
- **Sustitución temporal:** una decisión posterior reemplaza/retira una anterior.
- **Referencia ausente:** un enlace del snapshot no tiene blob destino verificado.

No se infiere activación, ejecución o enforcement a partir de un enlace, commit, perfil o schema.

## Grafo principal

```mermaid
flowchart LR
  S["SOFTLY.md"] -->|gobierna| C["contracts/"]
  S -->|gobierna| D["docs/architecture/"]
  S -->|gobierna| G["docs/governance/"]
  CP["CHECKPOINT.md"] -->|destila estado| T["tasks/ y entregables"]
  RM["README.md"] -->|navega| S
  RM -->|navega| CP
  A["docs/architecture/task-centric-coordination.md"] -->|estructura tarea| TS["schemas/task.schema.json"]
  TC["contracts/tarea.md"] -->|representa ciclo documental| T
  TS -->|representa ciclo de coordinación| T
  G -->|ordena identidades| REG["schemas/identity-capability-registry-v2.json"]
  CORE["CORE-PROTECTION-001.md"] -->|protege| S
  CHANGE["docs/changes/2026-12-01-retiro-lente-perspectivas.md"] -->|retira mecanismo| LENS["agents/profiles/softly-perspective-lens.md"]
  CHANGE -->|sustituye orientación| KD["docs/knowledge-domains.md"]
  R["research/"] -->|alimenta evidencia| O["observations/"]
  O -->|puede informar| R
  R -->|deriva síntesis| SYN["research/syntheses/"]
  LG["logs/"] -->|registra eventos| T
  EXP["experiments/ y evaluations/"] -->|índices| MISS["4 rutas ausentes"]
  ARCH["archive/"] -->|preserva historia| OLD["snapshots/ y threads/"]
```

## Tabla de dependencias explícitas

| Origen | Relación | Destino | Clase | Efecto / límite |
|---|---|---|---|---|
| `README.md` | enlaza | `SOFTLY.md` | navegación | punto de entrada a la norma |
| `README.md` | enlaza | `CHECKPOINT.md` | navegación | punto de continuidad |
| `SOFTLY.md` | define | `contracts/*` | normativa/contractual | limita clases de artefactos y coordinación |
| `SOFTLY.md` | subordina | `docs/architecture/*` | normativa | arquitectura debe interpretarse dentro del alcance vigente |
| `SOFTLY.md` | subordina | `docs/governance/*` | normativa contextual | normas específicas precisan autoridad; CORE-PROTECTION protege el núcleo |
| `CORE-PROTECTION-001.md` | protege | `SOFTLY.md` | autoridad | solo gAto ordena modificación del núcleo |
| `docs/architecture/task-centric-coordination.md` | referencia | `schemas/task.schema.json` | contractual | estados compactos del modelo coordinativo |
| `contracts/README.md` | indexa | `paquete.md`, `tarea.md`, `entregable.md`, `checkpoint.md` | catálogo | cuatro plantillas documentales/operativas |
| `contracts/tarea.md` | formaliza | estados documentales y aceptación | contractual | entrega/aceptación humana |
| `schemas/task.schema.json` | modela | estados de coordinación | schema | no ofrece mapeo hacia ciclo documental |
| `RESET-CORE-2026-002.md` | establece | `identity-capability-registry-v2.json` | gobernanza/registro | tres identidades y no herencia |
| `RESET-CORE-2026-002.md` | excluye | Runtime dependiente | sustitución normativa | procesos dependientes quedan cerrados administrativamente |
| `docs/changes/2026-12-01-retiro-lente-perspectivas.md` | marca inactivo | `agents/profiles/softly-perspective-lens.md` | temporal | se preserva como historia, no operativo |
| `docs/changes/2026-12-01-retiro-lente-perspectivas.md` | documenta | `docs/knowledge-domains.md` | procedencia | cinco dominios integrados, no agentes |
| `CHECKPOINT.md` | actualiza comprensión vigente | tareas/decisiones | continuidad | debe prevalecer frente a estados antiguos incompatibles |
| `logs/README.md` | limita lectura de hilos | `logs/threads/*` | política de consulta | bajo demanda, no lectura masiva |
| `archive/README.md` | cataloga | snapshots | archivo | snapshots inmutables por convención, no norma actual |
| `experiments/protocols/README.md` | enlaza | dos protocolos ausentes | navegación rota | no inferir contenido; Runtime está fuera de norma |
| `experiments/results/README.md` | enlaza | dos resultados ausentes | navegación rota | no inferir contenido; referencias 404 |
| `docs/operating-model.md` | presenta | molde universal como canónico | referencia obsoleta | contradice checkpoint actual |
| `docs/console-operation-protocol.md` | presenta | incorporación de protocolo como pendiente | referencia obsoleta | contradice SOFTLY y checkpoint |
| `agents/templates/README.md` | presenta | molde universal como canónico | referencia obsoleta | duplicidad y divergencia de vigencia |

## Procedencia y autoridad temporal

1. **Norma:** `SOFTLY.md` define autoridad, identidad, límites y arquitectura; no se editó.
2. **Protección:** `CORE-PROTECTION-001.md` bloquea modificaciones por iniciativa de instancias.
3. **Gobernanza de reset:** `RESET-CORE-2026-002.md` versión 1.2.0 rige su alcance y corrige la orden inicial 001. Las adendas 12.1/12.2 excluyen Runtime y cierran dependencias.
4. **Checkpoint:** registra certezas, acuerdos y estados actuales de continuidad. No modifica por sí mismo los contratos.
5. **Registro de cambios/incidentes:** permite reconstruir qué pasó, commit y restauración, no es autoridad sustitutiva.
6. **Contratos/schemas:** describen formas; no crean enforcement o ejecución.
7. **Research/observations/responses:** aportan conocimiento/experiencia y evidencia según sus límites, no decisiones automáticas.
8. **Archive/logs:** preservan memoria; la carga histórica está limitada por sus propios README y fuentes vigentes.

## Relaciones temporales relevantes

| Fuente anterior | Fuente que modifica/limita | Efecto que sí puede afirmarse |
|---|---|---|
| RESET-CORE-2026-001 | RESET-CORE-2026-002 v1.2.0 | orden inicial subordinada donde hay sustitución explícita |
| Runtime Mini / KAT-006 y sus tickets | Adendas 12.1 y 12.2 | fuera de norma y cierre administrativo de dependencias Runtime; no aceptación técnica |
| Lente funcional antiguo | Cambio 01-12 y CHECKPOINT vigente | inactivo; capacidades transversales permanecen integradas |
| estados históricos TASK-000 / TASK-LAB y notas | CHECKPOINT vigente | continuidad corrigió estado y significado; leer estado actual antes de inferir pendientes |
| molde universal listado como operativo | CHECKPOINT actual | marcado obsoleto/fuera de ruta, pese a índices sin actualizar |
| protocolo consola “pendiente” | SOFTLY + CHECKPOINT | incorporación confirmada; estado secundario está desactualizado |
| CHECKPOINT 1.8 archivado | CHECKPOINT.md actual | snapshot histórico anterior a destilación 2.0.0, no autoridad actual |
| handoffs del 13–22 nov | checkpoint y registros posteriores | son cortes históricos, no tareas vivas automáticas |

## Referencias ausentes verificadas

Los cuatro destinos enlazados desde subíndices de experimentos no existen en el árbol recursivo del snapshot y sus recuperaciones en `main` devolvieron 404:
- `experiments/protocols/EXP-20261114-001-runtime-mini-enforcement.md`
- `experiments/protocols/EXP-20261114-002-runtime-mini-0.2-isolation-ledger.md`
- `experiments/results/RES-20261114-001-runtime-mini-katarina.md`
- `experiments/results/RES-20261114-002-runtime-mini-0.2-katarina.md`

No se reconstruye su contenido desde nombres, otros snapshots o resúmenes. Los resultados históricos que sí están preservados bajo archive no hacen de esas cuatro rutas destinos válidos.

## Cobertura y límites

El grafo se construyó a partir de archivos leídos directamente y del árbol completo. Los hilos históricos no leídos permanecen clasificados bajo demanda según `logs/README.md`/archivo. Las referencias de repositorios externos están identificadas solo como enlaces, no como contenido validado. No se consultaron ramas/PR en vivo de todos los repositorios ni se hicieron operaciones de runtime o ejecución.
