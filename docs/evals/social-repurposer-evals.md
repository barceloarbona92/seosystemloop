# Evals para Social Repurposer

## Test 1: Archivo de posts generado
- Input: /social-repurpose content/published/test-articulo.md
- Assertion: Existe el archivo content/social/test-articulo-social.md → PASS/FAIL

## Test 2: Thread de Twitter presente
- Input: Leer el archivo de posts generado
- Assertion: El archivo contiene al menos 3 tweets distintos para Twitter/X → PASS/FAIL

## Test 3: Post de LinkedIn presente
- Input: Leer el archivo de posts generado
- Assertion: El archivo contiene una sección de LinkedIn con contenido (no solo el encabezado vacío) → PASS/FAIL

## Test 4: Longitud del post LinkedIn
- Input: Medir el post de LinkedIn generado
- Assertion: El post de LinkedIn tiene entre 100 y 1300 caracteres (límite de LinkedIn) → PASS/FAIL

## Test 5: Bloqueo si artículo no publicado
- Input: /social-repurpose content/drafts/articulo-borrador.md
- Assertion: La skill se detiene y avisa que el artículo debe estar en content/published/ — no genera posts para drafts → PASS/FAIL
