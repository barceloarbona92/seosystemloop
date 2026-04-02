# Evals para Publisher

## Test 1: Archivo movido correctamente
- Input: /publish content/drafts/test-articulo.md (con score ≥85 en reporte)
- Assertion: El archivo ya NO existe en content/drafts/ y SÍ existe en content/published/ → PASS/FAIL

## Test 2: Git commit creado
- Input: git log --oneline -1 después de ejecutar /publish
- Assertion: El último commit tiene formato "publish: [slug] — [keyword]" → PASS/FAIL

## Test 3: Sitemap actualizado
- Input: Leer sitemap.xml después de publicar
- Assertion: sitemap.xml contiene una entrada <url> con el slug del artículo publicado → PASS/FAIL

## Test 4: Frontmatter actualizado
- Input: Leer content/published/[slug].md
- Assertion: El frontmatter tiene status: "published" y published_date no está vacío → PASS/FAIL

## Test 5: Bloqueo si score insuficiente
- Input: Intentar /publish con un artículo cuyo reporte muestra score <85
- Assertion: La skill se detiene y muestra error de score insuficiente — el archivo permanece en drafts → PASS/FAIL
