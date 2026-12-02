---
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
snapshot: 315e06712d28e74455e5d366e11086a90866248e
status: partial_synthesis_not_final_acceptance
---
# Síntesis trazable — Ant-Briar

## Hallazgo central

Softly no carece de gobernanza: posee una norma raíz, checkpoints, órdenes de reset, contratos de cuatro clases, schemas y un método explícito para distinguir hecho, inferencia, hipótesis, propuesta y ejecución. El riesgo principal observado es que **la evolución del sistema no se ha propagado de manera uniforme a todos los documentos que todavía se leen como operativos**.

La cadena de procedencia está generalmente visible en decisiones, tareas, checkpoints y commits. Sin embargo, índices y referencias cruzadas conservan formulaciones previas, y ciertos artefactos de historia mantienen estados como “accepted” sin incorporar su posterior retiro administrativo.

## Estructura de autoridad y continuidad

1. gAto es la autoridad humana de gobierno; CORE-PROTECTION-001 reserva exclusivamente a gAto la orden de cambiar SOFTLY.md.
2. SOFTLY.md v2.0 es fuente normativa. CHECKPOINT v2.0 destila continuidad, pero no puede corregir por sí mismo contradicciones de la norma.
3. RESET-CORE-2026-002 v1.2.0 actualiza RESET-CORE-001 y contiene adendas de precedencia sobre Runtime. Las adendas cierran administrativamente lo dependiente de Runtime y lo retiran de norma.
4. Contratos describen clases e interfaces, pero no prueban enforcement. Schemas son declarativos cuando no hay validador demostrado.
5. Investigación task-centric conserva correctamente el estado de recomendación/dirección de diseño sin convertirlo en piloto o implementación.
6. Archivos históricos, commits y registros se preservan como evidencia; la preservación no debe confundirse con autoridad vigente.

## Patrones de coherencia

- **Fortaleza:** separación de entrega, lectura, aceptación, ejecución y verificación. El modelo de tarea y entregable requiere evidencia y autoridad de aceptación.
- **Fortaleza:** los informes de investigación distinguen revisión estática, reporte del implementador y validación independiente; por ejemplo ADR-0003 no declara producción validada.
- **Fortaleza:** los registros JSONL y logs apuntan a IDs, rutas y commits, y declaran límites de captura.
- **Debilidad:** no hay una única fuente derivada que haga visible la supersesión de todas las referencias antiguas; los documentos pueden seguir presentando el molde o lens retirado como activos.
- **Debilidad:** un estado de archivo local (“accepted”, “active-standby”) puede sobrevivir a una orden superior de retiro si no se marca explícitamente su alcance temporal.
- **Debilidad:** los índices no siempre son fiables como inventarios exhaustivos; deben comprobarse contra el árbol y el contenido.

## Divergencias principales

Las divergencias con evidencia y clasificación se desarrollan en [DIVERGENCIAS-MATERIALES.md](DIVERGENCIAS-MATERIALES.md). Las más relevantes:
- Runtime declarado fuera de norma, pero ADRs/índices/protocolos/resultados antiguos conservan estados aceptados o ejecutados.
- Molde universal obsoleto, pero operating-model y catálogo lo describen como canónico.
- Lente retirado, pero SOFTLY.md aún contiene su sección operativa.
- Protocolo de consola obligatorio en núcleo, pero su documento y checkpoint declaran activación pendiente.
- Registro taxonómico 1.1.0 con agentes declarados active-standby frente al reset de tres identidades; registro v2 sigue descrito como no canónico/NO-GO.
- Schema de handoff no exige task_id pese a la centralidad task-centric.

## Cobertura y límites

El árbol del snapshot se verificó íntegramente: 261 entradas, 216 blobs, `truncated=false`. Se produjo un inventario con ruta, tipo, tamaño y SHA para cada entrada.

La lectura semántica de contenido fue directa y focalizada, no exhaustiva para todos los 215 archivos textuales. La matriz identifica fuentes de autoridad y los conflictos materiales que pueden demostrarse con los documentos leídos. No se atribuye contenido a las rutas no leídas; su estado de revisión queda marcado en el inventario.

Por esta razón, los artefactos entregados son **resultados analíticos parciales con divergencias sustentadas**, no una certificación de cobertura semántica completa ni una declaración de cierre aceptado. El criterio de tarea que exige revisar cada documento permanece pendiente.

## Recomendación de gobernanza

No realizar correcciones de fuentes desde Briar. Entregar al gAto la matriz de divergencias con impacto y clasificación; cada ajuste debe ser ordenado y ejecutado por la autoridad/responsable correspondiente. El foco debería ser reconciliar la norma y sus referencias operativas, no reabrir decisiones ya cerradas ni convertir cada diferencia histórica en un conflicto actual.

## Artefactos de esta ejecución

- [Inventario completo de rutas](INVENTARIO-RUTAS.md)
- [Matriz de procedencia y coherencia](MATRIZ-PROCEDENCIA-COHERENCIA.md)
- [Divergencias materiales](DIVERGENCIAS-MATERIALES.md)
- [Mapa de estados documentales](MAPA-ESTADOS-DOCUMENTALES.md)



## Divergencias añadidas en la lectura ampliada

La revisión posterior del índice de archivo y de las tareas agregó tres puntos materiales:
- RESET-CORE-002 v1.2.0 aparece en archive/v1.0-legacy/README.md dentro de la lista de materiales inactivos, aunque la orden vigente y el checkpoint actual la citan como fuente aplicable. El índice de archivo advierte que su clasificación es semántica y no mueve archivos, pero la referencia puede confundir la autoridad.
- SOFTLY.md declara v2.0.0 activa y conserva al final un bloque que presenta Softly 1.1 como versión puente. La transición editorial parece incompleta, sin inferir qué texto debería reemplazarlo.
- KAT-SOFTLY-RUNTIME-001 conserva status ready, mientras RESET-CORE-002 adendas 12.1–12.2 ordenan el cierre administrativo de tareas/procesos dependientes de Runtime y prohíben mantenerlos pendientes o bloqueados. Se documenta como conflicto de estado; Briar no la ejecuta ni la cambia.

La síntesis y el índice de entrega se actualizaron con estos hallazgos. La cobertura semántica completa continúa pendiente; los entregables siguen siendo parciales.


## Hallazgo de continuidad adicional
La lectura de logs/threads/README.md confirmó que un índice operativo todavía exige de forma universal las capacidades «Guarda esta incidencia» y «Cierra el Hilo» para agentes nuevos/migrados, mientras el molde vigente declara obsoleta esa herencia. Esto muestra que la deriva no se limita a referencias de Runtime o identidades: también afecta procedimientos transversales que permanecen en índices no marcados como históricos. Se incorpora como D-16; no se modifica el índice desde Briar.
