# Catálogo de agentes

Este directorio conserva definiciones, contratos y versiones de agentes que estudiamos o diseñamos. No representa agentes desplegados.

## Estructura

- `profiles/`: fichas por agente ([índice de perfiles](profiles/README.md)).
- `templates/`: briefs, molde de generación y perfiles ([índice de plantillas](templates/README.md)).
- Cada perfil debe tener ID, versión, propósito, límites, capacidades, herramientas, memoria, autonomía, supervisión, evaluaciones y cambios.

## Versionado

Una modificación de instrucciones, herramientas, permisos, memoria o modelo puede alterar el comportamiento. Registrar versión nueva y enlazar experimentos comparativos. No reemplazar silenciosamente la configuración histórica.

## Estados

Propuesto → Diseñado → Prototipado → Probado → Validado → Operativo.

El estado requiere evidencia. Un prompt escrito no equivale a un agente funcional.

## Protocolo de operación de consola

Todo agente que prepare, solicite, ejecute o interprete operaciones de consola debe consultar el [Protocolo universal de operación de consola](../docs/console-operation-protocol.md) antes de preparar o ejecutar el primer bloque de una tarea, y volver a consultarlo si cambian el repositorio, el entorno o el nivel de riesgo.

El protocolo define la consulta previa de checkpoints, hallazgos e informes anteriores; la generación de evidencia Markdown; los límites del registro Git; y la continuidad entre ejecuciones. Esta referencia en el catálogo facilita su descubrimiento por agentes, pero la activación normativa universal sigue pendiente de la referencia correspondiente en SOFTLY.md, que solo el gAto puede modificar.

## Modelo reutilizable e incorporación a proyectos

El modelo de referencia está en [`docs/architecture/agent-model-v0.1.md`](../docs/architecture/agent-model-v0.1.md). Distingue cuatro piezas: definición portable del agente, brief de incorporación, asignación contextual al proyecto y sesión de trabajo.

Usar [`templates/agent-brief.md`](templates/agent-brief.md) para solicitar agentes para un proyecto. El brief no crea agentes ni concede permisos; sirve para analizar la necesidad, seleccionar definiciones existentes, proponer brechas y diseñar asignaciones que deben pasar por las aprobaciones correspondientes.

No mezclar la definición maestra con el contexto de un proyecto. La memoria y los permisos quedan aislados por proyecto salvo autorización explícita y controlada.

## Snapshot histórico del molde

- [agent-generation-mold.v0.1.old.md](templates/agent-generation-mold.v0.1.old.md): copia íntegra de la versión anterior del molde, conservada deliberadamente como respaldo histórico.

El archivo `.old` es un snapshot histórico, no una plantilla operativa. El archivo [agent-generation-mold.md](templates/agent-generation-mold.md) está obsoleto y se conserva como antecedente; no es una fuente operativa. Se aplica el criterio L-01 de Laboratorio de Agentes para distinguir preservación histórica y fuente canónica.

## Taxonomías y coordinación

El registro profesional inicial está en [schemas/agent-taxonomy-registry.json](../schemas/agent-taxonomy-registry.json) y su contrato en [agent-taxonomy.schema.json](../schemas/agent-taxonomy.schema.json). La no-herencia por defecto y la derivación entre pares se rigen por los contratos y definiciones vigentes, no por el molde retirado. Las definiciones disponibles en Active Standby no representan procesos ejecutándose.
