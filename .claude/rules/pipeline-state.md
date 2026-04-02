# Pipeline State — Reglas de Estado

## Archivos de estado del pipeline

El pipeline mantiene estado en dos archivos. Léelos al inicio de cada operación y actualízalos al final.

### content/state/current-niche.md
- Contiene el nicho activo, score, justificación y programas de afiliados.
- Actualizado por: `/niche-analyze`
- Leído por: todos los demás commands para contexto de nicho.

### content/state/keyword-list.md
- Contiene la lista maestra de keywords con su status.
- Columnas: Keyword | Intención | Dificultad | Prioridad | Status | Slug
- Status válidos: `pending` → `in-progress` → `published`
- Actualizado por: `/keyword-research` (añade keywords), `/write-article` (pending → in-progress), `/publish` (in-progress → published, añade slug)
- Leído por: todos los commands del pipeline para saber qué está pendiente.

## Protocolo de lectura de estado

Al inicio de cualquier operación del pipeline:
1. Leer `content/state/current-niche.md` para saber el nicho activo.
2. Leer `content/state/keyword-list.md` para saber qué keywords están disponibles.
3. Si los archivos están vacíos o contienen "(pendiente)", informar al usuario qué step previo falta ejecutar.

## Protocolo de escritura de estado

Al finalizar cualquier operación que modifique el estado:
1. Actualizar el archivo de estado correspondiente inmediatamente.
2. Mantener el formato de tabla de `keyword-list.md` intacto.
3. Nunca borrar filas de `keyword-list.md`, solo cambiar el status.

## Selección automática de siguiente keyword

Cuando `/write-article` se invoca sin argumento:
1. Leer `keyword-list.md`
2. Seleccionar la primera keyword con status `pending` y prioridad más alta (1 > 2 > 3)
3. Cambiar su status a `in-progress`
4. Proceder con la redacción
