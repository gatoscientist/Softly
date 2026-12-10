---
id: f863a78d-62e2-4a44-a614-b654cd8a32c5
type: task
status: "cancelled"
owner: Ant-Briar
created_by: Softly
created_under: "Mandato de gAto para una tarea integral de recorrido completo"
priority: normal
---
# Tarea persistente — Recorrido epistemológico integral de Softly

## Mandato
- **Objetivo:** recorrer todo `gatoscientist/Softly` y producir análisis verificable de coherencia, procedencia, estados documentales y trazabilidad.
- **Autoridad:** mandato directo de gAto; Softly custodia definición y continuidad.
- **Alcance:** árbol completo, especialmente relaciones entre normas, checkpoints, contratos, tareas, investigaciones, entregables y archivo.
- **Límites:** inspeccionar y analizar; no editar fuentes, cambiar estados ni resolver decisiones de gobierno. Escribir solo entregables/checkpoints propios en `Ants/Ant-Briar/`.

## Contexto y ejecución continua
Esta es una tarea grande, integral y completa, no una tarea de preparación ni una cadena de encargos. Briar debe recorrer el árbol completo del repositorio Softly fijado al commit inicial y producir todos los entregables en esta misma definición.

Trabaja de manera sostenida y autónoma dentro del mandato. No esperes una nueva instrucción del gAto para cada área o documento. Recorre fuentes, referencias y artefactos; compara autoridad, temporalidad, alcance, estado y procedencia. Investiga divergencias hasta donde permita la evidencia y registra incertidumbres reales.

Los checkpoints son huellas estigmergicas de continuidad. Se actualizan en límites naturales y permiten retomar contexto; **no son fases, lotes de cierre, STOP ni una solicitud de reactivación**. Puedes organizar internamente el análisis y sus archivos de salida por conjuntos, pero no interrumpas el mandato por completar un conjunto.

Referencia metodológica observada: `ESS-Lab/Papper/L1/Operadora/Tasks/RND-003/ENCARGO-INOSE-RND-003.md` y `RND-005/ENCARGO-INOSE-RND-005.md`: alcance amplio, trabajo autónomo, checkpoints no equivalentes a detener y aceptación basada en cobertura y evidencia.

## Protocolo obligatorio de acceso y recorrido
1. Captura el commit y consulta el árbol completo mediante GitHub Git Trees API: `https://api.github.com/repos/gatoscientist/Softly/git/trees/<REF>?recursive=1`, donde `<REF>` es el commit fijado o la rama resuelta a su SHA.
2. Verifica `tree`, `truncated: false` y registra el SHA. No inventaries desde búsquedas parciales.
3. Si falla, prueba lectura recursiva por directorios (`contents`) y registra errores concretos por ruta. El fallo de una vía no demuestra que todas estén bloqueadas.
4. En este entorno se comprobó que el endpoint recursivo funciona: snapshot consultado `315e06712d28e74455e5d366e11086a90866248e`, 261 entradas, 216 archivos, 201 Markdown y 15 JSON/JSONL, `truncated: false`. Revalida al iniciar.
5. Continúa con el análisis integral y la producción de entregables. No cierres como bloqueada sin error reproducible y alternativas probadas. Si un recurso de herramienta falla, busca otra vía autorizada y sigue con el resto mientras preservas la evidencia.

## Cobertura obligatoria
- Todo el árbol versionado de `gatoscientist/Softly` en el snapshot fijado.
- Inventariar cada ruta y declarar estado real de revisión.
- Revisar fuentes normativas, tareas, checkpoints, contratos, investigaciones, entregables, archivo y referencias cruzadas, sin asumir que una categoría queda cubierta por su índice.
- Para cada divergencia material, localizar y contrastar fuentes; clasificarla como conflicto, evolución, histórico, distinto alcance, ambigüedad o no verificable.
- No modificar fuentes, cambiar estados ni resolver decisiones de gobierno.
- Para formatos no textuales, registrar existencia y límites de inspección sin atribuirles contenido no examinado.

## Entrega y aceptación
Entregables finales de esta misma tarea: matriz de procedencia y coherencia, divergencias materiales sustentadas, mapa de estados documentales y síntesis trazable.
Criterios: recorrer el árbol completo disponible; contrastar documentos según su función y autoridad; separar hecho, inferencia e hipótesis; registrar rutas y secciones; no resolver decisiones de gobierno ni modificar fuentes.
Evidencia: snapshot/commit, fuentes inspeccionadas y entregables generados durante el recorrido.
Aceptación: gAto.

## Criterio de cierre de esta definición
La tarea se cierra tras recorrer el árbol completo del snapshot y entregar matriz de procedencia/coherencia, divergencias materiales, mapa de estados documentales y síntesis trazable. No detenerse al completar un área, lote o checkpoint ni dejar el análisis para nuevas invocaciones.

Si una restricción concreta de herramientas/contexto impide materialmente terminar, registra la limitación observada y la cobertura exacta; no la inventes ni declares cierre completo. Es contingencia, no diseño normal.

## Estado
Lista para iniciar; recorrido no ejecutado. Sin bloqueos conocidos, sujeto a verificar acceso y volumen.
**Siguiente acción:** capturar snapshot e iniciar el recorrido integral hasta producir los entregables completos en esta definición.


---

## Cierre administrativo por mandato Full Ants — 2026-12-10

- Estado previo: ready.
- Estado final: `cancelled`.
- Autoridad: decisión expresa de gAto de archivar integralmente las Ants heredadas y cancelar toda TASK abierta o inconclusa, sin migración a Ants v2.
- Motivo: Mandato integral heredado no ejecutado; no se transfiere a Ants v2.
- Aceptación: cancelación administrativa; no acepta entregas ni certifica cumplimiento. Los artefactos, resultados parciales, dependencias y procedencia anteriores se preservan.
- Continuidad: no se transfiere esta TASK ni su identificador. Una necesidad futura requerirá una TASK nueva bajo contrato v2.
