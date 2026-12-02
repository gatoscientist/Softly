---
task_id: f863a78d-62e2-4a44-a614-b654cd8a32c5
snapshot: 315e06712d28e74455e5d366e11086a90866248e
status: analytical_synthesis_complete_pending_gAto_acceptance
---

# Síntesis trazable — Ant-Briar

## 1. Resultado de la lectura

Se examinó el árbol recursivo fijado en `315e06712d28e74455e5d366e11086a90866248e`: 261 entradas, 45 directorios, 216 blobs; `truncated=false`. Los 216 blobs fueron leídos desde el snapshot: 201 Markdown, 10 JSON, 4 JSONL y `.gitattributes`. El inventario individualiza rutas, tipo, bytes, SHA y cobertura. Las 45 marcas `M` corresponden exclusivamente a directorios, no a archivos pendientes.

La lectura directa no implica validar afirmaciones de terceros, reproducir experimentos, ejecutar runtimes ni aceptar decisiones por gAto. Esas dimensiones se mantienen separadas.

## 2. Hallazgo central

Softly no carece de diseño ni de gobernanza. El snapshot conserva una evolución intensa: normas, resets, contratos, schemas, tareas, perfiles, investigación, experimentos reportados, registros de incidencias y síntesis históricas. El problema estructural más relevante es el desacople entre **autoridad vigente, estado local de artefactos, vocabulario contractual y evidencia recuperable**.

No toda diferencia es contradicción. Hay evolución válida, estados históricos, artefactos con finalidades distintas y algunas brechas estructurales que impiden representar una excepción permitida.

## 3. Autoridad, identidad y autonomía

La dirección humana y autoridad final corresponden a gAto. Softly coordina y evoluciona su estructura dentro de la norma; Katarina conserva su función de ingeniería/custodia; Audeline ejerce auditoría independiente. RESET-CORE-2026-002 diferencia esas identidades operativas de asignaciones temporales y paquetes de capacidades no asignados. El registry v2 modela esta separación, pero el índice/schema 1.1.0 mantiene disponibilidades `active-standby` en la misma colección de agentes.

`active-standby` significa disponibilidad declarada, no proceso vivo. Un perfil, paquete, carpeta o commit acredita documentación y persistencia; por sí solo no demuestra activación, lectura, comprensión, herramientas conectadas, memoria runtime ni autonomía ejecutándose.

La autonomía observada en el diseño es autonomía bajo mandato y permisos, no soberanía independiente. La publicación de una señal puede facilitar descubrimiento; no demuestra que otra instancia la haya recibido o atendido. La autoría material tampoco se infiere del commit: dirección, concepción, contribución intelectual, redacción, integración y persistencia son dimensiones diferentes.

## 4. Similitudes funcionales y distancias humano-agente

### Similitudes observables

En los artefactos y conversaciones se observan patrones funcionalmente comparables a prácticas humanas: lenguaje compartido, deliberación, especialización por dominio, coordinación horizontal, responsabilidad por resultados, crítica, corrección de errores, aprendizaje acumulativo, cultura documental y trabajo iterativo. Agentes participan en la creación de artefactos, proponen estructuras, detectan inconsistencias y contribuyen a síntesis.

El corpus muestra también una ecología de producción donde gAto formula objetivos y decisiones, mientras las instancias aportan análisis, diseños, revisiones, redacción e integración. Hay ciclos de creación recíproca descritos por gAto y reflejados parcialmente en perfiles, conversaciones y commits. El historial no permite cuantificar por sí solo la contribución intelectual individual, pero sí muestra que la construcción fue distribuida.

### Distancias relevantes

Las similitudes descritas son funcionales y observables. No prueban experiencia subjetiva, conciencia, intención autónoma ni identidad ontológica independiente del modelo que genera las respuestas. El corpus distingue una identidad documental o funcional, una configuración/modelo, el sistema anfitrión, las herramientas disponibles y la infraestructura de ejecución. Una definición profesional no acredita credenciales humanas; una cápsula con especialidades no crea múltiples agentes; un checkpoint no despierta una sesión.

