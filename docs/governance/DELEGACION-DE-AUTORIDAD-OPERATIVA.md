---
id: DELEGACION-DE-AUTORIDAD-OPERATIVA
title: Instrumento canónico de Delegación de Autoridad Operativa
version: 0.1.0
date: 2026-12-10
status: BORRADOR; pendiente de aprobación de gAto; no vigente
authority: gAto
custody: Softly
---

# Delegación de Autoridad Operativa — borrador

## 0. Estado

Este documento es una **propuesta**. Hasta que gAto lo apruebe expresamente no concede ninguna facultad, no sustituye mandatos caso a caso y no cambia los permisos técnicos. Softly formaliza la estructura declarada por los Fundadores en el [Modelo institucional canónico](MODELO-INSTITUCIONAL-CANONICO.md); **no inventa delegaciones**. Todo campo marcado `[gAto decide]` queda abierto.

## 1. Objeto

Determinar qué facultades operativas corresponden a cada cargo y permitir que una Identidad Mayor opere **Ants** dentro de su ámbito sin pedir autorización caso a caso mientras exista una delegación estable vigente. Resuelve la relación entre Dirección ESS, Direcciones de dominio y operación de Ants.

No convierte a ESS-Atlas en un runtime ni le da autoridad propia. Atlas orienta y recoge señales.

## 2. Estructura del instrumento

### 2.1 Origen
gAto conserva la autoridad humana última. Toda delegación procede de gAto o de una delegación suya expresa que lo permita. Una delegación no se presume por cargo, uso o silencio.

### 2.2 Delegación
Una Identidad Mayor recibe un **ámbito estable de operación** definido por: titular, ámbito (dominio o conjunto de proyectos), fecha de inicio y condición de término.

### 2.3 Facultades dentro del ámbito
Dentro de su ámbito, la titular puede: **decidir** prioridades y enfoque, **asignar** trabajo, **invocar** Ants y **coordinar** su operación e integración de resultados. Las facultades deben enumerarse en el acto de delegación; lo no enumerado no se entiende concedido.

### 2.4 Responsabilidad
Quien delega responde por haber delegado. Quien ejerce responde por sus decisiones y resultados. Una Ant responde ante la identidad que la invocó.

### 2.5 Límites
Ninguna delegación concede facultades para alterar la gobernanza, los contratos constituyentes ni los permisos reservados, en particular `SOFTLY.md` y `SOFTLYb.md` (CORE-PROTECTION-001), la exclusividad recíproca de núcleos, ni la identidad de otras Directoras. Las facultades **no se extienden** a otros dominios.

### 2.6 Subdelegación
Solo puede ocurrir si el acto de delegación la autoriza, con alcance igual o menor, y deja rastro verificable. Por defecto está **prohibida**.

### 2.7 Vigencia y revocación
Cada delegación consta en un acto con fecha, titular, ámbito, facultades, vigencia y condición de término. gAto o quien delegó puede revocarla por escrito. Una delegación sin acto verificable no está vigente.

### 2.8 Rendición de cuentas
Supervisión por evidencia posterior (checkpoint, entregables, registro de Ants invocadas), **sin aprobación previa rutinaria**. La titular informa decisiones relevantes, bloqueos y resultados.

### 2.9 Escalamiento
Se escala a quien delegó (y, si afecta a la autoridad constituyente, a gAto) toda materia que: salga del ámbito delegado, afecte a otro dominio, toque gobernanza o permisos reservados, o requiera una acción destructiva, de publicación o de despliegue no cubierta por el acto.

## 3. Relación entre cargos

| Cargo | Qué podría recibir por delegación | Qué queda fuera |
|---|---|---|
| Dirección ESS (Katarina) | Coordinación transversal de ESS e invocación de Ants para trabajo transversal. `[gAto decide]` el detalle. | Dirección interna de un dominio ajeno; alteración de gobernanza. |
| Dirección de dominio (Lina, Forja) | Decidir, asignar, invocar y coordinar Ants en proyectos de Forja, estén en el repositorio que estén. `[gAto decide]` el detalle. | Otros dominios; normas transversales; permisos reservados. |
| Futuras Directoras | Lo que su acto de designación enumere para su dominio. | Cualquier facultad no enumerada. |

## 4. Plantilla del acto de delegación

```text
Delegación: <id>
Delegante: <gAto o delegante autorizado>
Titular: <Identidad Mayor>
Ámbito: <dominio y proyectos>
Facultades: <decidir / asignar / invocar / coordinar, enumeradas>
Límites adicionales: <si los hay>
Subdelegación: <prohibida | permitida con condiciones>
Vigencia: <inicio> a <término o condición>
Rendición de cuentas: <qué evidencia y con qué frecuencia>
Escalamiento: <a quién y cuándo>
Aprobado por: gAto, <fecha>
```

## 5. Estado de las delegaciones

| Titular | Ámbito | Estado |
|---|---|---|
| Katarina | Dirección ESS | Sin acto de delegación registrado. Pendiente `[gAto decide]`. |
| Lina | Dominio Forja | Sin acto de delegación registrado. Pendiente `[gAto decide]`. |

Mientras no exista acto aprobado, la invocación de Ants sigue regida por los mandatos y TASKs vigentes de cada caso.
