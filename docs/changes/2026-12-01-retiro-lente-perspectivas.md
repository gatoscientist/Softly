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

## Commits de implementación

Los cambios quedaron publicados secuencialmente en `main` (once commits en total, sin divergencia respecto de la línea base):
- SOFTLY.md: `3bcf48880fbce37be02d656dee77c07198651eba`
- Perfil histórico: `3b722e078fc20f2eeb117281244cc8db96a8e981`
- Índice de perfiles: `9b44f1a4f075f31fa9cd741fbd0ee64a597ddbb9`
- README raíz: `9829e666c2ad11b03c53dc355bfc4021425542c5`
- Índice de documentación: `a7820098b1462c4670e0909785d5b098a9e2f960`
- Documento disciplinar: `3c204e886a39b02a607816387f70273ef7c3c036`
- Registro de cambio: `4e60f65a9ef26e113b63a5585ab43a2a4f3e733e`
- CHECKPOINT: `e33184324ffa043bf2c0aaee754a397abd2e8f4c`
- Tarea entregada: `c1376806c6faf0c1448010a806127cb4bc1f3296`

HEAD final de `main`: `95abd7c88f75ba82ce8d2011a10e068ecdf8b783`. Comparación con la línea base `073b7e6d267ab4c8ef9a14da96af94269440e29a`: 10 commits de contenido y documentación más este commit de cierre de evidencia (11 commits adelante en total), 0 detrás, 9 rutas de contenido modificadas (7 archivos existentes y 2 nuevos; el registro se actualizó durante el cierre).

## SHA de blobs finales releídos desde GitHub

| Ruta | Blob SHA |
|---|---|
| `SOFTLY.md` | `a4904e35f73c3c7fc5ba697ab4e40053741a4de6` |
| `agents/profiles/softly-perspective-lens.md` | `d4756955ae7fa780aee0650406cfdb6f71b274d2` |
| `agents/profiles/README.md` | `00d6bb47b75df65d1986c7b9ff68975b488c58f1` |
| `README.md` | `6ccf54695d88af343ebb7c1eafd08c14be8c0505` |
| `docs/README.md` | `cbaed98032f203077d802f3db1282037addaae6b` |
| `docs/knowledge-domains.md` | `5afe10c70b96636c6c4a52f2944b1f221fb24f14` |
| `CHECKPOINT.md` | `d63e9ea0055c26015cd4aa528244ee35a5188a4f` |
| `tasks/934f859d-7223-4138-a28f-402affecbe51.md` | `c21f22df61b698533efe3a8894ac3999a59f67c4` |

El registro de cambio se releyó desde GitHub después de su última actualización. Blob SHA final: `8c236c2de1250b49ffbefa72187d90aac2de7607`. Commit de cierre: `95abd7c88f75ba82ce8d2011a10e068ecdf8b783`.

## Resultado de controles posteriores

Verificados desde GitHub: ausencia de la declaración y protocolo del antiguo lente en `SOFTLY.md`; preservación de la sección ESS y del lente propio de Katarina; perfil antiguo marcado como histórico; índice actualizado; cinco dominios presentes; reemplazo explícito de IA por Física de la Materia Condensada; ausencia de convocatoria o mecanismo obligatorio en la nueva guía; tarea marcada como entregada.

**Límite de búsqueda:** la búsqueda de código de GitHub no devolvió resultados y el repositorio no informó disponibilidad de índice de código. Por tanto, no se presenta esa búsqueda como prueba exhaustiva de ausencia de menciones en cada archivo. El árbol completo se inspeccionó; se relevaron las fuentes normativas, índices, perfil, documentos de coordinación y conocimiento, contratos, taxonomía y checkpoint. Las demás menciones históricas se preservan deliberadamente y deberán leerse como antecedentes, no como activación vigente. No se modificaron archivos de archivo, investigación o registros históricos.
