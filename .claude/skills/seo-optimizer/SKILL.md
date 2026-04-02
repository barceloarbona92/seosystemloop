---
name: seo-optimize
description: Audita y optimiza el SEO on-page de un artículo. Genera un score 0-100 y aplica las correcciones necesarias directamente en el archivo. Usa después de escribir contenido o cuando necesites mejorar el rendimiento SEO de una página.
allowed-tools: Read, Write, Edit, Bash, Grep, Glob
---

# SEO Optimizer — Auditoría y Optimización On-Page

## Input
$ARGUMENTS — ruta al archivo del artículo (ej: content/drafts/mi-articulo.md)

## Paso 0: Leer el archivo
Leer el archivo completo. Si no existe, reportar el error y parar.

## Paso 1: Auditoría completa

### Rubrica de scoring (100 puntos total)

**Meta Tags (25 puntos)**
- [ ] Title tag: 50-60 chars, keyword al inicio, atractivo — 15 pts
- [ ] Meta description: 140-155 chars, keyword incluida, termina con CTA — 10 pts

**Estructura de contenido (35 puntos)**
- [ ] Un solo H1 con la keyword principal — 10 pts
- [ ] Mínimo 3 H2s con keywords secundarias o LSI — 10 pts
- [ ] Jerarquía de headings correcta (no saltar niveles) — 5 pts
- [ ] Keyword en primeras 100 palabras — 10 pts

**Keywords y densidad (20 puntos)**
- [ ] Keyword density 1-2% — 15 pts (0 pts si <0.5% o >3%)
- [ ] Keywords LSI/semánticas presentes naturalmente — 5 pts

**Enlazado (15 puntos)**
- [ ] 2-4 internal links con anchor text descriptivo — 10 pts
- [ ] 1-3 external links a fuentes autoritativas — 5 pts

**Conversión (5 puntos)**
- [ ] Al menos 1 CTA / [AFFILIATE_LINK] presente — 5 pts

## Paso 2: Calcular score y listar problemas

Calcular el score total. Para cada criterio que falle, listar:
- Qué falla exactamente
- Cómo corregirlo

## Paso 3: Aplicar correcciones

Aplicar TODAS las correcciones identificadas directamente en el archivo:
- Ajustar title si está fuera de rango
- Ajustar meta description si es muy larga/corta o falta keyword
- Añadir keywords secundarias en H2s si faltan
- Añadir/ajustar internal links
- Redistribuir la keyword si la density está mal

**IMPORTANTE**: No reescribir secciones enteras — aplicar correcciones quirúrgicas mínimas.

## Paso 4: Re-auditar y generar reporte

Después de aplicar correcciones:
1. Re-calcular el score
2. Verificar que el score mejoró
3. Crear reporte en `docs/reports/seo-audit-[slug]-YYYY-MM-DD.md`:

```
AUDITORÍA SEO — [archivo]
Fecha: YYYY-MM-DD
Keyword target: [keyword]

Score inicial: XX/100
Score final:   XX/100

Correcciones aplicadas:
- [lista de cambios realizados]

Criterios verificados:
✅/❌ [criterio]: [puntos]/[total] — [nota]

VEREDICTO: APROBADO (≥85) / RECHAZADO (<85) — volver a /write-article
```

5. Si score ≥ 85: "Artículo listo para publicar. Score: XX/100. Ejecutar: /publish content/drafts/[slug].md"
6. Si score < 85: "Score insuficiente (XX/100). Las correcciones no fueron suficientes — revisar manualmente los puntos indicados antes de publicar."
