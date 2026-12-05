# TASK-001: Cartografía Estructural de /Softly

**Objetivo:** Generar un mapa detallado de todos los archivos en `/Softly`.

**Pasos:**
1.  Listar recursivamente todos los archivos.
2.  Para cada archivo clave, leer las primeras líneas para determinar su propósito.
3.  Clasificar en:
    -   **Activo:** En uso vigente.
    -   **Duplicado:** Existe otro igual en otra ruta.
    -   **Obsoleto:** Referencia a normas/agentes viejos.
    -   **Basura:** Temporal, log, prueba sin valor.
    -   **Histórico:** Valor genealógico, no operativo.
4.  Entregar reporte en `Sarina/REPORT-CARTOGRAFIA-001.md`.

**Criterio de Término:** Reporte publicado con 100% de los archivos clasificados.
