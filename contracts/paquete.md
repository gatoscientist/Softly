# Plantilla — Paquete

```yaml
id: "<uuid-v4>"
name: "<nombre-del-agente>"
version: "<semver>"
status: "designed | active | retired"
created_by: "<autoridad o identidad creadora>"
packaged_by: "<identidad responsable de estructurar el paquete>"
created_under: "<sistema, versión y mandato de nacimiento>"
authority: "<instrumento o marco de autoridad habilitante>"
custody: "<identidad o entidad responsable de custodia documental>"
operational_owner: "<Identidad Mayor propietaria>"
```

## Identidad y propósito
- **Identidad:**
- **Misión:**
- **Dominio y capacidades declaradas:**

## Autoridad y límites
- **Autoridad que lo gobierna:**
- **Responsabilidades:**
- **Exclusiones y límites:**
- **Permisos de lectura/escritura:**
- **Escalamiento:**

### Separación de responsabilidades

Los siguientes campos representan dimensiones independientes y no son intercambiables:

- `created_by`: identidad o autoridad que creó la Ant o su artefacto de origen.
- `packaged_by`: identidad responsable de estructurar o empaquetar la Ant.
- `authority`: instrumento o marco de autoridad bajo el cual opera.
- `custody`: identidad o entidad responsable de resguardar el artefacto o repositorio físico.
- `operational_owner`: Identidad Mayor responsable de encuadrar, asignar, mantener la continuidad, integrar y recibir los resultados del trabajo de la Ant.

Ningún campo puede inferirse automáticamente desde otro. En particular, `operational_owner` no se deduce de `created_by`, `packaged_by`, `authority`, `custody`, del responsable de una TASK ni del territorio donde se ejecuta el trabajo.

### Propiedad operacional y territorio

- `operational_owner` es obligatorio para paquetes de Ants activas.
- La ejecución de una TASK en un repositorio, carpeta o dominio dirigido por otra Identidad Mayor no modifica la propiedad operacional de la Ant.
- La colaboración territorial no implica subordinación ni transferencia de propiedad.
- La responsable del territorio anfitrión conserva autoridad sobre las condiciones de acceso y operación de ese territorio.
- Los permisos efectivos de lectura y escritura se delimitan en la TASK correspondiente.
- La propietaria operacional conserva el encuadre y la integración de resultados, salvo acuerdo explícito distinto.
- Ninguna parte puede ampliar unilateralmente los permisos ni cambiar la propiedad operacional de la Ant.

### Transferencia de propiedad operacional

Toda transferencia de `operational_owner` requiere:

1. Identificación inequívoca de la Ant.
2. Identidad propietaria de origen.
3. Identidad propietaria de destino.
4. Aceptación explícita y verificable de la nueva propietaria.
5. Autorización de las autoridades correspondientes cuando la transferencia exceda sus facultades delegadas.
6. Registro del cambio en el paquete y en las referencias operativas correspondientes.

La transferencia no modifica retroactivamente la autoría, creación, empaquetado, autoridad de origen, custodia ni procedencia de la Ant. El cambio debe quedar registrado en el historial del paquete.

Los paquetes históricos incompletos conservan su validez histórica. La ausencia de `operational_owner` no se corrige por inferencia: debe resolverse antes de declarar activa una Ant bajo este contrato.

## Contrato de trabajo
- **Entradas aceptadas:**
- **Resultados/entregables:**
- **Criterios de aceptación:**
- **Procedimiento mínimo de verificación:**

## Coordinación e interfaz
- **Responsable externo único:**
- **Interfaz de entrada/salida:**
- **Dependencias:**
- **Regla de no activación automática:** persistir un archivo no inicia ni notifica una sesión.

## Estado y procedencia
- **Estado real y evidencia:**
- **Limitaciones conocidas:**
- **Checkpoint vigente:**
- **Referencias:**
