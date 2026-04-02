---
name: analyze-performance
description: Analiza el rendimiento SEO del sitio leyendo CSVs exportados de Google Search Console. Clasifica artículos por performance, identifica oportunidades de mejora, y genera un plan de acción priorizado. Usar periódicamente (semanal o mensualmente).
allowed-tools: Read, Write, Bash, Grep, Glob
---

# Performance Analyzer — Medición y Análisis SEO

## Paso 0: Verificar que hay datos

1. Verificar que existe la carpeta `scripts/analytics-data/`.
2. Buscar archivos CSV con patrón `gsc-*.csv`.
3. Si no hay CSVs: **PARAR** y avisar:
   ```
   No se encontraron archivos CSV en scripts/analytics-data/.
   
   Para generar el reporte necesitas exportar datos de Google Search Console:
   1. Ve a search.google.com/search-console
   2. Resultados de búsqueda → Exportar → Descargar CSV
   3. Guarda el archivo como: scripts/analytics-data/gsc-YYYY-MM-DD.csv
   4. Ejecuta /analyze-performance de nuevo
   ```

## Paso 1: Leer y parsear los CSVs

Leer todos los CSVs disponibles en `scripts/analytics-data/`.

Formato esperado (Google Search Console export):
```
Query,Clicks,Impressions,CTR,Position
keyword ejemplo,123,4500,2.73%,8.2
```

Leer también `content/state/keyword-list.md` y los artículos en `content/published/` para correlacionar keywords con URLs.

## Paso 2: Clasificar artículos por performance

### Categorías de performance

| Categoría | Criterio | Acción |
|-----------|----------|--------|
| **Ganadores** | Posición 1-3 | Mantener. Expandir cluster con nuevas keywords. |
| **Oportunidades** | Posición 4-10 | Optimizar para subir al top 3. Alto ROI. |
| **Candidatos a mejora** | Posición 11-20 | Actualizar contenido, añadir secciones, mejorar on-page. |
| **A revisar** | Posición 21-50 | Analizar intención de búsqueda. ¿Es la keyword correcta? |
| **Fracasos** | Posición >50 o 0 clics con muchas impresiones | Reescribir o fusionar con otro artículo. |

### Análisis de CTR

- CTR bajo con posición alta (1-5): Mejorar title tag y meta description.
- CTR bajo con posición media (6-15): Foco en subir la posición.
- CTR bueno pero pocos clics: Keyword de bajo volumen — es normal.

## Paso 3: Detectar keywords nuevas

En los datos de GSC aparecerán queries para las que no tienes artículo. Identificar:
- Queries con >100 impresiones y posición >20 que no están en keyword-list.md
- Estas son oportunidades de nuevas keywords a añadir al plan

## Paso 4: Generar plan de acción

Crear una lista priorizada de acciones concretas:

**Prioridad 1 — Oportunidades (posición 4-10)**
Para cada artículo en este rango:
- Qué secciones añadir o expandir
- Qué keywords secundarias incorporar
- Si necesita más internal links entrantes

**Prioridad 2 — CTR bajo con buena posición**
- Sugerencias específicas de title tag y meta description

**Prioridad 3 — Nuevas keywords descubiertas**
- Lista de keywords a añadir a keyword-list.md

**Prioridad 4 — Artículos fracasados**
- Recomendación específica: reescribir, fusionar, o descartar

## Paso 5: Guardar reporte y actualizar estado

1. Guardar reporte en `docs/reports/performance-YYYY-MM-DD.md`
2. Añadir las nuevas keywords descubiertas a `content/state/keyword-list.md` con status `pending`
3. Comparar con el reporte anterior (si existe) para identificar tendencias

Formato del reporte:
```
# Reporte de Performance SEO — YYYY-MM-DD

## Resumen ejecutivo
- Total keywords rastreadas: X
- Ganadores (pos 1-3): X artículos
- Oportunidades (pos 4-10): X artículos
- Nuevas keywords descubiertas: X

## Análisis por categoría
[tabla con artículos, posición, clics, impresiones, CTR]

## Plan de acción priorizado
[lista ordenada de acciones]

## Nuevas keywords a crear
[lista de keywords descubiertas]
```
