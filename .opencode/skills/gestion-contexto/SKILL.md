---
name: gestion-contexto
description: >-
  Gestión activa de la ventana de contexto durante sesiones de investigación sobre Cuba.
  Úsala cuando la sesión se alarga, necesitas cargar documentos progresivamente, o debes decidir qué comprimir.
  Implementa progressive disclosure, JIT loading de referencias, compress estratégico y toma de notas con todowrite.
metadata:
  patron: context-engineering
  tecnicas: progressive-disclosure, compaction, agentic-memory
---

# Gestión Activa de Contexto Documental

Mantén la ventana de contexto limpia y enfocada durante sesiones largas de investigación. El objetivo es tener siempre la información correcta disponible sin saturar el contexto con datos irrelevantes.

## Cuándo usar esta skill

- La sesión de investigación supera varias rondas de preguntas y respuestas
- Necesitas cargar documentos grandes (resume.md, crisis-2026.md) sin saturar el contexto
- El contexto se está acercando al límite y debes comprimir
- Quieres mantener un registro estructurado de hallazgos entre turnos
- El agente detecta que la calidad de las respuestas está decayendo por saturación de contexto

## Principios

1. **Carga lo que necesitas, cuando lo necesitas** — No cargues todos los documentos al inicio
2. **Comprime lo que ya serviste** — Una vez que una respuesta se entregó, resume la investigación subyacente
3. **Externaliza la memoria** — Usa `todowrite` como almacenamiento externo de hallazgos
4. **Preserva señales de error** — No comprimas errores o fallos de herramientas; ayudan a evitar repetirlos
5. **Mantén el ritmo** — Conserva los tool calls recientes en bruto para mantener el estilo de ejecución

---

## Técnica 1: Carga Progresiva de Documentos

No cargues todos los documentos al inicio de una sesión. Carga según la demanda:

| Contexto | Cuándo cargar | Qué cargar |
|----------|---------------|------------|
| Pregunta general sobre Cuba | Inmediato | `docs/resume.md` (índice + secciones relevantes) |
| Crisis post-Maduro (2026) | Solo si la pregunta menciona 2026 o Maduro | `docs/crisis-2026.md` |
| Economía o indicadores | Cuando la pregunta pida datos económicos | Secciones 2 y 9 de resume.md |
| Historia | Cuando la pregunta sea histórica | Secciones 4-8 de resume.md |
| Derechos humanos | Cuando la pregunta involucre libertad de prensa, presos, etc. | Secciones relevantes + websearch |

**Cómo cargar parcialmente:**
```markdown
Usa `read` con parámetros `offset` y `limit` para cargar solo las secciones que necesitas:
read(path="docs/resume.md", offset=1, limit=50)  # Solo ficha básica e indicadores
```

Consulta `references/carga-progresiva.md` para la tabla completa de carga por tema.

---

## Técnica 2: Compresión Estratégica

Usa `compress` cuando el contexto se acerque al 70-80% de su capacidad. Señales de que debes comprimir:

- Las respuestas del agente se vuelven menos precisas
- El agente empieza a repetir información
- La sesión tiene más de 10-15 intercambios
- Hay múltiples resultados de herramientas grandes en el contexto

### Qué comprimir primero

| Prioridad | Qué comprimir | Por qué |
|-----------|---------------|---------|
| 1 (primero) | Resultados de herramientas grandes (webfetch, websearch) | Ocupan más tokens pero ya se usaron |
| 2 | Conversaciones completadas (pregunta → respuesta) | Ya se sirvieron; el resumen basta |
| 3 | Fragmentos de documentos ya procesados | El agente ya extrajo lo necesario |
| 4 | Errores y stack traces | **No comprimir** — preservar para depuración |
| 5 | Tool calls recientes (últimos 3-5) | **No comprimir** — mantener ritmo |

### Formato de compresión

Cuando crees un resumen para `compress`, incluye:

```json
{
  "topic": "Investigación: [tema]",
  "content": [
    {
      "startId": "...",
      "endId": "...",
      "summary": "Resumen técnico que preserva: pregunta original, subpreguntas, fuentes consultadas (URLs), claims verificados con nivel de confianza, contradicciones encontradas, y respuesta entregada."
    }
  ]
}
```

El resumen debe ser suficientemente detallado para que el agente pueda retomar la investigación sin perder contexto.

---

## Técnica 3: Toma de Notas con todowrite

Usa `todowrite` como memoria externa durante la sesión. Esto persiste información clave fuera del contexto y permite retomarla tras una compresión.

### Estructura de notas por sesión

```
Hallazgos confirmados:
- [Claim] — [Fuente] — [Confianza: alta/media/baja]
- [Claim] — [Fuente] — [Confianza: alta/media/baja]

Fuentes pendientes de verificar:
- [URL] — [qué contiene]
- [URL] — [qué contiene]

Contradicciones detectadas:
- [Tema]: [Fuente A vs Fuente B]

Documentos cargados:
- [path] — [secciones leídas]
```

### Cuándo actualizar notas

- Después de cada fase de extracción (Fase 5 del pipeline)
- Antes de comprimir (para que el resumen sea fiel)
- Cuando encuentres una contradicción
- Cuando cambies de subpregunta

---

## Estrategia General por Duración de Sesión

### Sesión corta (1-3 preguntas)
1. Carga solo el documento necesario
2. No necesita compress
3. Una nota rápida en todowrite opcional

### Sesión media (4-8 preguntas)
1. Carga progresiva por pregunta
2. Comprime después de cada 3 respuestas completadas
3. Mantén todowrite actualizado con hallazgos clave

### Sesión larga (8+ preguntas)
1. Carga progresiva estricta — solo lo necesario para la pregunta actual
2. Comprime cada 3-4 intercambios
3. todowrite es obligatorio como memoria externa
4. Antes de comprimir, vierte hallazgos a todowrite

## Referencias

| Referencia | Contenido |
|------------|-----------|
| references/carga-progresiva.md | Tabla detallada de carga por tema y estrategia de lectura parcial |
| references/compresion.md | Cuándo y cómo comprimir, formatos de resumen, qué preservar |
| references/toma-notas.md | Estructuras de notas, workflow de actualización, ejemplos |

## Integración con otras skills

- **investigacion-cuba** — Esta skill proporciona el pipeline; gestion-contexto asegura que el contexto no se sature durante la ejecución del pipeline
- **sistema-fuentes** — Las evaluaciones de fuentes pueden externalizarse a todowrite mediante esta skill
