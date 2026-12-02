---
id: "a3552eb0-a339-440d-a8c3-e6dc0f7efa69"
type: deliverable
status: draft
owner: Ant-Ashe
task_id: "8cf41047-a837-47c9-8225-c04182e6e8fd"
created_under: "Cartografía estructural integral de Softly"
---
# Síntesis estructural de Softly — Ant-Ashe

**Snapshot:** `315e06712d28e74455e5d366e11086a90866248e`  
**Estado:** síntesis parcial de áreas leídas. No es la síntesis final ni certifica recorrido completo.

## Respuesta estructural provisional

Softly se organiza como un ecosistema documental de gobernanza, coordinación y formalismo. La raíz distingue norma (`SOFTLY.md`), continuidad (`CHECKPOINT.md`) y orientación (`README.md`). La tarea es la unidad canónica de coordinación, mientras los resultados, checkpoints y contratos preservan responsabilidad, evidencia y continuidad. El repositorio funciona como superficie de memoria documental y trazabilidad; los documentos no equivalen por sí mismos a un runtime ni activan sesiones.

## Capas funcionales observadas

1. **Gobierno y orientación:** raíz normativa, checkpoint, README y documentos de gobernanza.
2. **Contratos y formalismo:** cuatro clases de artefactos operativos; schemas que describen estructura de datos.
3. **Agentes:** catálogo, perfiles, plantillas y modelos; el estado documental no prueba despliegue ni capacidad.
4. **Arquitectura y protocolos:** coordinación task-centric, modelo individual especializado, ESS, conocimiento disciplinar y operación de consola.
5. **Investigación y aprendizaje:** fuentes, notas, síntesis, coordinación y método de investigación.
6. **Evidencia y observabilidad documental:** logs, observaciones, tareas, respuestas, experimentos y evaluaciones.
7. **Preservación:** archive y snapshots históricos, que deben distinguirse de fuentes operativas vigentes.

## Principios que atraviesan las áreas
- Autoridad no se deriva de identidad, archivo, commit o capacidad técnica.
- Capacidad declarada y capacidad demostrada son estados diferentes.
- Evidencia, inferencia, hipótesis, propuesta y decisión deben distinguirse.
- Checkpoint es una señal compacta de continuidad, no bitácora ni mecanismo de activación.
- Un índice organiza y enlaza; no sustituye lectura de la fuente.
- El estado “diseñado”, “propuesto” o “pendiente” debe preservarse al sintetizar, sin convertirlo en implementación.
- El histórico conserva procedencia, pero no gobierna automáticamente la operación actual.

## Hallazgos localizados, aún no dictámenes
- La plantilla de tarea y el JSON Schema enumeran vocabularios de estado diferentes. Se requiere determinar si sus ciclos son deliberadamente distintos o si existe una inconsistencia que deba escalarse.
- El README de plantillas de agentes contiene duplicación editorial en enlaces/descripciones.
- SOFTLY incluye una nota editorial autorreferencial dentro de la sección sobre estado de puente 2.0; se registra, sin intervenir la fuente normativa protegida.
- El inventario original presentaba una suma errónea en la etiqueta de extensiones (“otros: 216”); el recálculo directo del árbol da 201 Markdown, 10 JSON, 4 JSONL y 1 `.gitattributes`, total 216 archivos. Esta corrección afecta el resumen estadístico del inventario, no el árbol ni la cobertura.

## Lo que esta síntesis no afirma
No afirma que los 216 archivos estén leídos; no certifica links de todo el repo; no declara todos los schemas validados; no atribuye implementación runtime a diseños; no cierra preguntas abiertas de arquitectura; no recomienda cambios normativos.

## Próxima consolidación
Completar lectura por área y archivo; cotejar enlaces internos y relaciones task/decision/research/deliverable; revisar registros no Markdown y archivos históricos según su función; actualizar cobertura; reemplazar esta síntesis parcial por una final sustentada en el recorrido integral.

## Integridad de registros y cronología
Los cuatro archivos JSONL del snapshot contienen 29 líneas; todas se parsearon como JSON válido. Activity registra 22 eventos entre 13 y 17 de noviembre; decisions 3 registros de 13–14 de noviembre; incidents 3 y observations 1, ambos del 16 de noviembre. Por tanto, su contenido es una historia documental del corte, no evidencia de ejecución agéntica en vivo el 2 de diciembre.

## Contradicciones de documentación que cruzan unidades
- El molde universal está rotulado obsoleto en el checkpoint raíz y en su propio documento, pero aparece como canónico en README de plantillas y en el documento de modos operativos.
- El protocolo de consola está incorporado como obligatorio en la norma y el checkpoint, mientras su frontmatter, texto y dos índices conservan “referencia pendiente”.
- La plantilla y el schema de tarea tienen conjuntos de estados diferentes.
Estas tensiones son observaciones de consistencia y navegación. No autorizan a modificar fuentes ni permiten resolver automáticamente cuál documento debe cambiar.

## Límite de los artefactos declarativos
Los schemas, perfiles, modelos de agente, órdenes de gobernanza y protocolos definen forma, autoridad o procedimiento. Su presencia no demuestra enforcement, runtime, sesión activa, ejecución de pruebas ni permiso efectivo. La arquitectura distingue explícitamente esas capas, y la cartografía debe conservar esa distinción.

## Integridad de navegación experimental
En el snapshot, `experiments/README.md` declara que los subdirectorios de protocols/results/cases no tienen artefactos sustantivos más allá de README. Los índices `experiments/protocols/README.md` y `experiments/results/README.md` enumeran cuatro rutas de documentos que no existen en el árbol ni se recuperan de main (404). Esta es una discrepancia verificable entre índice y destino. La síntesis no atribuye contenido a esos documentos ausentes.
