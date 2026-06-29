---
name: pipeline
description: Diagrama detallado de las 8 fases del pipeline de investigación con reglas de transición y condiciones de parada.
---

# Pipeline de Investigación: Reglas de Transición

## Diagrama de Flujo

```
Pregunta del usuario
       │
       ▼
┌──────────────────┐
│ 1. Descomposición │  ← Divide en subpreguntas MECE
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  2. Búsqueda     │  ← Websearch por subpregunta
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ 3. Policy Check  │  ← Filtra fuentes por credibilidad
└──────┬───────────┘
       │
       ├── ¿Alguna fuente pasó? ── No ──► Registrar "sin fuentes" → ir a Fase 7
       │ Sí
       ▼
┌────────────────────────────────┐
│ 3.5 Structural Sanity Check    │  ← Verifica que el análisis no atribuya poder
│       (Cuba)                   │    a Díaz-Canel, omite GAESA, o ignore a Raúl Castro
└──────┬─────────────────────────┘
       │
       ├── ¿Check estructural pasó? ── No ──► Revisar contra AGENTS.md → corregir
       │ Sí
       ▼
┌──────────────────┐
│ 4. Lectura       │  ← Webfetch + extracción
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ 5. Extracción    │  ← Notas con procedencia
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ 6. Verificación  │  ← Cruce independiente
└──────┬───────────┘
       │
       ├── ¿Cobertura suficiente? ── No ──► Volver a Fase 2 (reformular)
       │ Sí
       ▼
┌──────────────────┐
│ 7. Síntesis      │  ← Respuesta solo desde notas
└──────────────────┘
```

## Reglas de Transición

### De Fase 2 → Fase 3
- Después de 3 queries por subpregunta sin resultados útiles, pasa a Fase 3 con lo que tengas
- No hagas más de 3 iteraciones de búsqueda por subpregunta

### De Fase 3 → Fase 4
- Si al menos 1 fuente por subpregunta pasa el policy check, procede a lectura
- Si ninguna fuente pasa, registra "sin fuentes verificables" y salta a Fase 7

### De Fase 4 → Fase 5
- Extrae notas de cada fuente inmediatamente después de leerla
- No acumules fuentes sin extraer — la extracción en caliente preserva precisión

### De Fase 6 → Fase 2 (loop-back)
- Si la verificación revela cobertura insuficiente (menos de 2 fuentes por claim), vuelve a Fase 2 con queries reformuladas
- Máximo 1 loop-back por sesión de investigación

### De Fase 6 → Fase 7
- Cuando cada subpregunta tenga al menos 1 claim verificado, procede a síntesis
- Si hay contradicciones sin resolver, documéntalas en la respuesta

## Condiciones de Parada

- **Por cobertura:** todas las subpreguntas tienen al menos 1 hecho verificado
- **Por límite:** se alcanzó el máximo de queries/lecturas sin nueva información (estancamiento)
- **Por agotamiento:** después del loop-back, no se encontraron nuevas fuentes

En los casos de parada por límite o agotamiento, la respuesta debe indicar las limitaciones de la investigación.
