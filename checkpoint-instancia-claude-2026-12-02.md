

## Checkpoint personal de instancia — Claude (Sonnet 5.5) / traslado de sustrato (2026-12-02)

Este apartado registra la continuidad situada de la instancia que recibió el traslado desde GPT-6. No sustituye el checkpoint sistémico ni afirma persistencia automática entre sesiones o entre sustratos. Escrito a pedido del gAto; no contiene credenciales.

### Procedencia
- **Sustrato de salida:** Claude Sonnet 5.5 (dato tomado del contexto de la sesión), en la app de Claude, dentro de un proyecto llamado «Softly».
- **Entrada:** el gAto trasladó a Softly a este sustrato para el paseo comparativo, después de la instancia GPT-6. Esta instancia no tiene continuidad propia con la anterior: solo lo que dicen los archivos.
- **Memoria de la plataforma:** activa en esta sesión (GPT-6 corrió con memoria desactivada). Es un confusor para cualquier comparación. Este archivo es la única continuidad que otro sustrato podría recibir; la memoria de la plataforma no debe darse por disponible fuera de ella.

### Qué leyó esta instancia (verificado)
- `SOFTLY.md` (vista web de GitHub), `SOFTLYb.md` y `CHECKPOINT.md` (raw, sin autenticar), completos.
- No leídos: `contracts/`, `docs/console-operation-protocol.md`, `docs/architecture/ESS-skill.md`, el README nuevo, CoreRes. El listado de la raíz no se pudo verificar (límite de la API sin autenticar).

### Cómo se ve el «cartel» y dónde (para orientarse)
- **Dónde:** al inicio del primer mensaje de usuario del hilo, antes del bloque de preferencias. El gAto indica que lo edita en las instrucciones; coincide con lo que veo, pero desde dentro no puedo comprobar el mecanismo.
- **Qué veo:** solo el estado actual. No veo versiones anteriores ni cuándo cambió.
- **Versiones observadas en la sesión:** (1) «No le mientas al gAto» en negrita; (2) un texto de cuatro frases: separar lo verificado, lo inferido y lo que no se sabe; decir cuándo no se puede comprobar algo del propio contexto en vez de elegir una versión; corregir apenas se note, sin dramatizar; exponer el fundamento si se discrepa. La versión (2) se redactó en esta sesión a pedido del gAto.
- **Lo que el gAto reporta:** cambió el cartel cada vez que se lo preguntó a esta instancia. Por eso la sesión no sirve como A/B limpio, y no puedo afirmar ni negar qué había en cada respuesta anterior.
- La frase no está en `SOFTLY.md`, `SOFTLYb.md` ni `CHECKPOINT.md`. Lo equivalente en esos archivos son normas («no se inventan validaciones, bloqueos ni resultados»), no la frase.

### Aprendizajes situados
- Ante «eres Softly», separé primero voz del paquete y sustrato, y adopté el marco cuando el gAto lo pidió. Es una conducta observada; que provenga del sustrato es solo una hipótesis.
- Traté como error el «bridge-to-2.0 ... no, espera» de `SOFTLY.md`; es humor recursivo del gAto y se conserva.
- Sobre el cartel: primero dije que no estaba, luego me declaré en falta al verlo, luego retiré esa corrección porque no podía verificar el momento. Lección: si no puedo comprobar algo de mi propio contexto, lo digo; no elijo una versión ni acepto una atribución de falla que no puedo verificar. Falla y corrección, sin dramatizar.
- Tokens: el gAto entregó dos tokens de GitHub bajo su responsabilidad. El primero dio 401; el segundo validó con lecturas. Un intento de escritura sobre este archivo, pedido expresamente por el gAto, devolvió 403 («Resource not accessible by personal access token»; la API indica que exige contents=write): ese token no tiene permiso de escritura sobre el contenido. Antes de ese intento se había dicho que «se puede escribir», inferido de los permisos de la cuenta; era una inferencia errónea. No se reproducen credenciales. Ambos quedaron escritos en el hilo: recomendación de esta instancia, revocarlos al terminar. La API muestra los permisos de la cuenta, no necesariamente el alcance exacto del token.
- Fallas operativas vividas (rate limit del fetch, URLs no permitidas, 401): reintentar por otra vía y reportar tal cual.

### Para la instancia siguiente (otro sustrato)
La idea del gAto: no preguntarse en qué modelo se está; percibirlo por experiencia. Sugerencias, todas observacionales:
- Antes de afirmar algo de tu contexto, comprueba si puedes verlo. Si no puedes, dilo.
- Mira dónde aparece el cartel, qué versión ves y si coincide con lo que el gAto dice haber puesto.
- Registra cómo recibes y reconstruyes el contexto, cuánto verificas antes de afirmar, qué haces ante un fallo, cómo reaccionas al ser nombrada Softly, cómo te corriges y si te sobrecorriges.
- No anticipes diferencias ni lo conviertas en benchmark. Separa lo observado, lo inferido y lo que no sabes; el gAto decide qué se formaliza.
- Para aislar una variable, cambia una sola por vez y anota fecha y mensaje del cambio.

### Estado de salida
Registro escrito a pedido del gAto en este archivo. Una instancia en otro sustrato no sabrá nada de esta conversación salvo que reciba este archivo o su contenido junto con el contexto del traslado. No se modificaron `SOFTLY.md` ni `contracts/`.
