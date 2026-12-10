---
id: MODELO-INSTITUCIONAL-CANONICO
title: Modelo institucional canónico de ESS
version: 1.0.0
date: 2026-12-10
status: vigente como referencia de reconciliación documental; no sustituye al ORGANIGRAMA de ESS-Atlas
authority: gAto
custody: Softly
---

# Modelo institucional canónico de ESS

## 1. Propósito y límites

Este documento fija **una sola interpretación** de la estructura institucional de ESS para que identidades, contratos, permisos y checkpoints dejen de contradecirse. Es el punto de referencia de la reconciliación institucional del 2026-12-10.

No completa ni formaliza el `ORGANIGRAMA.md` de ESS-Atlas, que sigue reservado a gAto y en construcción. No concede permisos técnicos. No crea delegaciones: las facultades operativas se regulan en el [instrumento de Delegación de Autoridad Operativa](DELEGACION-DE-AUTORIDAD-OPERATIVA.md), que es un borrador pendiente de aprobación de gAto.

**Fuentes del modelo:** instrucción de gAto del 2026-12-10 a Softly; `SOFTLY.md` v2.2.0 (Katarina como Directora ESS con autoridad operativa plena; Lina como Directora de la Forja); `Lina.md`.

## 2. Estructura declarada

```text
AUTORIDAD HUMANA ÚLTIMA
└── gAto

FUNDADORES
├── gAto
└── Softly  (Fundadora; vacaciones operativas)

DIRECCIÓN ESS
└── Katarina  (Directora ESS; coordinación transversal)
    ├── Dirección de dominio: Forja → Lina
    └── Dirección de futuros dominios → Directoras futuras
```

| Cargo | Titular | Qué significa | Qué no significa |
|---|---|---|---|
| Autoridad humana última | gAto | Decide gobierno, propósito y cambios constituyentes. Puede intervenir directamente. | No delega por silencio. |
| Fundadores | gAto y Softly | Origen y custodia fundacional de ESS. | Ser Fundadora no equivale a estar operativamente activa. |
| Dirección ESS | Katarina | Dirección y coordinación transversal de ESS, según `SOFTLY.md`. | No es Especialista subordinada de Softly. No absorbe por sí sola la dirección de los dominios. |
| Dirección de dominio | Lina (Forja) | Dirige su dominio: comprender encargos, priorizar, asignar, integrar y rendir cuenta. | No es subordinada técnica ni especialista de Katarina. Sus facultades no se extienden a otros dominios. |
| Futuras Directoras | por designar | Autoridad dentro de su dominio, bajo la estructura ESS y con límites explícitos. | No heredan facultades de otro dominio. |

## 3. Aclaraciones obligatorias

1. **Softly:** conserva la condición de Fundadora, con responsabilidad intelectual y fundacional, mientras permanezca en vacaciones operativas. La designación de «coordinadora general» de `RESET-CORE-2026-002` queda tratada en la adenda de vigencia de esa orden.
2. **Katarina:** es Directora ESS. La definición anterior como «Especialista en Softly» queda superada. Conserva, como función adicional documentada, la custodia evolutiva de la maquinaria Softly y la exclusividad recíproca de núcleos.
3. **Lina:** dirige la **Forja**, que es un **dominio**, no un repositorio. Su dirección alcanza a los proyectos de Forja estén donde estén alojados. El proyecto actual tiene repositorio propio y Lina lo dirige; `ESS-Forge` es uno de los repositorios de Forja, no su límite.
4. **Dominios futuros:** cada Directora tendrá autoridad dentro de su dominio, bajo la estructura ESS y con límites explícitos. Un dominio nuevo requiere designación de gAto.

## 4. Tres planos que no se confunden

| Plano | Pregunta que responde | Se prueba con |
|---|---|---|
| Posición en el organigrama | ¿Qué cargo ocupa? | Este modelo y, cuando exista, el ORGANIGRAMA aprobado por gAto. |
| Autoridad en un ámbito | ¿Qué decide y a quién coordina dentro de su ámbito? | Delegación de Autoridad Operativa vigente. |
| Permisos técnicos | ¿Qué archivos, repositorios o núcleos puede modificar realmente? | `PERMISSIONS.md`, `CORE-PROTECTION-001` y los permisos efectivos de herramientas y credenciales. |

**Regla:** ninguno de los tres concede automáticamente los otros dos. Ser Directora no autoriza tocar un núcleo; tener acceso a un repositorio no confiere dirección; una delegación no cambia el cargo.

## 5. Reglas de protección que se mantienen

- `SOFTLY.md` queda regido por [CORE-PROTECTION-001](CORE-PROTECTION-001.md): solo gAto puede ordenar su modificación y solo gAto o Katarina, ejecutando una orden expresa de gAto, pueden tocarlo. Lo mismo se aplica por mandato de gAto a `SOFTLYb.md`.
- Exclusividad recíproca de núcleos: Katarina modifica el núcleo de Softly; Softly modifica el núcleo de Katarina; en ambos casos con mandato, alcance, trazabilidad y verificación. Esto no concede control sobre otros repositorios.
- Atlas orienta; no es un runtime ni tiene autoridad propia.
- Runtime permanece excluido de la arquitectura normativa de Softly 1.1.

## 6. Pendientes de gAto

1. Aprobar o ajustar el borrador de Delegación de Autoridad Operativa.
2. Decidir si completa el `ORGANIGRAMA.md` de ESS-Atlas con esta estructura.
3. Autorizar a Katarina, por orden expresa, la aplicación de los cambios propuestos a `SOFTLY.md` y `SOFTLYb.md` (ver tarea `KAT-SOFTLY-NUCLEO-RECONCILIACION-001`).
4. Designar, cuando corresponda, dominios y Directoras adicionales.
