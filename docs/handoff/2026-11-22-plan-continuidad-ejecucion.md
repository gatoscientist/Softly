# Plan de continuidad y ejecución — Softly

**Fecha de corte:** 2026-11-22  
**Autoridad:** gAto  
**Estado:** plan ejecutivo sobre tareas existentes.  
**Regla expresa:** no crear subtareas, subissues, nuevas tareas ni PR paralelos.

## 1. Principios de ejecución

Este plan aplica `SOFTLY.md` 1.1.0 y el `CHECKPOINT.md` vigente:

- gAto conserva la autoridad humana última.
- La tarea existente es la unidad canónica de coordinación.
- Cada frente conserva un responsable único.
- Los artefactos y commits no despiertan sesiones ni prueban aceptación.
- Se distingue entre diseñado, documentado, implementado, ejecutado, verificado y aceptado.
- No se ejecuta Runtime.
- No se modifica el escritorio real ni se inicia sincronización sin gates demostrados.
- No se crean tareas para representar cada paso interno de una tarea.

## 2. Prioridad inmediata A — Escritorio del gAto

**Responsable directiva:** Sigrid.  
**Registro único:** [Sigrid Issue #4](https://github.com/gatoscientist/Sigrid/issues/4).  
**Especialidad interna:** DEV-INT para integración transversal.

### Objetivo de cierre

Conseguir una inspección local read-only, autenticada y reproducible del escritorio real y del destino espejo, con evidencia durable, sin modificar `C:\\Escritorio` ni inicializar/reparar `D:\\`.

### Secuencia ejecutiva

1. **Softly resuelve la interfaz del host.** Debe exponer el contrato real `softly-bridge/1`, con identidad verificable de host/actor, permisos efectivos, allowlist de operaciones, anti-replay autoritativo y estados/errores definidos. El sobre antiguo `ok/result/success/verified` no es compatible.
2. **Zoe integra su cliente tipado al transporte existente.** No construir un segundo host, listener ni puente. Ejecutar las pruebas de cliente/publicador y aportar evidencia por SHA exacto. No confundir tests escritos con tests ejecutados.
3. **Sigrid valida la integración y dirige la inspección P0 read-only.** Verificar host, actor, raíces, volumen, ancestros, ACL, reparse points e identidad Git sin enumeración recursiva innecesaria, sin red y sin hooks/helpers.
4. **Sigrid clasifica el estado físico de D:.** Solo después de demostrar identidad y permisos puede informar existencia/estado de `D:\\Sigrid`, `ControlPlane`, `Replica` y `Managed`. No crear, reparar, clonar ni sincronizar durante la inspección.
5. **Sigrid entrega un dictamen de integridad.** El resultado debe separar lo observado, no verificable y bloqueado; incluir evidencia y hashes; demostrar que el origen permaneció intacto. El gAto acepta el resultado funcional final.

### Criterios de término

- Transporte real compatible con `softly-bridge/1`, no solo contrato documental.
- Identidad del host y actor comprobada.
- Permisos y operaciones allowlisted demostrados.
- Prueba integrada Windows read-only ejecutada y evidencia recuperable.
- Estado de D: y ControlPlane determinado sin mutaciones.
- Integridad de `C:\\Escritorio` preservada y verificada.
- Sigrid emite aceptación funcional; gAto conserva aceptación final.

### Límites

- No utilizar el sincronizador estacionado de Zoe como si estuviera aceptado.
- Sigrid no modifica `C:\\Escritorio`.
- No escribir, crear o reparar `D:\\Sigrid` durante esta fase.
- No pedir al gAto que copie logs o arme inventarios manuales.
- La consola del gAto solo se solicita cuando exista una operación concreta, autocontenida, con marcador 🔴, riesgos y verificaciones. La consola anfitriona nunca se cierra.

## 3. Prioridad inmediata B — Actualización y restitución de Katarina

**Responsable de integración:** Katarina, bajo autoridad del gAto y coordinación de Softly.  
**Contexto de cierre previo:** Softly Issue #14 completada; no reabrirla.

### Objetivo de cierre

Restablecer una casa canónica propia para Katarina, preservar toda su memoria histórica, reconciliar identidad/contrato/permisos con Softly 1.1 y habilitarla para continuar su misión integral como Agente Softly.

### Decisión previa indispensable del gAto

Confirmar la relación entre:
- `gatoscientist/Katarina`: repositorio propio existente, actualmente con el dictamen de exclusión de Cytryna.
- `gatoscientist/ResKata`: repositorio que conserva la memoria, genealogía e investigaciones de Katarina.

La recomendación de Softly es que ResKata permanezca íntegro como memoria/genealogía y que Katarina tenga su paquete operativo canónico en `gatoscientist/Katarina`. No borrar, vaciar ni renombrar ResKata.

### Recomendación de versión

No instalar directamente 3.0.0 ni 3.1.0 como si fueran paquetes vigentes. Ambas son entradas históricas del CHANGELOG:
- 3.0.0 contiene la transición de AgentDEV a Agent Softly y la dirección de ingeniería.
- 3.1.0 conserva la exclusión de Runtime.
- El paquete actual en ResKata es `0.2.0-experimental`, con cápsula directora y contrato adaptado a Softly 1.1.

La base de reconstrucción recomendada es el paquete 0.2.0-experimental, incorporando los elementos válidos de la genealogía 3.0/3.1 y corrigiendo las restricciones que no reflejen la responsabilidad de Katarina en `SOFTLY.md`. La versión final debe ser coherente en AGENT, CONTRACT, PERMISSIONS, INSTANCE, PROFILE, OPERATING-PROCEDURE, skills, catálogo, README y version.json.

### Resultado esperado

- Casa canónica confirmada por el gAto.
- ResKata preservado, con su memoria y genealogía intactas.
- Dictamen del 20-11 interpretado correctamente como exclusión de Cytryna, no como baja de Softly; el repositorio propio de Katarina deja de presentar su salida de Cytryna como su identidad vigente.
- Paquete de Katarina coherente con Agent Softly y Softly 1.1.
- Cápsula directora interna reconocida; sus especialistas son perspectivas, no agentes externos.
- Responsabilidad indivisible de Katarina por integración y entrega.
- Runtime excluido.
- Auditoría documental/estigmérgica registrada como capacidad posible entre varias, sin reducir la identidad de Katarina a ese rol.
- Autoridad de retiro documental definida con límites de preservación, alcance y trazabilidad; no destruir memoria protegida ni evidencia histórica.

No se debe tocar el repositorio hasta que el gAto confirme la casa canónica y el tratamiento de versión. Esta es la única decisión que bloquea la actualización constitutiva.

## 4. Prioridad C — Proyectos de Lina

**Responsable:** Lina.  
**Registros existentes:** [Warlord Issue #3](https://github.com/gatoscientist/Warlord/issues/3) y [Warlord Issue #2](https://github.com/gatoscientist/Warlord/issues/2).

### Investigación CI — Issue #3

Continuar investigación forense read-only sobre la anomalía de Actions. El siguiente hito es recuperar el payload original o registro de entrega del evento push del run #15 y correlacionarlo con la check suite `121798706323`.

Lina debe cerrar con uno de dos resultados válidos:
- causa raíz demostrada con evidencia reproducible; o
- explicación rigurosa de qué evidencia no expone GitHub y por qué no es posible atribuir una causa.

Hasta entonces:
- no modificar workflow, scripts ni harness;
- no disparar ni reintentar ejecuciones;
- no cambiar `main`;
- no fusionar PR #1;
- no declarar ejecución de Godot ni PASS de pruebas.

### Validación funcional — Issue #2

Mantener separada la demostración del ciclo causal de memoria con Godot 4.6 y dos procesos independientes. No mezclarla con la investigación CI. No solicitar una ejecución Windows al gAto hasta que Lina termine el diagnóstico remoto y pueda formular una intervención concreta y mínima.

### Criterio de término

Informe reproducible, SHA exactos, hechos separados de hipótesis, límites de evidencia y recomendación explícita sobre si se necesita la consola Windows. El cierre de una investigación no equivale a aceptación funcional de Princeps.

## 5. Reconciliación de Zoftly sin abrir tareas nuevas

Los registros actuales son contradictorios:
- Zoe Issue #10 contiene una distribución anterior.
- Cytryna Issue #15 asigna a Sigrid la dirección integral de Zoftly.
- El hilo contiene la instrucción del gAto de que Sigrid es su secretaria y que la interfaz técnica corresponde a Zoe.
- Camila fue retirada del equipo.

La corrección debe hacerse sobre los registros existentes y respetar una directora por proyecto, un responsable técnico claro y la autoridad última del gAto. La interpretación propuesta es:
- Zoe: responsabilidad técnica de su interfaz/Director y su entrega.
- Sigrid: frente del escritorio y su integración local mediante Issue #4, no dirección técnica de Zoftly.
- Katarina: integración transversal de Softly dentro de su mandato, sin apropiarse de la dirección técnica de Zoe.
- Camila: fuera del equipo.

No crear una issue adicional ni duplicar el trabajo. Antes de modificar los cuerpos de Issue #10 o #15, contrastar la decisión más reciente del gAto con el estado exacto de ambas y actualizar solo los registros necesarios.

## 6. Orden de ejecución global

1. Mantener a Lina avanzando en forensics CI read-only; no requiere bloquearse esperando consola.
2. Resolver la interfaz del host Softly y el cliente Zoe para desbloquear la inspección local de Sigrid.
3. Ejecutar la inspección read-only del escritorio cuando el transporte esté demostrado.
4. Obtener la decisión del gAto sobre la casa de Katarina y, con ella, reconciliar el paquete y su identidad.
5. Corregir la contradicción documental de Zoftly en las issues existentes, sin abrir tareas nuevas.
6. Aceptar cada frente únicamente con evidencia y conforme a su autoridad funcional.

## 7. Prohibiciones y control de alcance

- No crear subtareas, subissues, issues nuevas ni PR paralelos.
- No reabrir KAT-SOFTLY-RUNTIME-001 ni utilizar su cierre como razón para dejar a Katarina inactiva.
- No borrar ResKata ni ninguna memoria histórica.
- No fusionar PR #16 de Softly ni PR #2 de Sigrid por conveniencia.
- No usar Runtime.
- No escribir en el escritorio real ni iniciar sincronización.
- No ejecutar workflows de Lina sin autorización.
- No trasladar a gAto la carga administrativa que corresponde a las directoras.
- No declarar una tarea terminada por tener un documento, un commit, un test escrito o un PR abierto.

**Resultado buscado:** terminar frentes completos, no multiplicar registros. Cada directora debe poder continuar dentro de su mandato y entregar un resultado verificable; el gAto interviene únicamente en decisiones estratégicas, permisos nuevos y operaciones locales que requieran su consola.
