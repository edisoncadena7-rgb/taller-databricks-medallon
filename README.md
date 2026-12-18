# Taller 1 — Productos de Datos con Arquitectura Medallón (Batch y Real Time)

Implementación completa en Databricks Free Edition (Serverless) y Unity Catalog de dos productos de datos end-to-end:

1. **Comercial (Batch — Job programado cada 24 h):** Ingesta idempotente con `COPY INTO` (y `mergeSchema` para evolución de la columna `marca` en día 6), limpieza y SCD Tipo 2 en `plata.clientes` y `plata.productos`, join temporal point-in-time en `plata.ventas` y 4 tablas analíticas en `oro` con funciones de ventana. Incluye `taskValues` + tarea condicional `If/else` en `Job_Comercial`.
2. **Telemetría (Real Time — Trigger `File arrival`):** Structured Streaming con `trigger(availableNow=True)` y checkpoints en volúmenes de Unity Catalog, deduplicación y limpieza con `foreachBatch` + `MERGE` en `plata.lecturas`, y 3 tablas analíticas en `oro` (`ROW_NUMBER + QUALIFY`, `LAG`, media móvil y ventanas de 10 minutos).

## Estructura
- `ProductosDeDatos/Comercial/resources/notebook/`: notebooks `0` a `3` y reinicio `9`.
- `ProductosDeDatos/Telemetria/resources/notebook/`: notebooks `0` a `3` y reinicio `9`.

## Orden de ejecución
1. Ejecutar manualmente `0.Nb_Configuracion` en cada producto.
2. Subir los archivos CSV a los volúmenes correspondientes en Unity Catalog (`comercial.landing.archivos` y `telemetria.landing.eventos`).
3. Ejecutar `Job_Comercial` (por cada día cargado) y dejar que el trigger `File arrival` dispare `Job_Telemetria` por cada archivo de lecturas.