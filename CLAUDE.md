# SEO Loop System — Sistema Autónomo de Generación de Ingresos SEO

## Qué es este proyecto
Un sistema autónomo que investiga nichos rentables, genera contenido SEO
optimizado, lo publica, mide resultados, y se automejora continuamente.
El objetivo es generar tráfico orgánico que se monetice con afiliados y ads.

## Pipeline de trabajo
```
/niche-analyze → /keyword-research [nicho] → /write-article [keyword]
→ /seo-optimize [archivo] → /publish [archivo] → /analyze-performance
→ /self-improve → /social-repurpose [archivo]
```

## Archivos de estado del pipeline
Lee SIEMPRE estos archivos antes de empezar cualquier paso del pipeline:
- `content/state/current-niche.md` — nicho activo y justificación
- `content/state/keyword-list.md` — lista maestra con columna `status` (pending/in-progress/published)

Actualiza estos archivos al final de cada skill que los modifique.

## Convenciones de directorios
- `content/drafts/` — artículos en borrador (NO se commitean a git)
- `content/published/` — artículos publicados (git tracked)
- `content/social/` — posts sociales generados a partir de artículos
- `docs/reports/` — scorecards de nicho, reportes de performance, auditorías SEO
- `docs/evals/` — suites de tests binarios para cada skill
- `scripts/analytics-data/` — CSVs exportados manualmente de Google Search Console
- `.claude/skills/` — los 8 slash commands del sistema
- `.claude/agents/` — subagentes especializados
- `.claude/rules/` — reglas siempre activas

## Formato de archivos de contenido
Todos los artículos en `content/` usan frontmatter YAML:
```yaml
---
title: "Título del artículo (máx 60 chars)"
description: "Meta description (140-155 chars, incluye keyword)"
keyword: "keyword principal"
status: draft | published
slug: "url-del-articulo"
published_date: ""
author: "SEO Loop System"
category: ""
---
```

## Estándares SEO (no negociables)
- Mínimo 1500 palabras, máximo 3000
- Title tag: 50-60 chars con keyword al inicio
- Meta description: 140-155 chars con keyword y CTA
- Un solo H1 con la keyword principal
- Mínimo 3 H2s con keywords secundarias
- Keyword density: 1-2% (sin keyword stuffing)
- 2-4 internal links a artículos relacionados
- 1-3 external links a fuentes autoritativas
- Score SEO mínimo para publicar: 85/100

## Convenciones git
- Solo `/publish` crea commits. Los drafts NUNCA se commitean.
- Formato de commit: `publish: {slug} — {keyword principal}`
- Solo commitear: `content/published/{slug}.md` + `sitemap.xml`
- NUNCA `git add -A` ni `git add .`

## Subagentes disponibles
- `researcher` — investigación de nichos, keywords, análisis competitivo
- `writer` — redacción de artículos SEO (1500-3000 palabras)
- `auditor` — scoring de calidad SEO (0-100), no edita archivos

## Slash commands disponibles
| Comando | Descripción |
|---------|-------------|
| `/niche-analyze` | Evalúa 10-15 nichos y selecciona el más rentable |
| `/keyword-research [nicho]` | Genera 50+ keywords clasificadas por intención |
| `/write-article [keyword]` | Escribe artículo SEO optimizado (draft) |
| `/seo-optimize [archivo]` | Audita y optimiza SEO on-page, score 0-100 |
| `/publish [archivo]` | Publica draft → published, git commit, sitemap |
| `/analyze-performance` | Analiza CSVs de GSC, genera plan de acción |
| `/self-improve` | Ejecuta evals contra skills, reescribe las que fallan |
| `/social-repurpose [archivo]` | Genera posts Twitter/LinkedIn del artículo |

## Reglas críticas
1. NUNCA publicar sin pasar score SEO ≥ 85
2. NUNCA inventar datos, estadísticas o métricas
3. NUNCA auto-invocar `/publish` ni `/social-repurpose` — solo el usuario
4. NUNCA modificar archivos en `docs/evals/` excepto desde `/self-improve`
5. NUNCA reescribir `self-improver/SKILL.md` desde el self-improver
6. Hacer backup de skills antes de reescribirlas en `/self-improve`
7. Si no hay CSVs en `scripts/analytics-data/`, avisar al usuario y parar
