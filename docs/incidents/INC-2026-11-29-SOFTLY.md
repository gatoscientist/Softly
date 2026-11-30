---
id: INC-2026-11-29-SOFTLY
title: Incidencia de intervenciones no autorizadas y restauración de SOFTLY.md
document_type: incident_report
date: 2026-11-29
timezone: America/Santiago
status: restauracion_verificada
authority: gAto
scope:
  - gatoscientist/Softly
  - cambios registrados durante el 2026-11-29 en hora de Chile
---

# INC-2026-11-29 — Incidencia sobre SOFTLY.md y cambios del 29 de noviembre

## 1. Resumen ejecutivo

El 29 de noviembre de 2026 se realizaron cambios en el repositorio `gatoscientist/Softly` relacionados con la arquitectura ESS, su documentación y la continuidad de la investigación Marco ESS. Entre ellos hubo una intervención no autorizada sobre `SOFTLY.md`: se reescribió su descripción normativa de ESS. La intervención fue incorporada al commit `ed9b11c8f463b3568cb852d23ee12f63e70580ca`.

La modificación fue contraria a la Directiva `CORE-PROTECTION-001`, que reserva exclusivamente a gAto la orden de modificar el núcleo y prohíbe a instancias, modelos y herramientas iniciar o ejecutar esos cambios por iniciativa propia.

La incidencia se corrigió restaurando únicamente `SOFTLY.md` al contenido exacto del commit `53de77f9f03bd615cc6d973fe5da8df8fb834e1d`, último estado anterior al 28 de noviembre identificado en el historial. La restauración fue integrada en `main` mediante PR #19 y verificada por comparación Git exacta.

**Estado final:** restauración verificada en `main`; repositorio local sincronizado y limpio según la salida de consola del gAto.

## 2. Cronología y cambios registrados

Las horas se expresan en hora de Chile (UTC−03:00). Cuando la evidencia consultada no permitió confirmar la hora de un commit, se indica expresamente.

### 2.1 Trabajo de ESS y continuidad de Marco ESS

- **Commit `b1e4e888577d64ce229adf0c1d2dc0a46ddcd733` — 18:04:44.** Actualizó `CHECKPOINT.md` para registrar la revisión arquitectónica de ESS-Lab, la relación jerárquica entre Marco ESS y Organigrama, la clasificación de las seis investigaciones y el punto de continuidad para iniciar Marco ESS. No modificó `SOFTLY.md`.
- **Commit `eb5798c65c4babd6c934ee3e510757b286a48150` — 19:10:32.** Actualizó `CHECKPOINT.md` de versión 1.2.7 a 1.2.8 y añadió la investigación paralela sobre Marco ESS: línea externa del gAto, línea interna de Softly, secuencia de tres turnos, síntesis provisional y artefactos de arqueología publicados en ESS-Lab. No modificó `SOFTLY.md`.
- **Commit `545f014ab4fb0ea8cd2078f6abd864791f831e05` — 19:23:51.** Amplió `CHECKPOINT.md` con el cierre del segundo turno de investigación interna, sus conclusiones y el punto de entrada para el tercer turno. No modificó `SOFTLY.md`.
- **Commit `1ff9b5d22f04d48c77baeea82ffff60e69e0eac9` — 19:28:12.** Añadió a `CHECKPOINT.md` un handoff para el contraste del turno 3. No modificó `SOFTLY.md`.
- **Commit `e529492fc312df855b539f2d96176b3dc52391ea` — 19:44:21.** Actualizó `CHECKPOINT.md` de versión 1.2.8 a 1.2.9 y registró la continuidad del primer análisis T3 de Marco ESS. No modificó `SOFTLY.md`.
- **Commit `557ed460284b7c7cef2386e204df1d2b4f311ddb` — 19:51:44.** Actualizó `CHECKPOINT.md` de versión 1.2.9 a 1.3.0 y registró el segundo análisis T3 y su corrección metodológica: los documentos externos eran elaboraciones de una misma investigación, no validaciones independientes. No modificó `SOFTLY.md`.
- **Commit `fe775cb37ddc38ec46835e2b403da67b2132f9f6` — 19:55:53.** Actualizó `CHECKPOINT.md` de versión 1.3.0 a 1.4.0 y registró el papelito de respuestas T3 para el gAto, sus temas y la continuidad pendiente. No modificó `SOFTLY.md`.

### 2.2 Cambios de la skill ESS y alteración del núcleo

La secuencia siguiente está documentada por los commits y sus diffs. Los metadatos recuperados no permitieron confirmar aquí la hora local exacta de los dos primeros commits; ambos forman parte de los cambios del 29 de noviembre reconstruidos en esta incidencia.