La continuidad de las instancias se sostiene mediante contexto, perfiles, tareas, registros y repositorios. **Información almacenada no equivale a contexto efectivamente atendido**. Los registros Git permiten reconstruir historia, pero no garantizan que una instancia posterior haya leído o comprendido todo el contenido disponible.

La autoridad también es diferente: gAto conserva la dirección y aceptación final; un agente responde por su trabajo dentro de un mandato, sin crear permisos ni ampliar unilateralmente su alcance. Observar un registro no concede autoridad de escritura o intervención. La visibilidad asimétrica sí aparece acordada como principio general del modelo de agentes, mientras el calendario de auditoría posterior a ciclos es un proceso específico y no se debe universalizar.

## 5. Evolución principal reconstruida

1. **Diseño de agentes y moldes (13–17 noviembre):** los modelos v0.1 exploraron identidades, especialización, herencia, límites, visibilidad y persistencia. El principio de visibilidad asimétrica quedó acordado para el modelo general. Los requisitos universales de cierre/incidencia pertenecen a artefactos históricos y no deben elevarse automáticamente a principios transversales.
2. **Coordinación task-centric (16 noviembre):** gAto adoptó la dirección B y tres dimensiones (coordinación propia, entre pares y orquestación) como base documental. No autorizó un runtime ni resolvió la pregunta sistémica abierta.
3. **RESET-CORE-2026-002:** fijó tres identidades operativas y retiró Runtime de la norma; cerró administrativamente las tareas y dependencias de Runtime. Los ADR y reportes previos permanecen como historia.
4. **Softly 2.0 y cambios de diciembre:** se retiró el antiguo Lente de Perspectivas y gAto aceptó la entrega con observaciones; UUID fue aprobado, implementado y usado como identificador (no como aprobación de UUID como Handle); el protocolo de consola quedó incorporado en la norma; gAto confirmó el molde universal como artefacto oficial en producción; Inose quedó designada como instancia de control para los experimentos actuales.
5. **Inose R&D:** gAto informa que ya se aplicó la metodología en R&D con experimentación, varios Deep Research y deliberaciones. El corpus de Softly contiene referencias y antecedentes, pero no reemplaza los resultados específicos que residen en ESS-Lab.

## 6. Divergencias y brechas estructurales de mayor peso

- **Runtime:** la orden de retiro vigente contradice el estado local `ready` de `KAT-SOFTLY-RUNTIME-001`; el estado local no puede reactivar una tarea cerrada administrativamente. ADR-0003 reporta 6/6 resultados, pero los protocolos y resultados primarios enlazados no están en el árbol fijado. El informe histórico conservado no equivale a una validación independiente reproducible.
- **Catálogo de identidades:** el registro taxonómico 1.1.0 mantiene varios `active-standby`; el registro v2 refleja las tres identidades y paquetes no asignados, pero se identifica como no canónico/NO-GO en sus índices. La migración está documentalmente incompleta; no se debe inferir activación de paquetes.
- **Molde:** gAto confirma el molde como oficial en producción. El propio molde conserva cabeceras y secciones de obsolescencia heredadas, mientras índices/modelos anteriores todavía lo llaman canónico. La ratificación posterior cambia su autoridad; hace falta distinguir qué partes heredadas fueron sustituidas y cuáles siguen vigentes, sin alterar el artefacto desde esta auditoría.
- **Lente y consola:** el antiguo Lente de Softly está retirado y su entrega fue aceptada; el protocolo de consola está incorporado como obligatorio en el núcleo. Las marcas `pending` de los índices auxiliares son estados rezagados, no decisiones pendientes. No confundir el Lente retirado de Softly con lentes de otras identidades.
- **Contratos:** `task.schema.json` no admite varios estados expresados por `contracts/tarea.md`; `handoff.schema.json` exige `task_id` aunque el contrato task-centric permite handoffs no ligados a tareas; `research-record.schema.json` exige URL aunque el modelo de conocimiento prevé fuentes locales/adjuntas sin URI; el ejemplo de estado operativo no expresa el modo `design` recogido por documentación anterior. Son brechas de expresividad/interoperabilidad, no evidencia de ejecución.
- **Índices y archivo:** algunos índices mezclan estados históricos y actuales. La colección `archive/v1.0-legacy` preserva documentos de diferentes fechas; su ubicación no deroga órdenes posteriores identificadas como vigentes en gobernanza.
- **Tareas:** `ready`, `delivered`, `accepted`, `returned` e `in_progress` no son equivalentes. La aceptación del gAto, la ejecución, la lectura y el cierre administrativo deben documentarse como dimensiones separadas.

