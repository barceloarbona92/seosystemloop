---
name: social-repurpose
description: Convierte artículos publicados en posts para redes sociales. Genera un thread de Twitter/X (3 tweets), un post de LinkedIn, y variantes adicionales. Usar después de publicar un artículo. Solo el usuario puede invocar este comando.
disable-model-invocation: true
allowed-tools: Read, Write, Bash, Grep
---

# Social Repurposer — De Artículo a Posts Sociales

## Input
$ARGUMENTS — ruta al artículo publicado (ej: content/published/mi-articulo.md)

## Paso 0: Leer el artículo

Leer el archivo completo. Si no existe o está en drafts en lugar de published, avisar y parar.
Extraer: título, keyword, puntos clave de cada H2, CTA principal, slug.

## Paso 1: Twitter/X — 3 posts

### Post 1: Hook + insight principal
- Primera frase gancho que genera curiosidad o da un valor inmediato
- Máximo 240 chars (dejar espacio para link)
- No mencionar el artículo explícitamente — el valor está en el tweet

### Post 2: Thread de 5-7 tweets
- Tweet 1: Promesa ("X cosas que nadie te dice sobre [tema]:")
- Tweets 2-6: Un punto clave por tweet (máximo 240 chars cada uno)
- Tweet 7: CTA al artículo con link

Formato del thread:
```
1/ [Promesa potente]

2/ [Punto clave 1 — con contexto concreto]

3/ [Punto clave 2]

...

X/ Para todos los detalles 👇
[título del artículo]
[link: tu-dominio/slug]
```

### Post 3: Quote card
- Una frase memorable del artículo (máximo 200 chars)
- Seguido de: "— De mi artículo sobre [tema]" + link

## Paso 2: LinkedIn — 1 post

Estructura:
- **Línea 1** (hook): Frase que para el scroll. Pregunta, dato sorprendente, o afirmación polémica.
- **Espacio visual** (línea en blanco)
- **Cuerpo** (3-5 puntos clave con emojis como bullets)
- **Línea final**: CTA directo al artículo
- **Hashtags** (3-5 relevantes al nicho, en línea separada)

Longitud total: máximo 1300 caracteres (límite de LinkedIn).

## Paso 3: Variante para Instagram (opcional)
Si el nicho es visual (hogar, fitness, lifestyle):
- Caption de 150-200 palabras
- 5-10 hashtags en primer comentario

## Paso 4: Guardar

Crear archivo `content/social/[slug]-social.md` con todos los posts generados.

Formato del archivo:
```markdown
# Social Posts — [título del artículo]
Generado: YYYY-MM-DD
Artículo: content/published/[slug].md

---

## Twitter — Post 1 (Hook)
[contenido]

---

## Twitter — Post 2 (Thread)
[contenido tweet por tweet]

---

## Twitter — Post 3 (Quote)
[contenido]

---

## LinkedIn
[contenido]

---
```

## Paso 5: Confirmar

"Posts sociales generados en content/social/[slug]-social.md.
- 3 posts de Twitter/X listos para publicar
- 1 post de LinkedIn listo para publicar
Recuerda añadir los links reales antes de publicar."
