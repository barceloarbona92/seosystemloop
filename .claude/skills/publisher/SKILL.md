---
name: publish
description: Publica un artículo del borrador al sitio web. Mueve el archivo de drafts a published, actualiza el sitemap, y hace commit git. Solo publica si el score SEO es ≥85. Usar solo manualmente — nunca invocar de forma automática.
disable-model-invocation: true
allowed-tools: Read, Write, Bash, Grep, Glob
---

# Publisher — Publicación de Contenido

## Input
$ARGUMENTS — ruta al archivo en content/drafts/ (ej: content/drafts/mi-articulo.md)

## Paso 0: Verificaciones previas

1. Verificar que el archivo existe en `content/drafts/`.
2. Buscar el reporte de auditoría correspondiente en `docs/reports/seo-audit-[slug]-*.md`.
3. Si no existe reporte de auditoría, PARAR y avisar: "Ejecuta primero /seo-optimize [archivo] antes de publicar."
4. Leer el reporte y verificar que el score final es ≥ 85. Si es <85, PARAR: "Score insuficiente (XX/100). No se puede publicar."

## Paso 1: Preparar el archivo para publicación

1. Leer el archivo del draft.
2. Actualizar el frontmatter:
   - `status: draft` → `status: published`
   - `published_date: ""` → `published_date: "YYYY-MM-DD"` (fecha de hoy)
3. Reemplazar todos los `[AFFILIATE_LINK: nombre]` por placeholders descriptivos: `<!-- TODO: insertar enlace de afiliado para [nombre] -->` si aún no tienen URLs reales.

## Paso 2: Mover el archivo

```bash
mv "content/drafts/[slug].md" "content/published/[slug].md"
```

## Paso 3: Actualizar sitemap.xml

Añadir la nueva URL en `sitemap.xml` antes de `</urlset>`:
```xml
  <url>
    <loc>https://[tu-dominio]/[slug]</loc>
    <lastmod>YYYY-MM-DD</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
```
Nota: reemplazar `[tu-dominio]` con el dominio real del sitio si está configurado.

## Paso 4: Actualizar keyword-list.md

En `content/state/keyword-list.md`, actualizar la fila correspondiente:
- Status: `in-progress` → `published`
- Slug: añadir el slug del artículo

## Paso 5: Git commit

```bash
git add "content/published/[slug].md" sitemap.xml
git commit -m "publish: [slug] — [keyword principal]"
```

## Paso 6: Confirmar

Mostrar resumen:
```
✅ PUBLICADO: [slug]
   Keyword: [keyword]
   Score SEO: XX/100
   Fecha: YYYY-MM-DD
   Archivo: content/published/[slug].md

Próximos pasos:
- Deploy en Vercel: push a main o ejecutar vercel deploy
- Redes sociales: /social-repurpose content/published/[slug].md
- Siguiente artículo: /write-article (próxima keyword pendiente)
```
