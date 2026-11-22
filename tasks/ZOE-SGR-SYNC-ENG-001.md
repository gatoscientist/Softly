---
id: ZOE-SGR-SYNC-ENG-001
type: task
status: proposed
owner: ZOE
created_by: Softly, bajo autoridad de gAto
created_under: TASK-2026-001 / SGR-SYNC-SPEC-001; autorización de ingeniería aún pendiente
priority: high
---

# ZOE-SGR-SYNC-ENG-001 — Ingeniería del sincronizador del escritorio espejo

## Mandato

- **Objetivo y resultado esperado:** implementar y verificar el sincronizador unidireccional escritorio real → réplica del espejo conforme al contrato funcional `SGR-SYNC-SPEC-001`.
- **Autoridad que habilita el trabajo:** propuesta preparada por Softly a partir del entregable de Sigrid. **No habilita ejecución todavía.** La tarea solo pasa a `ready` cuando gAto acepte expresamente la especificación y autorice esta tarea.
- **Alcance incluido:** diseño técnico, esquema persistente, implementación, configuración de ejemplo sin rutas reales ni secretos, pruebas, documentación y matriz de trazabilidad AC-01…AC-18, dentro de `gatoscientist/Sigrid`.
- **Límites y exclusiones:** no inspeccionar ni modificar el escritorio real; no ejecutar sincronización contra C: ni D:; no crear host, listener, Runtime, servicio residente ni puente paralelo; no modificar Softly, Cytryna, gAtoSD ni otros repositorios; no ampliar permisos; no habilitar modo bidireccional; no purgar ausencias de forma irreversible.

## Contexto de trabajo

- **Entradas y fuentes:**
  - `gatoscientist/Softly/SOFTLY.md` y `CHECKPOINT.md`.
  - `gatoscientist/Sigrid/Sigrid.md`.
  - `gatoscientist/Sigrid/specifications/SGR-SYNC-SPEC-001.md`.
  - `gatoscientist/Softly/contracts/tarea.md` y `contracts/entregable.md`.
  - `gatoscientist/Zoe/ZOE.md`.
  - Softly Issue #12: preferencia obligatoria por pruebas agrupadas y evidencia reproducible en tareas de pruebas.
- **Dependencias:** aceptación explícita por gAto de SGR-SYNC-SPEC-001; autorización expresa de esta tarea; revisión de la especificación por Sigrid como dueña funcional del contrato.
- **Restricciones y permisos:** Zoe tiene responsabilidad técnica solo dentro del repositorio `gatoscientist/Sigrid` y del alcance que se habilite al cambiar esta tarea a `ready`. Sigrid conserva la autoridad funcional sobre identidad, procedencia, preservación y semántica del sincronizador. gAto conserva autoridad última.
- **Supuestos no críticos:** el mecanismo local de ejecución, las rutas reales y el entorno Windows no están verificados; no deben asumirse disponibles.

## Entrega y aceptación

- **Entregable esperado:** implementación versionada y documentada del sincronizador, esquema del catálogo/logs, configuración de ejemplo, pruebas automatizadas agrupadas, evidencia reproducible, instrucciones de instalación/operación y matriz AC-01…AC-18.
- **Criterios verificables de aceptación:**
  1. Cumplimiento de SEC-01…SEC-10 de SGR-SYNC-SPEC-001.
  2. AC-01…AC-18 trazados a pruebas/evidencia; AC-01, AC-02, AC-03, AC-12 y AC-13 son bloqueantes.
  3. Origen estrictamente de solo lectura; todas las escrituras confinadas a la réplica.
  4. Espacio gestionado por Sigrid separado y preservado.
  5. Diferenciación explícita entre identidad, ubicación, versión, procedencia y transformación.
  6. Estados PASS, FAIL, BLOCKED, NOT_RUN y NOT_APPLICABLE separados; ningún resultado inferido.
  7. Pruebas agrupadas en una invocación cuando sea viable, con resultado, salida y código de salida por suite.
  8. Sin validación Windows declarada sin ejecución real y evidencia del entorno.
- **Evidencia requerida:** PR Draft en `gatoscientist/Sigrid`; commits y SHAs; diffs; comandos exactos; entorno/versiones; resultados por suite; logs y artefactos; matriz de trazabilidad; limitaciones y riesgos residuales.
- **Revisor/autoridad de aceptación:** Sigrid acepta coherencia funcional; gAto conserva aceptación final. Zoe no se autoacepta el entregable.

## Estado y coordinación

- **Estado actual:** proposed; no autorizada para ejecución.
- **Bloqueos y causa:** falta aceptación expresa de gAto de SGR-SYNC-SPEC-001 y autorización para iniciar ingeniería.
- **Decisiones relevantes:** el mandato de especificación de Sigrid no autorizó a Zoe; esta tarea no inspecciona ni modifica el escritorio real. La competencia PowerShell de Sigrid no demuestra acceso a consola local. Los commits/issues no despiertan sesiones automáticamente.
- **Última actualización y responsable:** 2026-11-22; Softly.
- **Siguiente acción habilitada:** gAto revisa y acepta/devuelve SGR-SYNC-SPEC-001. Si acepta y autoriza ingeniería, cambia esta tarea a `ready`; Zoe deberá aceptar formalmente antes de comenzar.

## Cierre de tarea

- **Resultado/entregable enlazado:** pendiente.
- **Evidencia y verificaciones:** no aplica; no se ha iniciado ingeniería.
- **Limitaciones o riesgos residuales:** entorno local, rutas y mecanismo de ejecución no verificados.
- **Decisión:** pendiente de autorización.
- **Responsable de la decisión y fecha:** gAto.
