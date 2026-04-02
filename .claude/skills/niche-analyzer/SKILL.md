---
name: niche-analyze
description: Analiza y selecciona el nicho más rentable para SEO de afiliados. Usa cuando necesites elegir o validar un nicho de mercado. Evalúa competencia, volumen de búsqueda, potencial de monetización y tendencias. Guarda reporte en /docs/reports/.
allowed-tools: Read, Write, Bash, Grep, Glob
---

# Niche Analyzer — Selección de Nicho Rentable

## Paso 0: Leer estado actual
Leer `content/state/current-niche.md`. Si ya hay un nicho seleccionado, preguntar al usuario si quiere re-evaluar o confirmar el actual antes de continuar.

## Paso 1: Generar candidatos

Lista 12-15 nichos potenciales considerando estas categorías:
- **Evergreen alta monetización**: salud/fitness, finanzas personales, relaciones, productividad
- **Tech con afiliados**: software SaaS, gadgets, herramientas de IA
- **Hogar y lifestyle**: decoración, mascotas, jardín, cocina
- **Tendencias crecientes**: trabajo remoto, sostenibilidad, bienestar mental

## Paso 2: Scorecard de evaluación

Para cada nicho, evalúa estas 5 dimensiones en escala 1-10:

| Dimensión | Descripción |
|-----------|-------------|
| **Volumen** | ¿Hay demanda real de búsqueda? 1=mínima, 10=masiva |
| **Competencia inversa** | Qué tan fácil es entrar. 1=imposible, 10=muy fácil |
| **Monetización** | ¿Hay programas afiliados con comisión >20%? 1=malo, 10=excelente |
| **Automatizable** | ¿Puede la IA escribir bien sobre esto? 1=muy técnico/personal, 10=ideal |
| **Evergreen** | ¿El contenido sigue siendo válido en 12 meses? 1=muy volátil, 10=permanente |

**Score final = Volumen × Competencia_inversa × Monetización × Automatizable × Evergreen**

## Paso 3: Top 3 y nicho ganador

Ordenar por score. Presentar:
- Tabla completa con todos los nichos y sus scores
- Análisis del Top 3 (pros, contras, riesgos)
- **Nicho GANADOR** con justificación de 2-3 párrafos
- 5 programas de afiliados relevantes (nombre, comisión %, duración cookie)
- 20 keywords semilla iniciales para el nicho ganador

## Paso 4: Guardar resultados

1. Crear reporte completo en `docs/reports/niche-analysis-YYYY-MM-DD.md` con toda la información anterior.

2. Actualizar `content/state/current-niche.md` con:
   - Nicho seleccionado
   - Fecha de selección
   - Score obtenido
   - Justificación resumida
   - Top 3 programas de afiliados

3. Confirmar al usuario: "Nicho seleccionado: [X]. Listo para ejecutar /keyword-research [nicho]"
