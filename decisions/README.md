# Decisiones de arquitectura (ADR)

Cada decisión importante se registra para evitar que preferencias o supuestos se conviertan en arquitectura sin discusión.

## ID
ADR-NNNN-titulo-corto.md.

## Registros

- **ADR-0001 — Laboratorio documental antes de Runtime:** decisión inicial conservada en logs/decisions.jsonl. El archivo ADR independiente no está presente en main.
- **ADR-0002 — Incorporar Softly Runtime Mini 0.1:** decisión histórica conservada en logs/decisions.jsonl. El archivo ADR independiente no está presente en main; el snapshot del resultado Mini 0.1 se preserva en archive/RES-20261114-001.v1.old.md.
- [ADR-0003 — Aislamiento y ledger encadenado en Mini 0.2](ADR-0003-aislamiento-y-ledger-encadenado-mini-0.2.md): decisión aceptada en su fecha para un prototipo histórico. No constituye arquitectura vigente ni autorización actual. La norma Softly 1.1 excluye Runtime; ver SOFTLY.md.
- [Plantilla ADR](template-adr.md): estructura mínima para registrar decisiones de arquitectura.

## Estados
Propuesta, Aceptada, Rechazada, Reemplazada.

## Contenido
- Contexto y problema.
- Requisitos y restricciones.
- Opciones consideradas.
- Evidencia y experimentos relacionados.
- Decisión y rationale.
- Consecuencias positivas y negativas.
- Riesgos y mitigaciones.
- Criterio para revisar la decisión.

No modificar una decisión aceptada como si siempre hubiera sido así. Crear una ADR nueva que la reemplace y enlazar ambas.

**Vigencia:** los registros Runtime Mini anteriores son historia experimental. No describen el núcleo vigente de Softly 1.1, que se limita a Prompting + Contratos + GitHub y excluye Runtime. No se deben reactivar por aparecer en este índice, en el JSONL histórico o en ramas antiguas.