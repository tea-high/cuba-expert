---
name: sintesis-informe
description: Estructuras de respuesta, formato de citas, plantillas por tipo de pregunta y ejemplos.
---

# Síntesis de Respuesta

## Estructura Universal

```
[Respuesta directa — 1-2 oraciones que responden la pregunta central]
[Contexto — 2-4 oraciones que sitúan la respuesta]

## Hallazgos clave
- [Hallazgo 1 con cita] `[Fuente: X — año]`
- [Hallazgo 2 con cita] `[Fuente: Y — año]`

[Opcional] ## Contradicciones
[Opcional] ## Limitaciones
[Opcional] ## Contexto adicional

## Fuentes consultadas
```

## Plantillas por Tipo de Pregunta

### Pregunta factual ("¿Cuál es el PIB de Cuba?")

```markdown
El PIB nominal de Cuba fue de [valor] en [año] [Fuente: X — año].

Para contexto, el PIB per cápita fue de [valor] [Fuente: Y — año].

## Fuentes consultadas
1. Banco Mundial — [URL]
2. CIA Factbook — [URL]
```

### Pregunta analítica ("¿Por qué cayó la economía cubana?")

```markdown
[Respuesta directa]

[Párrafo de contexto con los factores principales]

## Causas principales
1. [Causa con datos] `[Fuente]`
2. [Causa con datos] `[Fuente]`

## Evidencia económica
- [Indicador]: [valor] [año] `[Fuente]`

## Fuentes
```

### Pregunta comparativa ("¿Cómo se compara Cuba con..."?)

```markdown
[Comparación directa]

| Indicador | Cuba | [País 2] | [País 3] |
|-----------|------|----------|----------|
| [Indicador 1] | [valor] | [valor] | [valor] |

## Notas metodológicas
[Si las fuentes usan metodologías diferentes, documéntalo]

## Fuentes
```

### Pregunta sobre derechos humanos

```markdown
[Respuesta directa con fuentes de derechos humanos]

## Hallazgos
- [Claim con cita de HRW/RSF/Amnistía]

## Versión oficial vs. reportes independientes
[Si aplica, contrasta ambas]

## Fuentes
```

## Reglas de Formato de Citas

### En línea (dentro del texto)
```
texto [Fuente: Nombre — año]
```

### Al final (lista de fuentes)
```
1. Nombre de la organización. "Título del artículo/reporte". URL. Fecha de consulta: DD/MM/2026.
```

### Para datos del gobierno cubano (etiquetar siempre)
```
según cifras oficiales del gobierno cubano [Fuente: ONEI — año, no verificado independientemente]
```

## Lista de Verificación Pre-entrega

- [ ] Cada claim factual tiene una cita
- [ ] Todas las citas corresponden a fuentes leídas
- [ ] No hay claims sin respaldo en notas extraídas
- [ ] Las contradicciones están documentadas
- [ ] Las fuentes del gobierno cubano están etiquetadas
- [ ] Los datos cuantitativos incluyen año
- [ ] No se usaron fuentes bloqueadas (Granma, Cubadebate, etc.)
- [ ] La respuesta responde directamente la pregunta original
