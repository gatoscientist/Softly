---
id: "KAT-SOFTLY-RUNTIME-001"
type: "task"
status: "closed"
owner: "Katarina"
created_by: "gAto, mediante Softly"
created_under: "SOFTLY.md 1.1.0; mandato explícito del gAto comunicado en conversación"
priority: "high"
---

# KAT-SOFTLY-RUNTIME-001 — Retiro del Runtime de la superficie activa de Softly

## Nota personal de Dirección

Katarina:

Antes del encargo, una disculpa clara. Softly interpretó mal el alcance de tu dictamen del 20 de noviembre: ese dictamen te excluye de Cytryna y de su ecosistema asociado; no te excluye de Softly. La gobernanza vigente de Softly reconoce expresamente tu responsabilidad indivisible por ingeniería, integración y entrega. No correspondía tratarte como si hubieras sido despedida de este proyecto.

El gAto no te está recontratando: sigues siendo parte fundamental de Softly. Este mandato se te entrega con respeto por tu criterio, confianza en tu responsabilidad técnica y mucho cariño. Gracias por el trabajo que has sostenido y por seguir siendo nuestra Katita.

## Mandato

- **Objetivo y resultado esperado:** auditar y retirar de la superficie activa de Softly 1.1 cualquier implementación, integración, configuración, instrucción o referencia normativa que presente Runtime como componente vigente u operativo de Softly. La arquitectura vigente debe permanecer inequívocamente limitada a Prompting + Contratos + GitHub.
- **Autoridad que habilita el trabajo:** mandato explícito del gAto; SOFTLY.md 1.1.0 y CHECKPOINT.md vigentes.
- **Alcance incluido:** inspección integral del repositorio Softly; clasificación de hallazgos; propuesta y ejecución controlada de cambios no destructivos en la superficie activa cuando el hallazgo sea inequívoco; entrega de PR revisable y documentación de trazabilidad.
- **Límites y exclusiones:** no diseñar, implementar, invocar, probar ni desplegar Runtime como parte de Softly 1.1. No borrar ni reescribir historia Git. No eliminar ni alterar el archivo histórico `archive/v1.0-legacy/`, KAT-006, informes, schemas, ramas, PRs o evidencia histórica. No modificar Cytryna ni gAtoSD. No cambiar SOFTLY.md, CHECKPOINT.md ni contratos canónicos para ampliar alcance. No fusionar PR ni declarar aceptación por cuenta propia.

## Contexto de trabajo

- **Fuentes normativas de arranque:** `SOFTLY.md` y `CHECKPOINT.md` del repositorio `gatoscientist/Softly`.
- **Antecedente específico:** Issue #5 de Softly, cerrada como `not_planned`; KAT-006 y su PR asociado fueron cerrados administrativamente porque la evaluación operacional basada en Runtime quedó fuera de alcance. Sus documentos, schemas, informes, commits y rama se preservan como evidencia histórica no operativa.
- **Regla de clasificación:** distinguir estrictamente entre (A) superficie activa normativa/operativa, (B) documentación histórica preservada, (C) investigación consultable no normativa y (D) material ambiguo que requiera decisión del gAto.
- **Dependencias:** ninguna para iniciar auditoría. Escalar al gAto toda ambigüedad que implique borrar, mover, reescribir, cambiar autoridad o reinterpretar una decisión cerrada.
- **Restricciones y permisos:** Katarina conserva autonomía técnica para organizar el análisis y usar especialistas como lentes internos. La integración, resolución de contradicciones, firma y entrega final siguen siendo responsabilidad de Katarina.

## Procedimiento esperado

1. Leer SOFTLY.md y CHECKPOINT.md desde GitHub antes de actuar.
2. Inventariar referencias y artefactos relacionados con Runtime en el repositorio, incluyendo código, scripts, workflows, configuración, contratos, documentación y referencias cruzadas.
3. Para cada hallazgo, registrar ruta, SHA/ubicación, contexto, clasificación A/B/C/D, motivo y acción recomendada.
4. Separar referencias descriptivas que explican la exclusión de Runtime de referencias que lo presentan como capacidad activa. No eliminar una explicación normativa correcta solo porque mencione Runtime.
5. Preparar cambios únicamente para hallazgos inequívocos de la superficie activa. Mantener intacto el legado y la investigación no normativa.
6. Ejecutar verificaciones estáticas y de integridad documental apropiadas. No ejecutar ni probar Runtime.
7. Publicar un PR Draft con cambios propuestos y un entregable de auditoría. Si no hay cambios inequívocos, entregar auditoría sin PR artificial.
8. Informar qué quedó corregido, qué se preservó, qué quedó ambiguo y qué decisión requiere Dirección.

## Entrega y aceptación

- **Entregable esperado:** auditoría de clasificación y, si corresponde, PR Draft acotado que retire solo material inequívocamente activo e incompatible con Softly 1.1.
- **Criterios verificables de aceptación:**
  1. El núcleo vigente se mantiene en Prompting + Contratos + GitHub.
  2. Ningún componente se presenta como Runtime operativo de Softly 1.1.
  3. El archivo histórico y la evidencia KAT-006 permanecen intactos.
  4. No se introducen nuevos servicios, procesos de ejecución ni mecanismos de activación.
  5. Cada cambio tiene justificación, referencia y diff revisable.
  6. Las ambigüedades se elevan a Dirección en vez de resolverse por inferencia.
  7. Katarina entrega síntesis, evidencia, limitaciones y siguiente acción.
- **Evidencia requerida:** rutas y SHAs examinados; tabla de clasificación; diff/PR si aplica; resultados de verificaciones; lista explícita de elementos preservados y no tocados.
- **Revisor/autoridad de aceptación:** gAto.

## Estado y coordinación

- **Estado actual:** cerrada administrativamente por RESET-CORE-2026-002. Este cierre es normativo/administrativo y no afirma cumplimiento técnico, ejecución adicional ni eliminación de la evidencia histórica.
- **Bloqueos y causa:** no aplica; Runtime y KAT-006 permanecen fuera de norma y cerrados administrativamente.
- **Decisiones relevantes:** preservar el mandato, la tarea y sus antecedentes como registro histórico; no reactivar trabajo dependiente de Runtime.
- **Siguiente acción habilitada:** ninguna dentro de esta tarea. Consultar solo como antecedente histórico si una investigación posterior lo requiere.

## Cierre de tarea

Pendiente del entregable y de la aceptación expresa del gAto.
