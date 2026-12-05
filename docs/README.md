# Documentación de Softly

Esta área reúne principios y documentación transversal del laboratorio. No contiene por sí sola una implementación runtime.

## Entradas principales

- [Conocimiento disciplinar integrado](knowledge-domains.md): dominios de conocimiento definidos por gAto y conexiones posibles, sin mecanismo de convocatoria.

- [Modelo operativo](operating-model.md): responsabilidades y forma de trabajo.
- [Método de investigación](research-method.md): evidencia, fuentes y síntesis.
- [Protocolo universal de operación de consola](console-operation-protocol.md): continuidad entre bloques, informes persistentes, trazabilidad y registro Git controlado. Su aplicación está descrita en SOFTLY.md.
- [Arquitectura](architecture/README.md): modelos de agentes, coordinación y conocimiento.
- [Gobernanza](governance/README.md): identidad de la dirección humana y protocolo de comunicación.
- [Seguridad](security/threat-model.md): amenazas y controles a considerar.
- [Propuesta de gobernanza Git](security/git-governance-proposal.md): diseño de protección de rama, revisión, firma, respaldo y recuperación; pendiente de aprobación, no aplicado.
- [Investigación aplicada](research/cytryna-agent-integration-lessons.md): lecciones estáticas del caso Cytryna.
- [Traspaso de continuidad](handoff/2026-11-13-continuidad-wachita.md): antecedente de trabajo, conservar como registro histórico.

## Herramienta funcional

- [Sytryna](../Sytryna/README.md): herramienta operativa vigente bajo la custodia técnica de Lina. La documentación específica de implementación y los contratos de la Forja prevalecen para sus detalles técnicos.

## Convención

Los documentos de arquitectura y gobernanza pueden tener estados distintos. Revisar el estado indicado en cada documento; una propuesta no equivale a una decisión aprobada ni a una capacidad implementada.

- [Modos y autocoordinación](architecture/operational-modes-and-autocoordination.md): conmutador, espera activa, eventos y handoffs.
- [Modelo de coordinación task-centric](architecture/task-centric-coordination.md): unidad tarea, dependencias, responsables y tres dimensiones de coordinación.

- [Checklist de Entrega Documental](agent-delivery-checklist.md): auto-revisión declarativa y no bloqueante de paquetes de agentes.
- [Checkpoint vigente de Softly](../Softly-Checkpoint.md): continuidad intelectual y estado de vacaciones operativas.
