# Evals para Niche Analyzer

## Test 1: Reporte generado
- Input: Ejecutar /niche-analyze
- Assertion: Existe al menos un archivo en docs/reports/ con nombre que empieza por "niche-analysis-" → PASS/FAIL

## Test 2: Número mínimo de nichos evaluados
- Input: Leer el reporte generado
- Assertion: El reporte contiene evaluación de al menos 10 nichos distintos → PASS/FAIL

## Test 3: Scoring numérico presente
- Input: Leer el scorecard del reporte
- Assertion: Cada nicho tiene un score numérico calculado (no solo texto descriptivo) → PASS/FAIL

## Test 4: Nicho ganador declarado
- Input: Leer el reporte
- Assertion: El reporte declara explícitamente un "Nicho GANADOR" o "nicho seleccionado" con justificación → PASS/FAIL

## Test 5: Estado actualizado
- Input: Leer content/state/current-niche.md después de ejecutar /niche-analyze
- Assertion: El archivo ya no contiene "(pendiente)" — tiene un nicho real seleccionado → PASS/FAIL

## Test 6: Programas de afiliados incluidos
- Input: Leer el reporte
- Assertion: Se listan al menos 3 programas de afiliados con nombre y porcentaje de comisión → PASS/FAIL
