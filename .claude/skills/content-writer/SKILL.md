---
name: write-article
description: Escribe un artículo SEO optimizado, original y de alta calidad (1500-3000 palabras). Usa cuando tengas una keyword target y necesites crear contenido para el blog. Guarda en /content/drafts/.
allowed-tools: Read, Write, Bash, Grep, Glob
---

# Content Writer — Redacción SEO Profesional

## Input
$ARGUMENTS — la keyword principal del artículo. Si no se proporciona, seleccionar automáticamente la primera keyword con status `pending` y prioridad más alta de `content/state/keyword-list.md`.

## Paso 0: Research previo
1. Leer `content/state/current-niche.md` — contexto del nicho y afiliados.
2. Leer `content/state/keyword-list.md` — keywords relacionadas para internal links.
3. Leer artículos ya publicados en `content/published/` para contexto de internal linking.
4. Actualizar el status de la keyword seleccionada a `in-progress` en keyword-list.md.

## Paso 1: Construir el outline

Antes de escribir, definir:
- **H1**: La keyword principal (máx 60 chars, atractivo para el usuario)
- **H2s** (mínimo 3, máximo 6): Cubrir los subtemas principales, incluir keywords secundarias
- **CTA target**: ¿A qué producto/servicio de afiliado apunta el artículo?
- **Internal links**: ¿A qué artículos existentes puedo enlazar?

## Paso 2: Escribir el artículo

### Frontmatter (OBLIGATORIO)
```yaml
---
title: "[Título SEO optimizado, 50-60 chars, keyword al inicio]"
description: "[Meta description 140-155 chars, keyword + beneficio + CTA]"
keyword: "[keyword principal]"
status: draft
slug: "[url-slug-con-keyword]"
published_date: ""
author: "SEO Loop System"
category: "[categoría del nicho]"
---
```

### Estructura del artículo

**Intro** (150-200 palabras)
- Primera frase: hook con el problema o promesa
- Incluir keyword en las primeras 100 palabras
- Explicar qué va a aprender el lector
- Brevísima credibilidad

**Cuerpo** (1000-2200 palabras según H2s)
- Cada H2 = sección completa con 200-400 palabras
- Párrafos cortos (máx 3-4 líneas)
- Incluir listas y bullets donde mejore la legibilidad
- Datos y estadísticas de fuentes reales (indicar fuente)
- Insertar `[AFFILIATE_LINK: nombre del producto]` donde corresponda
- Incluir internal links con anchor text descriptivo

**Conclusión** (150-200 palabras)
- Resumir los puntos clave
- Mencionar la keyword principal una vez más
- CTA claro hacia el producto afiliado principal

## Paso 3: Auto-evaluación (OBLIGATORIA antes de guardar)

Verificar CADA punto. Si falla alguno, corregirlo antes de guardar:

- [ ] Keyword en H1, intro (primeras 100 palabras), y al menos 2 H2s
- [ ] Meta description: 140-155 chars, incluye keyword, incluye CTA
- [ ] Longitud: entre 1500 y 3000 palabras
- [ ] Mínimo 3 H2s
- [ ] Al menos 1 `[AFFILIATE_LINK]` con CTA
- [ ] 2-4 internal links a artículos relacionados (si existen)
- [ ] Sin frases genéricas ("en el mundo actual", "como todos sabemos", etc.)
- [ ] Sin datos inventados
- [ ] Keyword density 1-2% (contar ocurrencias / total palabras × 100)

## Paso 4: Guardar y actualizar estado

1. Guardar como `content/drafts/[slug].md`
2. Confirmar al usuario: "Artículo guardado en content/drafts/[slug].md. Próximo paso: /seo-optimize content/drafts/[slug].md"
