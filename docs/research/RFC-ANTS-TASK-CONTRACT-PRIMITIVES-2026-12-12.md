---
document_type: "request-for-comments"
title: "RFC — Primitivas contractuales para concurrencia, opcionales y cancelación en Ants v2"
version: "0.1.0"
date: "2026-12-12"
status: "proposed"
authority: "Pendiente de decisión de gAto"
scope: "Softly/contracts/tarea.md y Delegación de Autoridad Operativa ESS-ANTS"
normative_effect: "Ninguno mientras no sea aprobado e incorporado a los contratos canónicos"
---

# RFC — Primitivas contractuales para Ants v2

## 1. Estado y propósito

Este documento es una propuesta de cambio contractual. No modifica por sí mismo contratos, schemas, delegaciones, permisos ni TASK existentes. La versión vigente de los contratos continúa siendo la autoridad hasta que gAto apruebe expresamente una decisión y se publique una revisión normativa.

El RFC propone exactamente tres primitivas:

1. Generación monotónica de lease con admisión de escrituras protegida contra instancias obsoletas.
2. Semántica por campo para valores opcionales ausentes, omitidos y null.
3. Autoridad de cancelación explícita y trazable.

## 2. Línea base auditada

- Softly/contracts/tarea.md — SHA 857126c793faa38c1bd95dad45dd8eed086230a6.
- Softly/contracts/entregable.md — SHA 1cfea01c129f7a6fea7fbb356c081bcc8d3e6f96.
- ESS-ANTS-DELEGATION-OPERATIONAL-AUTHORITY-20261210 v1.0.0 — SHA 638f52fb0b39bfcaf903029cac6422e44c9c1884.
- Skill Ant 2.2.0 — SHA 6200aa92ba557ae7dbb2b929145c738e5d9c2cfb.

La propuesta no presupone que el esquema YAML actual ya admita los campos nuevos.

## 3. Primitiva 1 — Generación monotónica y fencing de ejecución

### 3.1. Problema

El contrato registra instance_id, lease_expires_at y previous_instance_id, pero no dispone de un contador monotónico que permita distinguir una instancia vigente de una instancia sustituida que continúa intentando escribir. El vencimiento temporal no demuestra que la instancia anterior haya detenido su ejecución.

### 3.2. Propuesta de dato

Incorporar bajo execution:

- lease_generation: entero positivo, monotónico y no reutilizable dentro de la TASK.

Reglas propuestas:

1. La primera instancia autorizada recibe una generación inicial.
2. Cada relevo autorizado incrementa la generación estrictamente; no se permite reutilizar ni disminuirla.
3. operational_owner registra el valor nuevo en la TASK junto con instance_id, previous_instance_id, lease y motivo del relevo.
4. Una instancia solo puede solicitar escrituras usando la generación que le fue asignada.
5. Una generación menor que la vigente se considera obsoleta y no puede producir una escritura aceptada.

### 3.3. Condición necesaria para que sea fencing real

El campo por sí solo no constituye fencing. La admisión de cada escritura debe comparar la generación presentada con la generación vigente y vincular esa comprobación a la misma operación de persistencia mediante un mecanismo serializado o compare-and-swap sobre la revisión canónica.

Una comprobación separada seguida de una escritura no basta: entre ambas puede ocurrir un relevo y reaparecer la carrera. Si la plataforma de persistencia no puede hacer cumplir esa condición, lease_generation solo aporta trazabilidad y detección; no debe clasificarse como enforcement preventivo.

### 3.4. Compatibilidad y migración

- Las TASK históricas sin lease_generation conservan su interpretación y no se reescriben automáticamente.
- La nueva regla se aplica a TASK creadas bajo la versión contractual que la incorpore.
- Durante la transición, no se declara fencing implementado hasta demostrar que el punto de escritura rechaza generaciones obsoletas bajo concurrencia.
- La generación se incrementa únicamente mediante relevo autorizado, nunca por la Ant ejecutora.

## 4. Primitiva 2 — Semántica explícita de campos opcionales

### 4.1. Problema

La plantilla marca ciertos campos como opcionales o condicionales, pero no define para todos ellos si la ausencia debe representarse mediante omisión, null o un valor concreto. No existe un centinela null universal.

### 4.2. Propuesta

Incorporar al contrato una tabla normativa por campo con:

- obligatoriedad: required, optional o conditional;
- condición de presencia;
- semántica de campo omitido;
- admisión o prohibición explícita de null;
- tipo y valores permitidos cuando esté presente;
- comportamiento de lectores ante datos históricos incompletos.

Regla general propuesta:

- Omitido significa que el campo no se declara en el documento; su interpretación depende de la regla específica del campo.
- null es un valor YAML explícito y solo es válido si el contrato del campo lo admite expresamente.
- La omisión y null no son equivalentes salvo declaración expresa.
- Un lector no debe inferir null a partir de ausencia ni inventar un valor por conveniencia.
- Las plantillas deben distinguir campos opcionales sin valor, campos condicionales aún no aplicables y campos cuyo valor desconocido es significativo.

