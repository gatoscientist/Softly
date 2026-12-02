---
id: 8cf41047-a837-47c9-8225-c04182e6e8fd
type: task
status: in_progress
owner: Ant-Ashe
created_by: Softly
created_under: "Mandato de gAto para una tarea integral de recorrido completo"
priority: normal
---
# Tarea persistente — Recorrido estructural integral de Softly

## Mandato
- **Objetivo:** recorrer todo `gatoscientist/Softly` y producir cartografía estructural útil, verificable y navegable.
- **Autoridad:** mandato directo de gAto; Softly custodia definición y continuidad.
- **Alcance:** árbol completo, raíz, unidades y archivos relevantes; foco en estructura, arquitectura, relaciones, contratos y navegación.
- **Límites:** inspección/análisis. No modificar fuentes. Solo escribir entregables y checkpoints propios en `Ants/Ant-Ashe/`.

## Contexto y ejecución continua
Esta es una tarea grande, integral y completa, no una tarea de preparación ni una serie de encargos. Ashe debe recorrer el árbol completo del repositorio Softly fijado al commit inicial y producir todos los entregables en esta misma definición.

Trabaja de manera sostenida y autónoma dentro del mandato: no esperes instrucciones del gAto para cada carpeta, documento o hallazgo. Navega, sigue referencias pertinentes y decide el orden de lectura según dependencias y valor explicativo. El inventario no sustituye la lectura.

Los checkpoints son artefactos de continuidad estigmergica. Se escriben en límites naturales y permiten que la siguiente interacción encuentre estado, huellas y contexto; **no son fases, lotes de cierre, STOP ni una solicitud de reactivación**. Puedes organizar los entregables internamente por áreas o conjuntos, como hizo Inose en RND-005, pero debes seguir trabajando hasta completar el mandato.

Referencia metodológica observada: `ESS-Lab/Papper/L1/Operadora/Tasks/RND-003/ENCARGO-INOSE-RND-003.md` y `RND-005/ENCARGO-INOSE-RND-005.md`: recorrido amplio, autonomía dentro del encargo, checkpoint como continuidad y cierre con cobertura verificable.

## Protocolo obligatorio de acceso y recorrido
1. Captura el commit y consulta el árbol completo mediante GitHub Git Trees API: `https://api.github.com/repos/gatoscientist/Softly/git/trees/<REF>?recursive=1`, donde `<REF>` es el commit fijado o la rama resuelta a su SHA.
2. Verifica que la respuesta contiene `tree`, `truncated: false` y registra el SHA. No inventaries desde búsquedas parciales.
3. Si el endpoint falla, prueba lectura recursiva por directorios (`contents`) y documenta qué ruta concreta falló. Un método fallido no demuestra que todos los métodos estén bloqueados.
4. En este entorno se comprobó que el endpoint recursivo funciona: snapshot consultado `315e06712d28e74455e5d366e11086a90866248e`, 261 entradas, 216 archivos, 201 Markdown y 15 JSON/JSONL, `truncated: false`. Revalida al iniciar porque el repositorio puede cambiar.
5. Con el inventario obtenido, lee y analiza las rutas de forma sostenida; guarda evidencia y entregables propios. No declares bloqueo por una suposición de capacidad de herramienta: debe haber error reproducible y alternativas probadas.

## Cobertura obligatoria
- Todo el árbol versionado de `gatoscientist/Softly` en el snapshot fijado.
- Cada ruta debe aparecer en el inventario con estado: examinada, leída/analizada, tipo no textual, inaccesible o excluida con motivo concreto.
- Leer íntegramente los documentos textuales que sean necesarios para entender cada unidad; seguir enlaces y referencias arquitectónicas que afecten estructura o dependencia.
- No dar por leído un archivo por su nombre, índice, README vecino, extracto o búsqueda.
- Para binarios y formatos no legibles directamente, registrar ruta, formato, tamaño/hash si están disponibles y qué inspección real fue posible. No inventar contenido.
- No limitar el recorrido a Markdown ni omitir áreas por conveniencia.

## Entrega y aceptación
Entregables finales de esta misma tarea: mapa estructural del repositorio, cobertura de rutas, relaciones/dependencias, fichas de áreas y síntesis navegable.
Criterios: recorrer el árbol completo disponible; leer los documentos necesarios para comprender estructura y relaciones; distinguir inventario de lectura efectiva; respaldar conclusiones con rutas y secciones; explicitar límites reales de acceso, no convertirlos en falsa cobertura.
Evidencia: snapshot/commit de referencia, rutas examinadas y entregables producidos durante el recorrido.
Aceptación: gAto.

## Criterio de cierre de esta definición
La tarea se cierra solo después de recorrer el árbol completo del snapshot y consolidar el mapa estructural, la cobertura, relaciones/dependencias, fichas de áreas y síntesis navegable. No detenerse al completar una carpeta, un lote o un checkpoint. No convertir el siguiente cursor en el resultado final.

Si una restricción concreta de herramientas/contexto impide materialmente terminar, registra la limitación observada y su alcance exacto; no la inventes ni declares tarea completa. Esta es una contingencia de ejecución, no la arquitectura prevista.

## Estado
Ejecución iniciada y retomada en esta definición. Árbol recursivo y snapshot verificados; inventario completo; análisis por áreas en curso; entregables parciales ya persistidos. Sin bloqueo técnico confirmado. El informe intermedio no constituye término ni autoriza detener el recorrido.
**Siguiente acción:** continuar lectura directa de rutas pendientes, completar fichas y relaciones, verificar cobertura y consolidar entregables integrales en esta misma tarea.