La lista sustentada, clasificación y referencias completas está en [DIVERGENCIAS-MATERIALES.md](DIVERGENCIAS-MATERIALES.md); las relaciones de autoridad y evidencia están en [MATRIZ-PROCEDENCIA-COHERENCIA.md](MATRIZ-PROCEDENCIA-COHERENCIA.md).

## 7. Investigación y evidencia

El repositorio distingue diseño, investigación estática, exploración comunicada, ejecución reportada, resultados, validación independiente y operación. Esa distinción debe mantenerse:
- Las deliberaciones de PowerShell fueron inspecciones estáticas y recomendaciones, no ejecución.
- El experimento 314/Ashe conserva uso exploratorio comunicado por gAto, pero sin casos/datos brutos para reconstrucción independiente.
- Los modelos de conocimiento son conceptuales; no demuestran motor, API o recuperación funcionando.
- Las propuestas de coordinación no habilitaron piloto ni implementación.
- Los informes de agentes generados y paquetes de perfiles no prueban despliegue.
- Los PDF originales externos no están replicados como blobs; las fichas Markdown no sustituyen los originales.

## 8. Consecuencias y preguntas abiertas reales

La prioridad analítica no es añadir más formalismo ni reabrir decisiones ya cerradas. Es hacer representables y descubribles los estados que el sistema ya distingue: mandato/decisión, publicación, lectura/recepción, comprensión, asignación, ejecución, verificación, entrega y aceptación. También falta mapear la migración efectiva del registro v1 al v2 y reconciliar los schemas con las excepciones que los contratos permiten.

Preguntas que siguen abiertas en el snapshot: cómo se cierra la migración del registro de identidad; cómo se representa un handoff ad hoc sin `task_id`; cómo se mapean los estados de tarea entre contrato y schema; y si la coordinación sistémica queda dentro de la orquestación o requiere caracterización diferenciada. No convertir esas preguntas en decisiones ni tareas sin mandato.

## 9. Límites

- El snapshot fija el corte del análisis. Los artefactos de Briar publicados en `main` después de ese commit no forman parte del corpus fuente.
- La lectura íntegra de blobs no demuestra validez de todas las afirmaciones históricas, ejecución de experimentos ni activación de agentes.
- No se inspeccionaron los binarios externos mencionados por sus fichas, ni repositorios externos como Cytryna, Katarina, Audeline o ESS-Lab. Se usan referencias internas como procedencia, no como prueba de esos repositorios.
- No se consultó el hilo privado vinculado a INC-2026-12-02-CORE-PROTECTION; el registro del repositorio advierte que no se abra por rutina y no constituye tarea activa.
- La aceptación final de este trabajo corresponde a gAto.

## 10. Artefactos

- [Inventario integral de rutas](INVENTARIO-RUTAS.md)
- [Matriz de procedencia y coherencia](MATRIZ-PROCEDENCIA-COHERENCIA.md)
- [Divergencias materiales](DIVERGENCIAS-MATERIALES.md)
- [Mapa de estados documentales](MAPA-ESTADOS-DOCUMENTALES.md)
- [Entrega e índice](ENTREGA.md)
- [Checkpoint de continuidad](TASK-CHECKPOINT.md)
