---
name: keyword-research
description: Investiga keywords rentables y de baja competencia para el nicho seleccionado. Genera 50+ keywords clasificadas por intención TOFU/MOFU/BOFU y crea el plan de contenido de 30 artículos. Usa cuando necesites encontrar nuevas keywords o expandir el plan de contenido.
allowed-tools: Read, Write, Bash, Grep, Glob
---

# Keyword Research — Encontrar Keywords Ganadoras

## Input
$ARGUMENTS — el nicho a investigar. Si no se proporciona, leer el nicho activo de `content/state/current-niche.md`.

## Paso 0: Leer estado
1. Leer `content/state/current-niche.md` para contexto del nicho.
2. Leer `content/state/keyword-list.md` para no duplicar keywords existentes.

## Paso 1: Generar seed keywords

Para el nicho indicado, generar 50+ variaciones incluyendo:

**Informacionales (TOFU)**
- "qué es [tema]", "cómo funciona [tema]"
- "beneficios de [tema]", "tipos de [tema]"
- "guía completa de [tema]", "todo sobre [tema]"

**Comparativas (MOFU)**
- "[producto A] vs [producto B]"
- "mejor [producto] para [caso de uso]"
- "alternativas a [producto líder]"
- "comparativa de [productos]"

**Transaccionales (BOFU)**
- "comprar [producto]", "precio de [producto]"
- "review de [producto]", "[producto] opiniones"
- "descuento [producto]", "[producto] worth it"
- "mejor [producto] calidad precio"

**Long-tail específicas** (4+ palabras)
- Variaciones por tipo de usuario, presupuesto, caso de uso
- Preguntas completas que la gente hace en Google

## Paso 2: Clasificar y priorizar

Para cada keyword, asignar:
- **Intención**: TOFU / MOFU / BOFU
- **Dificultad estimada**: 1-100 (objetivo: <30 para sitio nuevo)
- **Prioridad**: 1 (BOFU, alta conversión) / 2 (MOFU) / 3 (TOFU, tráfico)

**Orden de creación**: BOFU primero (convierten más dinero), MOFU segundo, TOFU tercero.

## Paso 3: Crear clusters temáticos

Agrupar keywords relacionadas en 4-6 clusters temáticos.
Cada cluster = una sección del sitio con internal linking entre artículos.

Ejemplo para nicho "auriculares":
- Cluster 1: Auriculares para gaming
- Cluster 2: Auriculares inalámbricos
- Cluster 3: Auriculares noise cancelling
- Cluster 4: Auriculares baratos / relación calidad-precio

## Paso 4: Plan de contenido (30 artículos)

Seleccionar las 30 mejores keywords (máx dificultad 30, distribuidas entre los clusters) y ordenarlas por prioridad de creación.

## Paso 5: Guardar resultados

1. Actualizar `content/state/keyword-list.md` con la tabla completa:
   `| Keyword | Intención | Dificultad | Prioridad | Status | Slug |`
   Todas las nuevas keywords con status `pending`.

2. Crear reporte en `docs/reports/keywords-YYYY-MM-DD.md` con:
   - Tabla completa de keywords
   - Clusters temáticos con descripción
   - Plan de internal linking entre clusters
   - Orden de publicación recomendado (30 artículos)

3. Confirmar: "Plan de contenido listo. [X] keywords añadidas. Primera keyword recomendada: [keyword]. Ejecutar: /write-article [keyword]"