La tabla debe revisarse campo por campo. Por ejemplo, entregable.md ya muestra null explícito en accepted_at y task_closure_reference dentro del handoff de aceptación pendiente; esa evidencia local no convierte null en valor universal para snapshot_sha, prompt_artifact, prompt_hash o campos de recuperación de TASK.

### 4.3. Compatibilidad y migración

- No normalizar ni reescribir masivamente TASK o entregables históricos.
- Definir interpretación de ausencia para cada campo nuevo o actualizado.
- Mantener válidos los documentos históricos conforme al contrato vigente cuando fueron creados.
- Publicar ejemplos mínimos de omisión válida, null válido y campo requerido.

## 5. Primitiva 3 — Autoridad de cancelación explícita

### 5.1. Problema

tarea.md permite alcanzar cancelled desde cualquier estado mediante autoridad competente, pero la delegación operativa no asigna expresamente esa facultad a un rol operativo específico. La Skill no debe inferir que operational_owner, owner o acceptance_authority poseen automáticamente autoridad de cancelación.

### 5.2. Propuesta

Declarar en la TASK la autoridad de cancelación aplicable mediante una referencia canónica explícita, por ejemplo:

- cancellation_authority: identificador canónico de la autoridad habilitada;
- cancellation_authority_basis: referencia al instrumento y cláusula que confieren la facultad.

Alternativamente, la delegación puede definir un rol o facultad cancel específica y la TASK limitarse a referenciarla. La decisión de dónde residirá la asignación es parte de la aprobación de este RFC; no deben duplicarse fuentes de autoridad.

Reglas propuestas:

1. El campo identifica una autoridad, pero no le concede facultades por sí mismo.
2. La identidad declarada debe estar habilitada por el instrumento de autoridad vigente.
3. gAto conserva su autoridad humana última y su facultad de resolver excepciones.
4. No se infiere cancelación desde owner, operational_owner, acceptance_authority, custodio o anfitrión territorial.
5. La cancelación debe registrar actor, fundamento, fecha y estado persistido mediante read-back.
6. Si no existe asignación explícita válida, solo puede cancelar gAto o quien tenga una habilitación expresa independiente y verificable.

### 5.3. Compatibilidad y migración

- Las TASK históricas mantienen la regla de autoridad competente aplicable en su fecha.
- Las nuevas TASK deben declarar la autoridad cuando la revisión contractual así lo establezca.
- Una referencia inválida o ausente no se suple mediante inferencia del rol.
- La delegación vigente no se considera modificada hasta que gAto apruebe su revisión.

## 6. Impacto esperado

| Área | Cambio esperado | Lo que no demuestra por sí solo |
|---|---|---|
| Concurrencia | Identificación de generaciones y rechazo de instancias obsoletas si existe admisión de escritura atómica | Que el campo YAML por sí solo impida carreras |
| Opcionales | Lectura consistente y validación inequívoca | Que todos los documentos históricos deban migrarse |
| Cancelación | Autoridad explícita, trazable y auditable | Que declarar un campo cree autoridad institucional |

## 7. Pruebas de aceptación propuestas

### 7.1. Lease generation

- Instancia A recibe generación n.
- operational_owner releva a B y registra n+1.
- Una escritura de A presentada con n es rechazada por el mecanismo de admisión.
- Una escritura de B con n+1 es admitida si satisface las demás guardas.
- Dos solicitudes concurrentes no pueden comprometerse ambas usando generaciones incompatibles.
- El rechazo queda observable y no altera el estado SSOT.

### 7.2. Opcionales

- Un campo optional omitido valida según su regla.
- Un campo que admite null valida con null explícito.
- Un campo que no admite null rechaza null.
- La omisión no se transforma silenciosamente en null.
- Los documentos históricos se interpretan sin migración destructiva.

### 7.3. Cancelación

- Una autoridad explícitamente habilitada puede cancelar conforme al mandato.
- Un actor con rol owner u operational_owner, pero sin facultad de cancelación, no puede hacerlo.
- Una autoridad no habilitada no puede cancelar por el solo hecho de figurar en la TASK.
- gAto puede resolver conforme a su autoridad última.
- El estado cancelled solo se comunica tras read-back.

## 8. Secuencia de decisión e implementación

1. gAto revisa y decide cada primitiva, pudiendo aprobarlas por separado.
2. Se determina si cancellation_authority reside en tarea.md o en la delegación, evitando duplicación.
3. Se actualizan los contratos y, si corresponde, la delegación, en revisiones independientes y trazables.
4. Se actualizan las especificaciones técnicas y la Skill únicamente después de estabilizar los contratos.
5. Se implementa el mecanismo de admisión de escrituras para fencing y se prueba bajo concurrencia real.
6. Se conserva la distinción entre especificado, verificado, implementado y validado operacionalmente.

## 9. Decisiones pendientes

- [ ] Aprobar, modificar o rechazar lease_generation y su requisito de admisión atómica.
- [ ] Aprobar la tabla de semántica de opcionales y sus reglas por campo.
- [ ] Decidir la ubicación canónica de cancellation_authority y aprobar su asignación.
- [ ] Autorizar las revisiones contractuales y de delegación que correspondan.

**Estado final:** RFC propuesto, no aprobado. Ningún contrato ni delegación ha sido modificado por este documento.
