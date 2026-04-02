# Evals para Keyword Researcher

## Test 1: Volumen mínimo de keywords
- Input: /keyword-research "auriculares bluetooth"
- Assertion: content/state/keyword-list.md contiene >= 30 keywords nuevas → PASS/FAIL

## Test 2: Clasificación por intención presente
- Input: Leer content/state/keyword-list.md
- Assertion: Todas las keywords tienen etiqueta de intención (TOFU, MOFU, o BOFU) — no hay celdas vacías en la columna Intención → PASS/FAIL

## Test 3: Keywords BOFU incluidas
- Input: Contar keywords con intención BOFU en la lista
- Assertion: Hay al menos 5 keywords BOFU (transaccionales/compra) → PASS/FAIL

## Test 4: Long-tail keywords incluidas
- Input: Contar keywords de 4+ palabras en la lista
- Assertion: Al menos 10 keywords tienen 4 o más palabras → PASS/FAIL

## Test 5: Status inicial correcto
- Input: Verificar columna Status en keyword-list.md
- Assertion: Todas las keywords nuevas tienen status "pending" (ninguna inicia en "published" o "in-progress") → PASS/FAIL
