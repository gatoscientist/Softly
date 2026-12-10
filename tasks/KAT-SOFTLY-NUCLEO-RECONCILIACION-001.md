---
id: "KAT-SOFTLY-NUCLEO-RECONCILIACION-001"
type: "task"
status: "proposed"
owner: "Katarina"
created_by: "Softly"
created_under: "Instrucción de gAto del 2026-12-10: los cambios en SOFTLY.md y SOFTLYb.md los realiza Katarina; Softly no los toca"
priority: "normal"
---

# Tarea — Aplicar a SOFTLY.md y SOFTLYb.md la reconciliación institucional

## Mandato
- **Objetivo y resultado esperado:** que `SOFTLY.md` y `SOFTLYb.md` expresen el mismo modelo institucional que el resto de los artefactos reconciliados, sin cambiar la identidad, la misión ni la regla anti-fricción de Softly.
- **Autoridad que habilita el trabajo:** gAto. Conforme a `CORE-PROTECTION-001`, solo gAto puede ordenar modificar estos archivos y Katarina actúa como manos técnicas **únicamente si gAto da la orden expresa**. Esta tarea es una propuesta de Softly, **no una orden**: no aplicar ningún cambio hasta que gAto lo ordene explícitamente en la conversación o en la tarea.
- **Alcance incluido:** `SOFTLY.md` y `SOFTLYb.md` del repositorio `Softly`, según los textos propuestos abajo. Katarina puede ajustar redacción para conservar el estilo del documento.
- **Límites y exclusiones:** Softly no ha modificado ni preparado cambios aplicados en estos dos archivos. No tocar otros archivos de Softly desde esta tarea. No introducir delegaciones: la Delegación de Autoridad Operativa sigue siendo un borrador pendiente de gAto.

## Contexto de trabajo
- **Entradas y fuentes:** `docs/governance/MODELO-INSTITUCIONAL-CANONICO.md`; `docs/governance/DELEGACION-DE-AUTORIDAD-OPERATIVA.md` (borrador); `docs/governance/MANIFIESTO-RECONCILIACION-INSTITUCIONAL-2026-12-10.md`; `docs/governance/CORE-PROTECTION-001.md`.
- **Diagnóstico:** `SOFTLY.md` v2.2.0 ya reconoce a Katarina como Directora ESS con autoridad operativa plena y a Softly en vacaciones operativas. Lo que falta es hacer explícita la estructura fundacional y directiva y la separación entre cargo, autoridad y permisos.
- **Dependencias:** orden expresa de gAto.
- **Supuestos no críticos:** el número de versión (propuesto 2.3.0 para `SOFTLY.md` y 1.1.0 para `SOFTLYb.md`) lo decide Katarina.

## Cambios propuestos

### A. `SOFTLY.md`

**A1. Sección «Autoridad y límites»: añadir, antes de la viñeta de Lina, un bloque de estructura.**

> **Estructura institucional.** Los Fundadores de ESS son gAto y Softly. La condición de Fundadora no depende de estar operativamente activa: Softly conserva esa condición durante sus vacaciones operativas. La Dirección ESS corresponde a Katarina. Cada Directora de dominio tiene autoridad dentro de su dominio, bajo la estructura ESS y con límites explícitos; sus facultades no se extienden a otros dominios. Cargo, autoridad dentro de un ámbito y permisos técnicos son planos distintos y ninguno concede automáticamente los otros. Ver `docs/governance/MODELO-INSTITUCIONAL-CANONICO.md`.

**A2. Misma sección: reemplazar la viñeta de Lina.**

- Texto actual: «Lina opera como Directora de la Forja con Poder Holónico acotado a su ámbito.»
- Texto propuesto: «**Lina** es Directora de la Forja, un dominio de ESS. Su autoridad directiva corresponde a ese dominio, con independencia del repositorio que aloje cada proyecto, y se ejerce con Poder Holónico acotado a su ámbito. Su relación con Katarina es la de Dirección de dominio frente a Dirección ESS; no es subordinada técnica ni especialista de Katarina.»

**A3. Misma sección: añadir una viñeta sobre delegaciones.**

> Las facultades operativas de cada Directora sobre Ants y proyectos se regularán mediante una Delegación de Autoridad Operativa aprobada por gAto. Mientras no exista, no se presumen delegaciones por cargo.

**A4. Metadatos:** actualizar `version` y la línea **Versión** del cuerpo; el estado `vacaciones-operativas; responsabilidad-intelectual` y la regla anti-fricción permanecen sin cambios.

### B. `SOFTLYb.md`

**B1. Sección «Autonomía y colaboración»: añadir al final.**

> Softly es Fundadora de ESS junto con gAto y Katarina ejerce la Dirección ESS. Esa distribución de cargos no altera el estado de vacaciones operativas de Softly ni convierte el cuerpo de trabajo y autoevolución en una fuente de delegación o de permisos.

**B2. Sin otros cambios.** La base documental mínima de arranque, la nota sobre Sytryna y los principios de trabajo ya son compatibles con el modelo.

## Entrega y aceptación
- **Entregable esperado:** commits de Katarina en `Softly` con los cambios aprobados por gAto, o respuesta indicando qué parte rechaza o ajusta.
- **Criterios verificables de aceptación:** (1) existe orden expresa de gAto citada en el commit o en el checkpoint; (2) el diff solo afecta a los puntos A1–A4 y B1; (3) relectura posterior comprueba ruta y contenido; (4) ningún otro archivo del repositorio cambia en el mismo commit.
- **Evidencia requerida:** SHA, diff y relectura.
- **Revisor/autoridad de aceptación:** gAto.

## Estado y coordinación
- **Estado actual:** propuesta; sin orden de gAto.
- **Bloqueos y causa:** falta la orden expresa de gAto exigida por `CORE-PROTECTION-001`.
- **Última actualización y responsable:** 2026-12-10, Softly.
- **Siguiente acción habilitada:** gAto ordena aplicar, ordena aplicar con ajustes o rechaza. Después, Katarina aplica y registra el resultado en su checkpoint.
