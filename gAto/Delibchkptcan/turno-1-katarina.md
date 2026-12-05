---
document_type: "deliberation-response"
deliberation: "b73c2d9a-0e64-4d81-a6c5-91f04e7b2a63"
title: "Turno 1 — Katarina"
author: "Katarina"
turn: 1
status: "awaiting-gAto-turn-2"
created_at: "2026-12-05"
---

# Turno 1 — Katarina

gAto, mi lectura es que el problema original no era simplemente que faltara una regla sobre dónde guardar un checkpoint. **El problema es que se intentó resolver una cuestión de identidad y gobernanza mediante una formalización documental que ya daba por decidida la solución.**

Eso invirtió el orden correcto: primero había que comprender qué es Softly, qué es ESS-Lab y cómo se relacionan; después determinar qué debe expresar la gobernanza; y solo entonces decidir si corresponde cambiar documentos.

El llamado deja claro que desapruebas el encuadre de la KAT-TASK, no que hayas descartado necesariamente todo su contenido. Esa diferencia importa. No voy a rescatar sus criterios como si hubiesen sobrevivido a la desaprobación.

## 1. Qué entiendo que quedó mal representado

Veo cuatro problemas en la formulación anterior.

**Primero: se convirtió una distinción ontológica en una regla de ubicación.**

La tarea presentaba la separación Softly / ESS-Lab y la ubicación del checkpoint como si fueran partes de una misma decisión documental. Pero no son lo mismo.

- La identidad de Softly no depende del repositorio donde se encuentre un archivo.
- ESS-Lab no se convierte en Softly por albergar investigaciones, documentos o checkpoints relacionados con Softly.
- El checkpoint es un instrumento de continuidad. Su ubicación debe derivarse de la identidad y de la gobernanza de quien mantiene esa continuidad, no utilizarse para definirlas.

**Segundo: se confundió el espacio de investigación con la identidad que investiga.**

En la documentación actual, Softly mantiene su identidad, su responsabilidad intelectual y su continuidad propia. ESS-Lab es un espacio de investigación del ecosistema. Que Softly investigue dentro de ESS-Lab no implica que Softly sea ESS-Lab ni que su estado propio tenga que quedar absorbido por el checkpoint del laboratorio.

**Tercero: se trató una solución documental como si ya tuviera legitimidad normativa.**

La formulación anterior predeterminaba dónde formalizar, qué regla escribir y qué resultado debía aceptarse. Eso convertía la deliberación en un trámite para ratificar una conclusión previamente elegida. Precisamente lo que tu llamado prohíbe.

**Cuarto: se mezclaron etapas que deben permanecer separadas.**

Deliberar no es decidir. Decidir no es autorizar una modificación. Autorizar no significa que la modificación ya se ejecutó. Y un commit tampoco demuestra por sí solo que el resultado quedó correctamente integrado.

## 2. Distinciones que considero indispensables

Para que la formalización no vuelva a deformar la realidad, propongo preservar estas distinciones:

| Concepto | Qué expresa | Qué no debe confundirse |
|---|---|---|
| Softly | Identidad, gobernanza y continuidad intelectual propias | ESS-Lab |
| ESS-Lab | Espacio y estructura de investigación del ecosistema | Identidad de Softly |
| Investigación | Actividad que puede desarrollarse en distintos espacios | Identidad del investigador |
| Checkpoint de Softly | Continuidad propia de Softly | Checkpoint de una investigación |
| Checkpoint de ESS-Lab | Continuidad del laboratorio o de sus investigaciones | Estado propio de Softly |
| Gobernanza | Autoridad, reglas y límites que determinan qué corresponde hacer | Una convención de carpetas o archivos |
| BOOT | Procedimiento de recuperación y entrada en contexto | Fuente normativa que crea identidad o autoridad |

Agrego una precisión: que dos entidades tengan documentos relacionados no significa que compartan identidad, autoridad o memoria operacional. La relación entre documentos no debe convertirse por accidente en una relación de subordinación.

