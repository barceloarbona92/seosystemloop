# Scripts — Instrucciones

## analytics-data/

Aquí van los CSVs exportados manualmente desde Google Search Console y Google Analytics 4.
El comando `/analyze-performance` lee estos archivos para generar el reporte de performance.

### Cómo exportar desde Google Search Console

1. Ve a search.google.com/search-console
2. Selecciona tu propiedad
3. Ve a "Resultados de búsqueda" → "Exportar" → "Descargar CSV"
4. Guarda el archivo como: `scripts/analytics-data/gsc-YYYY-MM-DD.csv`

### Formato esperado del CSV (GSC)

```
Top queries report
...
Query,Clicks,Impressions,CTR,Position
keyword ejemplo,123,4500,2.73%,8.2
...
```

### Cómo exportar desde Google Analytics 4

1. Ve a analytics.google.com
2. Informes → Adquisición → Adquisición de tráfico
3. Exportar → CSV
4. Guarda como: `scripts/analytics-data/ga4-YYYY-MM-DD.csv`

## Otros scripts

Añadir aquí scripts auxiliares de validación o deploy cuando sean necesarios.
