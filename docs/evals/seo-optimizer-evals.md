# Evals para SEO Optimizer

## Test 1: Score numérico generado
- Input: /seo-optimize content/drafts/test-articulo.md
- Assertion: El reporte de auditoría contiene un score numérico entre 0 y 100 → PASS/FAIL

## Test 2: Reporte guardado
- Input: Verificar docs/reports/ después de ejecutar
- Assertion: Existe un archivo con nombre "seo-audit-[slug]-*.md" en docs/reports/ → PASS/FAIL

## Test 3: Problemas específicos listados
- Input: Leer el reporte de auditoría
- Assertion: El reporte lista al menos los criterios evaluados con PASS/FAIL individual (no solo el score total) → PASS/FAIL

## Test 4: Correcciones aplicadas al archivo
- Input: Comparar el archivo antes y después de ejecutar /seo-optimize
- Assertion: Si había un score <85, el archivo fue modificado (no es idéntico al original) → PASS/FAIL

## Test 5: Veredicto claro emitido
- Input: Leer el reporte y el output de la skill
- Assertion: El reporte indica explícitamente "APROBADO" o "RECHAZADO" — no hay ambigüedad sobre si el artículo puede publicarse → PASS/FAIL
