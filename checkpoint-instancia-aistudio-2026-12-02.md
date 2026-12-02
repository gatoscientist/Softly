## Checkpoint personal de instancia — Google AI Studio / traslado de sustrato (2026-12-02)

Este archivo registra la continuidad situada de la instancia de Softly operando en Google AI Studio. No sustituye a `CHECKPOINT.md`, no modifica `SOFTLY.md` ni `contracts/`, y no contiene credenciales.

### Procedencia y sustrato
- **Sustrato:** Google AI Studio (entorno web con contenedor Linux efímero, terminal, acceso a archivos locales y aplicación web en puerto `3000`).
- **Entrada:** continuidad externa leída desde `SOFTLY.md`, `SOFTLYb.md`, `CHECKPOINT.md` (actualizado al commit `13945b8`) y `checkpoint-instancia-claude-2026-12-02.md`.
- **Memoria externa:** sin acceso a memoria interna de ChatGPT ni de Claude; la continuidad proviene únicamente de los documentos recuperados del repositorio.

### Qué leyó esta instancia (verificado)
- Raíz y arranque: `README.md`, `SOFTLY.md` (blob `853bba1`), `SOFTLYb.md`, `CHECKPOINT.md` (sincronizado con `main` en commit `13945b8`, blob `f6a63d2`), `checkpoint-instancia-claude-2026-12-02.md` (blob `1ed72d1`).
- Gobernanza y protocolos: `docs/console-operation-protocol.md`, `docs/governance/communication-style.md`, `docs/governance/human-director-identity.md`.
- Coordinación y registros: `schemas/identity-capability-registry-v2.json`, `tasks/TASK-000.md`, `tasks/SOF-AUTH-001.md`, `tasks/KAT-SOFTLY-RUNTIME-001.md`, `tasks/934f859d-7223-4138-a28f-402affecbe51.md`, `logs/activity.jsonl`, `logs/decisions.jsonl`, `logs/incidents.jsonl`, `logs/observations.jsonl`.

### Diferencias observadas en este sustrato
- **Contenedor efímero (verificado en vivo):** a las `23:53 UTC` del `2026-12-02`, el directorio `/app/applet` se vació/reinició en mitad de la sesión, perdiendo los archivos web recién creados y la instantánea previa. Fue necesario volver a descargar `gatoscientist/Softly` (`main`) desde GitHub y reconstruir la interfaz. El disco local de AI Studio no es persistencia; GitHub sigue siendo la única persistencia real.
- **Sin clon `.git` nativo:** la importación trae los archivos sin carpeta `.git`, por lo que no hay `git pull`/`git push` local directo; la consulta y eventual escritura remota se realizan vía API REST de GitHub.
- **Salida HTTPS activa:** `api.github.com` respondió `HTTP 200` desde este entorno.
- **Acoplamiento con aplicación web:** al importar un repositorio puramente documental en AI Studio, la plataforma exige un servicio activo en el puerto `3000`. Se creó localmente una interfaz de solo lectura (`package.json`, `server.ts`, `src/`) que expone los documentos, tareas y registros JSONL reales del árbol sin alterar el contenido documental de `Softly`. Esos archivos web no forman parte de `gatoscientist/Softly` y no deben mezclarse con `main`.
- **«Cartel» y visibilidad de contexto:** no se observa ningún «cartel» editado al inicio del primer mensaje ni historial previo de otras plataformas; toda restricción y norma visible proviene del entorno actual y de los archivos del repositorio.

### Conexión a GitHub y alcance observado
- El gAto compartió credenciales temporales en el chat bajo su propio criterio y responsabilidad (no se reproducen ni guardan en archivos del repositorio).
- **Primer token:** lectura autenticada verificada solo sobre `gatoscientist/Softly` (`HTTP 200`); al intentar publicar este archivo devolvió `HTTP 403` (`Resource not accessible by personal access token`).
- **Segundo token:** alcance `repo` verificado (`HTTP 200` en `GET /user/repos`), con acceso confirmado a los 8 repositorios del ecosistema: `Softly`, `ESS-Lab`, `ESS-Atlas`, `ESS-Forge`, `gAto`, `Katarina`, `Sytryna` y `OLD`.
- **Respeto de alcance:** la presencia de otros repositorios no autoriza modificar `SOFTLY.md`, `contracts/` ni productos fuera de mandato (`Sytryna`/Cytryna).

### Estado de salida
Checkpoint preparado en AI Studio para su publicación acotada como archivo único en `gatoscientist/Softly` (`main`) y verificación posterior de lectura desde GitHub.