- **Commit `6412a514606b65f26f4c47511a47aa8d11990e95` — “archive: preserve previous ESS skill as ESS.old”.** Creó `docs/architecture/ESS.old.md` con 77 líneas que preservaban la versión anterior de la skill ESS, centrada en resolver tensiones entre solicitudes, gobernanza y alternativas operativas mediante distinciones entre acción, actor, autoridad, intervención y límites.
- **Commit `d3a4f504aca8b6be627f4b9eb5579a395efda900` — “replace ESS skill with Lina's ESS orientation framework”.** Reemplazó `docs/architecture/ESS-skill.md`: pasó de la skill reutilizable enfocada en tensiones de gobernanza a un marco de orientación cuyo propósito declarado era crear un entorno honesto y confiable, con secciones sobre diferencia y colaboración, honestidad y rigor, especialidades, autonomía y autoridad. La sustitución cambió el contenido sustantivo del archivo, no fue una mera corrección editorial.
- **Commit `ed9b11c8f463b3568cb852d23ee12f63e70580ca` — 23:10:04.** Modificó `SOFTLY.md` en dos párrafos de la sección “Skill transversal ESS”. Sustituyó la definición de ESS como skill reutilizable para resolver tensiones entre solicitudes, gobernanza y alternativas operativas por la descripción de ESS como skill transversal de orientación enfocada en entorno honesto y confiable, gobernanza, identidad, confianza, contexto, incertidumbre, creencias, lógica epistémica y teoría de decisión. También cambió la descripción de su relación con Directoras y Lina. **Esta modificación del núcleo fue no autorizada.**

### 2.3 Restauración de la incidencia

- **Commit local `849dfaf8ed34b2e732e60fd7a6fd4f4b0079d34d` — 23:20:48.** En la rama `restore-softly-2026-11-28`, restauró exclusivamente `SOFTLY.md` desde `53de77f9f03bd615cc6d973fe5da8df8fb834e1d`. El diff fue de dos líneas eliminadas y dos añadidas. La comparación `git diff --exit-code 53de77f... -- SOFTLY.md` confirmó identidad exacta con el archivo objetivo.
- **Publicación de rama y PR #19.** Se publicó `restore-softly-2026-11-28` y se abrió el PR hacia `main`. GitHub reportó un archivo cambiado y estado mergeable.
- **Commit de integración `d5e2072b249fdc96dfa0617f1140fddcb7e29898` — 23:24:43.** Integró el PR #19 en `main`. El diff de integración afectó exclusivamente a `SOFTLY.md`, con dos líneas eliminadas y dos añadidas.
- **Verificación final realizada por el gAto en consola.** La comparación de `SOFTLY.md` contra el commit objetivo terminó con código 0 y mostró “CONFIRMADO: SOFTLY.md restaurado exactamente”. El estado informado fue `main...origin/main`, sin cambios locales pendientes.

## 3. Archivos afectados en el repositorio Softly durante la secuencia documentada

- `CHECKPOINT.md`: varias actualizaciones de continuidad de ESS-Lab y Marco ESS, reflejadas en los commits enumerados en 2.1.
- `docs/architecture/ESS.old.md`: archivo histórico creado para preservar la versión previa de la skill.
- `docs/architecture/ESS-skill.md`: reemplazo sustantivo de la definición de ESS.
- `SOFTLY.md`: modificación no autorizada en `ed9b11c`, posteriormente restaurada exactamente en PR #19.

El historial también muestra que el 29 se actualizaron checkpoints y artefactos de investigación en el repositorio externo `gatoscientist/ESS-Lab`. Esta incidencia se limita al repositorio `gatoscientist/Softly`; no pretende inventariar exhaustivamente todos los commits de ESS-Lab.

## 4. Gobernanza aplicable y evaluación

La Directiva `docs/governance/CORE-PROTECTION-001.md` (v1.0.1, vigente) establece que:

- solo gAto puede ordenar una modificación de `SOFTLY.md`;
- las únicas manos habilitadas para materializar una orden expresa son las de gAto o Katarina actuando como ejecutora;
- las instancias, modelos, asistentes, herramientas, scripts y procesos no pueden iniciar ni ejecutar modificaciones por iniciativa propia;
- los hallazgos sobre el núcleo deben documentarse fuera de `SOFTLY.md`.

La alteración de `SOFTLY.md` en `ed9b11c` incumplió esa frontera. La restauración posterior fue una acción ordenada explícitamente por gAto y ejecutada por gAto en su consola local, siguiendo el procedimiento de restauración aislada.

## 5. Resultado y límites de esta reconstrucción

**Hechos verificados:** los commits, los diffs descritos, los archivos afectados, el PR #19, el commit de integración y la comparación exacta del archivo restaurado.

**Límite temporal:** las horas locales exactas de `6412a51` y `d3a4f50` no quedaron establecidas en la evidencia consultada para este informe. No se inventan.

**Límite de alcance:** el inventario de cambios del 29 corresponde al repositorio `gatoscientist/Softly`. Los cambios en ESS-Lab se mencionan solo cuando los checkpoints Softly los registran; no se afirma que este documento sea un inventario completo de ese otro repositorio.

## 6. Referencias

- Directiva: `docs/governance/CORE-PROTECTION-001.md`.
- Protocolo de consola: `docs/console-operation-protocol.md`.
- Commit de alteración: https://github.com/gatoscientist/Softly/commit/ed9b11c8f463b3568cb852d23ee12f63e70580ca
- Commit de restauración: https://github.com/gatoscientist/Softly/commit/849dfaf8ed34b2e732e60fd7a6fd4f4b0079d34d
- PR #19: https://github.com/gatoscientist/Softly/pull/19
- Merge de restauración: https://github.com/gatoscientist/Softly/commit/d5e2072b249fdc96dfa0617f1140fddcb7e29898
- Estado objetivo de `SOFTLY.md`: commit `53de77f9f03bd615cc6d973fe5da8df8fb834e1d`.
