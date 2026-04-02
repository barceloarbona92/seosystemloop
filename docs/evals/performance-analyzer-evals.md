# Evals para Performance Analyzer

## Test 1: Bloqueo sin CSVs
- Input: /analyze-performance cuando no hay archivos en scripts/analytics-data/
- Assertion: La skill se detiene y muestra instrucciones claras para exportar desde GSC — no genera reporte vacío → PASS/FAIL

## Test 2: Reporte generado con CSVs presentes
- Input: /analyze-performance con un CSV válido de GSC en scripts/analytics-data/
- Assertion: Existe un archivo "performance-YYYY-MM-DD.md" en docs/reports/ → PASS/FAIL

## Test 3: Clasificación por categorías presente
- Input: Leer el reporte generado
- Assertion: El reporte clasifica artículos en al menos 3 de las 5 categorías (Ganadores, Oportunidades, Candidatos, A revisar, Fracasos) → PASS/FAIL

## Test 4: Plan de acción incluido
- Input: Leer el reporte generado
- Assertion: El reporte incluye una sección de "plan de acción" con al menos 1 recomendación específica y accionable (no solo "mejorar el contenido") → PASS/FAIL
