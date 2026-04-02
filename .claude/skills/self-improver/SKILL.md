---
name: self-improve
description: Ejecuta evals contra todas las skills, detecta las que fallan, y reescribe las instrucciones de las skills con bajo pass rate. Sistema de auto-mejora autónomo. NUNCA reescribe su propio SKILL.md. Siempre hace backup antes de reescribir.
allowed-tools: Read, Write, Edit, Bash, Grep, Glob
---

# Self-Improver — Sistema de Auto-Mejora Autónoma

## Filosofía
Las skills mejoran cuando sus instrucciones son evaluadas contra criterios binarios concretos.
Este proceso evalúa las INSTRUCCIONES de cada skill (no outputs reales), detecta ambigüedades
o gaps que causarían fallos, y reescribe las secciones problemáticas.

**REGLA CRÍTICA**: NUNCA reescribir `self-improver/SKILL.md` (este archivo). Solo el usuario puede modificarlo.

## Fase 1: Inventario de skills y evals

1. Listar todos los SKILL.md en `.claude/skills/*/SKILL.md`
2. Listar todos los archivos en `docs/evals/`
3. Para cada skill, verificar si tiene un archivo de evals correspondiente
4. Si una skill no tiene evals, registrarla como "sin cobertura" en el reporte

## Fase 2: Ejecutar evals

Para cada skill que tiene archivo de evals:

### Metodología de evaluación

**Importante**: La evaluación es META — analiza si las instrucciones de la skill PRODUCIRÍAN el comportamiento esperado, no ejecuta la skill en producción.

Para cada assertion del archivo de evals:
1. Leer la assertion completa (Input + Assertion)
2. Leer las instrucciones de la skill correspondiente
3. Determinar si las instrucciones cubren ese caso de forma clara y completa
4. Resultado: **PASS** (instrucciones claras y correctas) o **FAIL** (instrucciones ambiguas, contradictorias, o ausentes para ese caso)

### Criterios de FAIL

Una assertion falla si las instrucciones de la skill:
- No cubren el caso descrito en la assertion
- Son ambiguas sobre cómo manejar ese caso
- Contradicen lo que la assertion espera
- Tienen un gap que causaría que el output no cumpla la assertion

## Fase 3: Calcular pass rates y priorizar

Para cada skill:
- Calcular % de assertions que pasan
- **Pass rate <80%** → skill candidata a mejora (prioridad alta)
- **Pass rate 80-90%** → mejora opcional (prioridad baja)
- **Pass rate >90%** → skill en buen estado

Ordenar por pass rate ascendente (peor primero).

## Fase 4: Mejorar skills con pass rate <80%

Para cada skill candidata a mejora (NO auto-improver):

### Paso A: Análisis de fallos
Para cada assertion que falló:
- Identificar QUÉ sección específica de la skill causó el fallo
- Describir exactamente qué instrucción falta o está mal formulada

### Paso B: Backup
```bash
cp ".claude/skills/[skill-name]/SKILL.md" ".claude/skills/[skill-name]/SKILL.md.bak-YYYY-MM-DD"
```

### Paso C: Reescribir la sección problemática
- Modificar SOLO la sección que causó el fallo
- No reescribir secciones que ya funcionan
- La modificación debe hacer que la assertion pase sin romper otras

### Paso D: Verificar la mejora
Re-evaluar la skill completa después del cambio:
- Las assertions que fallaban ahora deben pasar
- Las assertions que pasaban siguen pasando
- Si el cambio rompió una assertion que pasaba → revertir desde backup

## Fase 5: Documentar

Crear reporte en `docs/reports/self-improvement-YYYY-MM-DD.md`:

```
# Reporte de Auto-Mejora — YYYY-MM-DD

## Resumen
- Skills evaluadas: X
- Skills sin cobertura de evals: [lista]
- Skills modificadas: X
- Skills en buen estado (>90%): [lista]

## Resultados por skill

### [skill-name]
Pass rate inicial: XX%
Assertions fallidas: [lista]
Cambios realizados: [descripción específica]
Pass rate final: XX%

## Skills sin evals (recomendación)
[lista de skills sin cobertura con sugerencia de assertions a crear]

## Lecciones aprendidas
[observaciones sobre patrones de fallos encontrados]
```
