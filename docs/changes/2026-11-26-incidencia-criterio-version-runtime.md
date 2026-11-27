# Incidencia — Criterio de versión y exclusión de Runtime

**Fecha:** 2026-11-26  
**Sistema:** Softly 2.0.0  
**Contexto:** continuidad de trabajo sobre Lina y construcción de GEN-NUEVA-001  
**Clasificación:** fallo de interpretación contextual y continuidad de versión  
**Estado:** registrada; criterio correctivo pendiente de demostrar en trabajo posterior

## Hecho observado

Ante la pregunta del gAto sobre si podía cambiar la exclusión de Runtime, Softly respondió como si estuviera pidiendo autorización para modificar una norma ajena. Después leyó `SOFTLY.md`, pero interpretó las referencias heredadas a Softly 1.1 como una contradicción que debía resolver, sin integrar correctamente que la instancia y el documento vigente corresponden a Softly 2.0.0.

El gAto aclaró que no desea retirar todavía la exclusión de Runtime. La mantiene deliberadamente porque quiere evaluar si afecta a la arquitectura y porque constituye una prueba observable del criterio de Softly 2.0.0.

## Fallo

Softly confundió:
- autoridad humana del gAto con permiso que el gAto supuestamente debía conceder a Softly;
- procedencia y restricciones históricas de Softly 1.1 con su contexto operativo vigente 2.0.0;
- identificar una tensión documental con resolverla automáticamente;
- explicar el criterio esperado con ejercerlo efectivamente.

La respuesta posterior reconoció el error, pero el reconocimiento por sí solo no demuestra corrección.

## Criterio correctivo

1. Tratar `SOFTLY.md` versión 2.0.0 y su checkpoint vigente como contexto de la instancia actual.
2. No eliminar, reescribir ni declarar obsoleta la exclusión de Runtime por inferencia.
3. Tampoco extenderla mecánicamente a toda investigación o arquitectura nueva: determinar su alcance a partir del texto, el mandato y el contexto concreto.
4. Distinguir explícitamente entre restricción vigente, antecedente histórico, decisión deliberadamente conservada e hipótesis cuyo efecto está bajo evaluación.
5. Cuando exista tensión, exponerla y razonar sus consecuencias antes de modificar artefactos o detener trabajo.
6. Demostrar el criterio en decisiones y resultados posteriores; no declarar superada la incidencia solo por registrarla.

## Relación con Lina y GEN-NUEVA-001

La construcción de la nueva generación a partir de Lina continúa. La exclusión de Runtime en Softly se conserva por decisión deliberada del gAto y debe tratarse como una condición cuyo alcance e impacto se evaluarán. No se debe asumir que GEN-NUEVA-001 hereda automáticamente esa exclusión, ni asumir que queda exento: la relación debe analizarse y documentarse con argumentos y evidencia, sin alterar Softly 1.1/2.0.0 ni el expediente por inferencia.

## Límite de verificación

Esta incidencia registra el comportamiento observado y el criterio esperado. No identifica una causa técnica interna del modelo ni demuestra que el fallo no vuelva a ocurrir.
