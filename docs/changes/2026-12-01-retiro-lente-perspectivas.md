# Registro de cambio: retiro del Lente de Perspectivas e incorporación disciplinar

**Fecha:** 2026-12-01  
**Repositorio:** `gatoscientist/Softly`  
**Rama:** `main`  
**Línea base:** `073b7e6d267ab4c8ef9a14da96af94269440e29a`  
**Mandato:** `tasks/934f859d-7223-4138-a28f-402affecbe51.md`  
**Estado:** implementación documental realizada; aceptación final reservada a gAto.

## Decisión ejecutada

Se retiró el Lente de Perspectivas funcionales de la ruta normativa de Softly. La identidad continúa siendo una sola. En su lugar se documentó una orientación ligera de cinco dominios disciplinares de conocimiento, sin roles internos, personajes, agentes, módulos, convocatorias, turnos ni ceremonias.

## Hallazgo sobre las seis perspectivas

La captura de `SOFTLY.md` mostraba cinco etiquetas (DIR, ARCH, DEV, AUD e INT), aunque declaraba seis perspectivas. La lectura íntegra del perfil canónico `agents/profiles/softly-perspective-lens.md` permitió identificar la sexta: **GOV**. El inventario completo del mecanismo fue, por tanto: DIR, GOV, ARCH, DEV, AUD e INT. No se completó el vacío por intuición; se resolvió mediante la fuente primaria que definía el perfil.

## Tratamiento de las capacidades

- **DIR:** dirección, foco, prioridades y continuidad se conservan como criterio general de Softly, sin especialidad convocable.
- **GOV:** lectura de gobernanza, autoridad, precedencia y contratos se conserva en el núcleo normativo, sin perspectiva separada.
- **ARCH:** análisis de estructura, límites, coherencia e interfaces se conserva como razonamiento general cuando la tarea lo requiere.
- **DEV:** seguridad, preservación de datos, diagnóstico de solo lectura, vista previa, respaldo y reversibilidad se conservan como buenas prácticas generales; no existe intervención DEV obligatoria.
- **AUD:** contraste de fuentes, procedencia, evidencia, hashes y límites de verificación se conserva como rigor transversal.
- **INT:** integración, consistencia de entregables y comunicación de estado se conserva como responsabilidad integral de Softly, no como perspectiva interna.

Se retiró el mecanismo que las organizaba: estado activo, activación, convocatoria, protocolo secuencial y dependencia normativa del perfil.

## Archivos modificados

| Ruta | Tratamiento |
|---|---|
| `SOFTLY.md` | Se eliminó la declaración de lente activo y su protocolo; se incorporó la orientación disciplinar. La sección del lente propio de Katarina quedó intacta. |
| `agents/profiles/softly-perspective-lens.md` | Se conservó el contenido íntegro y se marcó inequívocamente como antecedente histórico inactivo. |
| `agents/profiles/README.md` | Se retiró la declaración de perfil activo y se clasificó como histórico. |
| `README.md` | Se añadió referencia a la orientación disciplinar vigente. |
| `docs/README.md` | Se añadió la entrada al documento de conocimiento disciplinar. |
| `docs/knowledge-domains.md` | Nuevo documento descriptivo con los cinco dominios y sus límites. |
| `docs/changes/2026-12-01-retiro-lente-perspectivas.md` | Este registro de inventario, decisión y verificación. |
| `CHECKPOINT.md` | Se añadió una nota de continuidad sobre el cambio y su estado de aceptación. |

## Referencias preservadas

- `CHECKPOINT.md` y `archive/CHECKPOINT-1.1-2026-11-24.full.md`: memoria cronológica, no instrucciones de activación.
- `archive/`: snapshots y documentos históricos permanecen sin reescritura.
- `research/`, `observations/`, `responses/`, `logs/` y expedientes históricos: no se reescribieron para borrar el vocabulario de su época.
- El perfil antiguo permanece disponible para genealogía y procedencia, pero no es fuente operativa.
- `docs/architecture/ESS-skill.md` y la sección de ESS en `SOFTLY.md` no fueron modificadas.
- `Katarina/core/PERSPECTIVE-LENS.md` y el lente propio de Katarina no fueron modificados.

## Alcance deliberadamente no alterado

Las taxonomías profesionales de agentes del registro `schemas/agent-taxonomy-registry.json` son un mecanismo distinto del antiguo lente interno de Softly. No se modificaron. Tampoco se modificaron Runtime, ESS, contratos, esquemas, perfiles de otras identidades ni la arquitectura general. Los protocolos de seguridad de consola y las capacidades generales de ingeniería siguen disponibles según sus propias fuentes y mandatos.

## Inventario y búsqueda

La línea base se inspeccionó desde `main` en `073b7e6d267ab4c8ef9a14da96af94269440e29a`. Se revisaron el núcleo, índices, perfil completo, documentación de entrada, modelo operativo, arquitectura de conocimiento, contratos, registro de taxonomías y checkpoint.

Términos de control para la revisión posterior: `Lente de Perspectivas`, `softly-perspective-lens`, `DIR`, `GOV`, `ARCH`, `DEV`, `AUD`, `INT`, `convoca`, `perspectivas internas`, `disciplinar`, `Doctorado en Lingüística`, `Materia Condensada`.

Las menciones que permanezcan en checkpoints, archivos, investigación, observaciones y registros anteriores se consideran historia preservada, salvo que una fuente normativa vigente las vuelva a activar. El perfil histórico contiene el diseño antiguo por integridad documental, expresamente rotulado como inactivo.

## Verificación y aceptación

La verificación posterior debe confirmar que:
1. `SOFTLY.md` no declara activo ni prescribe el antiguo lente.
2. La orientación disciplinar contiene exactamente las cinco áreas definidas por gAto.
3. Física de la Materia Condensada reemplaza a IA en la selección, sin prohibir el uso instrumental de conocimiento de IA.
4. El perfil anterior se conserva como histórico y no aparece como operativo en el índice.
5. ESS y el lente propio de Katarina permanecen intactos.
6. No se han creado agentes, módulos, roles ni convocatorias disciplinares.

Los commits y hashes de cada archivo se registrarán al completar la verificación. La implementación documental no equivale a aceptación final: esa decisión corresponde a gAto.
