---
name: compresion
description: Estrategias de compresión para mantener la ventana de contexto limpia. Cuándo, cómo, y qué preservar.
---

# Compresión Estratégica del Contexto

## Cuándo Comprimir

Comprime cuando se cumplan **2 o más** de estas condiciones:

- La sesión tiene más de 10 intercambios (pregunta + respuesta como 1 intercambio)
- El agente empieza a repetir información ya mencionada
- Hay resultados de 3+ webfetch o 5+ websearch en el contexto
- El agente tarda más de lo normal en procesar (señal indirecta de saturación)
- Hay documentos completos (resume.md, crisis-2026.md) cargados y ya procesados

## Jerarquía de Compresión

### Primero: Resultados de herramientas grandes

Estos ocupan más tokens pero tienen baja utilidad futura:

```
Resultados de websearch completos → Resumir: qué queries se hicieron, qué enlaces relevantes contenían
Resultados de webfetch completos → Resumir: qué fuentes se leyeron, qué claims se extrajeron
Outputs de bash → Resumir: qué comando se ejecutó, qué resultado produjo
```

### Segundo: Conversaciones completadas

```
Intercambios enteros (pregunta + respuesta) → Resumen de 3-5 líneas:
- Pregunta original
- Subpreguntas (si aplica)
- Fuentes consultadas (URLs)
- Claims verificados entregados en la respuesta
- Contradicciones reportadas
```

### Tercero: Fragmentos de documentos procesados

```
Secciones de resume.md o crisis-2026.md ya leídas → Confirmar qué información se extrajo de ellas
```

### Nunca comprimir

```
- Últimos 3-5 tool calls (preservan ritmo y estilo)
- Errores y stack traces de herramientas
- Notas activas en todowrite
- La pregunta actual del usuario (hasta que se responda)
```

## Formato del Resumen de Compresión

Cuando invoques `compress`, estructura el summary así:

```markdown
### Investigación: [tema]

**Pregunta original:** [texto]
**Subpreguntas:** [lista]

**Documentos cargados:**
- docs/resume.md → secciones [X, Y, Z]
- docs/crisis-2026.md → secciones [A, B]

**Fuentes consultadas:**
- [URL 1] → [qué contenía / qué se extrajo]
- [URL 2] → [qué contenía / qué se extrajo]

**Claims verificados:**
- [Claim] → [Fuente] → [Confianza]
- [Claim] → [Fuente] → [Confianza]

**Contradicciones detectadas:**
- [Tema]: [Fuente A vs Fuente B] → [resolución o nota]

**Respuesta entregada:** [resumen de 1-2 líneas de lo que se respondió]

**Estado actual:** [en investigación / completado / pendiente de verificar X]
```

## Post-Compresión

Después de comprimir:

1. **Verifica que todowrite** tenga los hallazgos clave capturados
2. **Recarga** si la pregunta actual requiere datos de documentos que se comprimieron
3. **Continúa** — el resumen debe ser suficiente para mantener coherencia

## Anti-patrones

| Anti-patrón | Problema | Solución |
|-------------|----------|----------|
| Comprimir errores | El agente repite el mismo error | Preservar stack traces y errores |
| Comprimir muy temprano | Pérdida de contexto útil | Esperar a 70-80% de capacidad |
| No recargar después de comprimir | El agente pierde acceso a datos clave | Recargar documentos si la pregunta actual lo requiere |
| Summary demasiado breve | El agente no puede retomar la investigación | Incluir claims, fuentes, y contradicciones en el resumen |
