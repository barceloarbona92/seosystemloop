# Evals para Content Writer

## Test 1: Longitud mínima
- Input: /write-article "mejores auriculares bluetooth"
- Assertion: El archivo generado tiene >= 1500 palabras → PASS/FAIL

## Test 2: Keyword en H1
- Input: Leer el H1 del artículo generado
- Assertion: El H1 contiene la keyword "auriculares bluetooth" → PASS/FAIL

## Test 3: Meta description
- Input: Leer frontmatter.description
- Assertion: Tiene entre 140-155 caracteres Y contiene la keyword → PASS/FAIL

## Test 4: Estructura H2
- Input: Contar H2s en el artículo
- Assertion: Tiene >= 3 H2s → PASS/FAIL

## Test 5: CTA presente
- Input: Buscar [AFFILIATE_LINK] o "comprar" o "ver precio" en el artículo
- Assertion: Al menos 1 CTA encontrado → PASS/FAIL

## Test 6: No contenido genérico
- Input: Buscar frases como "en el mundo actual" o "como todos sabemos"
- Assertion: 0 frases genéricas encontradas → PASS/FAIL