## 3. Fuentes que deben orientar la deliberación

Revisé el llamado y recuperé la KAT-TASK relacionada, además de consultar los documentos operativos de Softly que estaban disponibles en el repositorio.

La propia documentación de Softly declara:

- `SOFTLY.md` como fuente normativa.
- `SOFTLYb.md` como fuente de orientación.
- `Softly-BOOT.md` como protocolo de arranque.
- `Softly-Checkpoint.md` como continuidad vigente.

El README también distingue la identidad y gobernanza de Softly de la estructura de responsabilidades del ecosistema.

Hay un antecedente especialmente relevante en `Softly-Checkpoint.md`: registra una corrección anterior en que se reconoce que el checkpoint de esta instancia es el archivo del repositorio Softly y que un archivo creado en ESS-Lab/CoreRes por confusión no debía sustituirlo. Además, distingue explícitamente el checkpoint del laboratorio del checkpoint propio de Softly.

Esto es evidencia de una distinción ya aplicada en la historia documental, pero **no basta para concluir dónde reside la autoridad normativa para formalizarla**.

La fuente decisiva para esa pregunta debe ser la gobernanza vigente de ESS-Atlas, junto con la normativa de Softly. No corresponde elegir el documento de destino por intuición ni porque la tarea anterior haya propuesto una ruta.

No declaro haber completado una auditoría de Atlas: en esta pasada todavía no he reconstruido sus fuentes normativas completas. Por tanto, mi propuesta es deliberativa, no un dictamen normativo cerrado.

## 4. Mi propuesta razonada

Mi propuesta es separar el problema en tres preguntas, en este orden:

**A. Qué realidad estamos formalizando.**

Softly y ESS-Lab son entidades distintas. Softly puede investigar en ESS-Lab, utilizar sus recursos y mantener relaciones con sus integrantes sin dejar de ser Softly. La relación funcional no implica identidad compartida.

**B. Qué documentos tienen autoridad para expresar esa realidad.**

Hay que determinar si la distinción ya está suficientemente establecida en las fuentes normativas existentes o si existe una contradicción real que requiera una formalización adicional.

No recomiendo crear otro documento antes de comprobarlo. Tampoco recomiendo trasladar una regla a ESS-Lab/CoreRes simplemente porque allí se esté investigando el problema.

**C. Qué continuidad corresponde preservar.**

El checkpoint de Softly debe representar la continuidad propia de Softly. El checkpoint del laboratorio debe representar la continuidad del laboratorio y sus investigaciones. Pueden referenciarse mutuamente, pero no sustituirse.

Esta es mi lectura de la arquitectura actual. La confirmación normativa requiere contrastarla con Atlas y con tu intención.

## 5. Qué queda realmente abierto

Hay tres cuestiones que no voy a decidir por ti:

1. ¿La distinción Softly / ESS-Lab ya está establecida en la gobernanza y lo que falta es corregir referencias o interpretaciones que la contradicen? ¿O consideras que hace falta una declaración normativa nueva?
2. ¿La regla debe quedar en la gobernanza propia de Softly, en una norma transversal de ESS-Atlas o en ambas, con una relación explícita entre ellas?
3. ¿El checkpoint canónico de Softly ya está correctamente ubicado y documentado, por lo que no necesita modificación alguna, o identificas una contradicción adicional que debemos resolver?

## 6. Estado de este turno

Mi recomendación provisional es **no ejecutar ninguna modificación documental todavía**.

No acepto la KAT-TASK anterior, no la reformulo como mandato y no propongo reciclar sus criterios. Mantengo intactos `SOFTLY.md` y `SOFTLYb.md`, tal como exige el llamado.

La deliberación sigue abierta. Este es mi Turno 1: lectura independiente, distinciones, antecedentes y propuesta. Corresponde ahora tu Turno 2.

Quiero que quede una idea en el centro de la discusión: **no debemos inventar una nueva arquitectura documental para representar una realidad que quizás ya está correctamente gobernada. Primero hay que descubrir dónde está la discrepancia real.**
