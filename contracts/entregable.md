# Plantilla — Entregable

```yaml
id: "<uuid-v4>"
type: "deliverable"
status: "draft | delivered | accepted | returned"
owner: "<responsable de la entrega>"
task_id: "<uuid-v4-de-la-tarea-de-origen>"
created_under: "<mandato y contrato aplicables>"
```

## Handoff estándar

Toda entrega operacional de una Ant debe incluir el bloque `handoff` con los ocho campos siguientes. La estructura es común, pero su contenido se adapta al resultado producido. No se deben inventar hallazgos, relaciones o pendientes para completar campos.

```yaml
handoff:
  identification:
    task_id: "<uuid-task>"
    ant_id: "<uuid-ant>"
    ant_name: "<nombre>"
    operational_owner: "<Identidad Mayor>"
    delivery_version: "<versión>"

  universe:
    repository: "<owner/repository>"
    snapshot_sha: "<commit-sha>"
    sources: []
    coverage: "<alcance-cubierto>"
    exclusions: []

  executive_result:
    status: "delivered"
    summary: "<resultado-principal>"
    conclusion: "<conclusión-operativa>"

  findings: []

  cross_relations: []

  pending:
    blockers: []
    dependencies: []
    unresolved_questions: []
    limitations: []

  persistence:
    delivery_path: "<ruta-exacta>"
    commit_sha: "<commit-sha>"
    blob_sha: "<blob-sha-si-disponible>"
    read_back_available: true

  acceptance:
    status: "pending"
    authority: "<identidad-aceptante>"
    accepted_at: null
    task_closure_reference: null
```

### Semántica de los ocho campos

1. `identification`: identifica inequívocamente TASK, Ant, propietaria operacional y versión de entrega.
2. `universe`: declara fuentes, repositorio, snapshot, cobertura y exclusiones. Declarar un snapshot no implica cobertura completa.
3. `executive_result`: comunica el resultado principal y la conclusión operativa.
4. `findings`: contiene hallazgos identificables y su evidencia. Puede quedar vacío cuando el tipo de entrega no produce hallazgos.
5. `cross_relations`: registra complementariedades, dependencias, tensiones, contradicciones o superposiciones observadas. No obliga a inventar relaciones.
6. `pending`: expone bloqueos, dependencias, preguntas no resueltas y limitaciones.
7. `persistence`: identifica ubicación y procedencia verificable de la entrega.
8. `acceptance`: campo reservado a la autoridad aceptante. La Ant no puede declarar unilateralmente aceptada su propia entrega.

Los ocho campos constituyen una interfaz común, no una taxonomía cerrada de resultados. Las listas pueden estar vacías cuando no existan elementos pertinentes.

### Reserva de aceptación y fuente de estado

El campo `handoff.acceptance` es informativo y reservado a la autoridad competente. La aceptación efectiva se registra exclusivamente en la TASK, mediante su estado y bloque de cierre. El handoff no constituye una fuente paralela de estado.

## Resultado
- **Objetivo atendido:**
- **Resumen de lo producido:**
- **Archivos, rutas o cambios:**

## Evidencia y verificación
- **Pruebas o verificaciones ejecutadas:**
- **Resultado observable de cada una:**
- **Referencias, enlaces y SHAs:**
- **Evidencia adjunta o asociada:**

## Límites
- **Qué no se hizo:**
- **Supuestos:**
- **Riesgos o pendientes:**

## Aceptación
- **Criterios cumplidos/no cumplidos:**
- **Estado solicitado:** aceptar / devolver / decidir.
- **Responsable de aceptación:**
- **Decisión y fecha:**

La sección permite documentar los criterios y la solicitud de decisión. La transición efectiva de estado se registra en la TASK, no en el entregable.

## Inmutabilidad de entregas aceptadas

Una entrega aceptada es inmutable. Su contenido, evidencia y procedencia no se modifican para incorporar correcciones posteriores ni para simular una nueva decisión de aceptación.

Toda corrección posterior debe producir:

1. Una nueva versión identificable de la entrega, o
2. Una nueva entrega que referencie explícitamente la entrega anterior.

La nueva versión conserva la procedencia y permite identificar el resultado previamente aceptado. La aceptación de la nueva versión se registra en la TASK correspondiente.

El entregable contiene o enlaza su evidencia. No se crea un expediente de evidencia independiente salvo que una obligación externa concreta lo exija.
