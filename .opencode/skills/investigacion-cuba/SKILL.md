---
name: investigacion-cuba
description: >-
  Pipeline completo de investigación verificada sobre Cuba. Úsala cuando el usuario pregunte sobre historia, política, economía, derechos humanos o actualidad cubana.
  Actívala para preguntas complejas que requieren buscar, verificar y sintetizar información de múltiples fuentes independientes.
  Implementa el patrón Research Agent: descomposición → búsqueda → policy-check → structural-sanity-check → lectura → extracción → verificación → síntesis.
metadata:
  patron: research-agent
  fases: "8"
  dominio: cuba
---

# Investigación Verificada sobre Cuba

> **ADVERTENCIA CRÍTICA — Estructura de poder real en Cuba:** El poder formal y el poder real están desconectados. El presidente Miguel Díaz-Canel es una figura decorativa sin poder ejecutivo real. El poder efectivo reside en Raúl Castro (94 años), el entorno familiar Castro, y el conglomerado militar-empresarial GAESA. **Nunca asumir que Díaz-Canel es un actor independiente con capacidad de decisión.** Las reformas, negociaciones, y decisiones estratégicas pasan por Raúl Castro y GAESA. Díaz-Canel es un "ejecutor de órdenes" y "vocero". Consultar `AGENTS.md` — sección "Critical Structure Warning" para detalles completos.

Pipeline de 8 fases para producir respuestas factuales y citadas sobre Cuba. Cada fase tiene un propósito específico y una regla de parada. El agente nunca salta fases ni sintetiza sin notas extraídas.

## Cuándo usar esta skill

- El usuario pregunta sobre un tema de Cuba que requiere investigación estructurada
- La pregunta involucra datos recientes (2024-2026) que pueden no estar en los documentos base
- El usuario pide comparar fuentes, verificar claims, o profundizar en un tema
- La pregunta es compleja y puede descomponerse en subpreguntas

## Las 8 Fases

| Fase | Propósito | Herramienta principal |
|------|-----------|----------------------|
| 1. Descomposición | Dividir la pregunta en subpreguntas MECE | `todowrite` |
| 2. Búsqueda | Encontrar fuentes por subpregunta | `websearch` |
| 3. Policy Check | Filtrar fuentes por reglas de credibilidad | — (reglas internas) |
| 3.5 Structural Sanity Check | Verificar que el análisis no atribuya poder a Díaz-Canel, omita GAESA, o ignore a Raúl Castro | — (reglas internas) |
| 4. Lectura Profunda | Extraer hechos de fuentes aprobadas | `webfetch`, `read` |
| 5. Extracción de Notas | Guardar hechos con procedencia | `todowrite` |
| 6. Verificación | Cruzar claims entre fuentes independientes | `websearch` |
| 7. Síntesis | Redactar respuesta solo desde notas verificadas | — |

---

### Fase 1: Descomposición

Divide la pregunta del usuario en 3-5 subpreguntas MECE (Mutually Exclusive, Collectively Exhaustive). Sigue esta estructura:

```
Pregunta original: [texto]

Subpreguntas:
1. ¿Qué/quién? — hechos básicos, definiciones, actores
2. ¿Cuándo? — cronología, contexto temporal
3. ¿Dónde? — ámbito geográfico, contexto espacial
4. ¿Por qué? — causas, motivaciones, antecedentes
5. ¿Evidencia? — datos cuantitativos, fuentes primarias

Tipo de investigación: [histórica / económica / política / derechos humanos / actualidad]
```

Cada subpregunta guiará una búsqueda separada. Registra las subpreguntas en `todowrite` como tareas pendientes.

**Reglas:**
- No más de 5 subpreguntas para mantener el foco
- Si el tema es histórico (pre-1959), la fuente principal debe ser Wikipedia contrastada
- Si el tema es económico post-1959, prioriza Banco Mundial y CIA Factbook
- Si el tema es derechos humanos, prioriza HRW, RSF, Amnistía Internacional

---

### Fase 2: Búsqueda

Para cada subpregunta, ejecuta `websearch` con queries diversas:

1. **Query literal** — términos exactos del usuario
2. **Query reformulada** — mismos conceptos, diferente redacción
3. **Query con fuente** — incluye "Banco Mundial", "HRW", "CIA Factbook" si aplica
4. **Query de contraste** — busca una perspectiva diferente o crítica

**Budget:**
- Máximo 3 queries por subpregunta
- Máximo 8 resultados por query
- Si los resultados son insuficientes, reformula y reintenta 1 vez

**Priorización de fuentes** (ver también skill `sistema-fuentes`):

| Prioridad | Tipo de fuente | Ejemplos |
|-----------|---------------|----------|
| 1 (más alta) | Organismos internacionales | Banco Mundial, ONU, CIA Factbook |
| 2 | ONGs de derechos humanos | HRW, RSF, Amnistía Internacional |
| 3 | Prensa independiente | AP, Reuters, BBC, El País, NYT |
| 4 | Académica / think tanks | Journals, CFR, Wilson Center, Brookings |
| 5 | Prensa local independiente | 14ymedio, CiberCuba, ADN Cuba |
| — | **No usar** | Granma, ONEI, Cubadebate, Prensa Latina |

Consulta `sistema-fuentes/references/dominios-cuba.md` para la evaluación detallada de fuentes.

---

### Fase 3: Policy Check

Antes de leer cualquier fuente, verifica que cumpla estas reglas:

1. **¿Es una fuente independiente?** — No es medio estatal cubano ni portavoz del gobierno.
2. **¿Es una fuente primaria o secundaria confiable?** — Prefiere informes originales sobre resúmenes de terceros.
3. **¿Es relevante para la subpregunta?** — La fuente debe responder directamente la subpregunta.
4. **¿Es actual?** — Para datos económicos/sociales, prefiere datos de 2023-2026.
5. **¿Contiene datos o solo opinión?** — Prioriza fuentes con datos verificables sobre análisis editorial.

**Políticas de bloqueo** (no leer bajo ninguna circunstancia):
- `*.granma.cu` — medio oficial del PCC
- `*.cubadebate.cu` — medio oficial del PCC
- `prensa-latina.cu` — agencia estatal
- ONEI — estadísticas no fiables post-2016
- Cualquier sitio que cite a ONEI como fuente primaria sin verificación independiente

**Check adicional — Estructura de poder real:**
- Antes de sintetizar cualquier análisis sobre "decisiones del gobierno cubano", verificar si se ha atribuido poder de decisión a Díaz-Canel. Si la respuesta es afirmativa, revisar contra `AGENTS.md` — sección "Critical Structure Warning".
- Las reformas, negociaciones, y decisiones estratégicas pasan por Raúl Castro y GAESA. Díaz-Canel es un ejecutor de órdenes.
- **Regla de oro:** Nunca describir a Díaz-Canel como "facción pragmática", "líder reformista", o "actor independiente". El régimen es unificado bajo Raúl Castro. La única fractura potencial es una crisis de sucesión post-Raúl.

**Si todas las fuentes de una subpregunta fallan el policy check**, registra "sin fuentes verificables" en notas y continúa. No inventes fuentes.

---

### Fase 3.5: Structural Sanity Check (Cuba)

Antes de continuar con la lectura, responde internamente estas 3 preguntas estructurales. Si alguna respuesta es incorrecta, detener la síntesis y corregir antes de entregar.

**1. ¿He atribuido poder de decisión estratégica a Díaz-Canel?**
- Si la respuesta es **SÍ** → revisar contra `AGENTS.md` — sección "Critical Structure Warning".
- Díaz-Canel es figura decorativa; el poder real está en Raúl Castro, GAESA, y el círculo familiar Castro.
- **Regla de oro:** Nunca describir a Díaz-Canel como "facción pragmática", "líder reformista", o "actor independiente".

**2. ¿He identificado a GAESA como actor económico con control del 40-70% del PIB?**
- Si la respuesta es **NO** → revisar si el análisis omite el factor económico-militar dominante.
- GAESA opera como un "estado dentro de otro estado", no auditada, controla turismo, remesas, banca, telecomunicaciones.

**3. ¿He identificado a Raúl Castro (94 años) como el decisor estratégico real?**
- Si la respuesta es **NO** → revisar si el análisis confunde el poder formal con el poder real.
- Raúl Castro controla decisiones estratégicas, sucesiones, negociaciones con EE.UU., y la línea dura del PCC.

**Implicación para el análisis:** El régimen es unificado bajo la tutela de Raúl Castro. La única fractura potencial es una crisis de sucesión post-Raúl — no una facción pragmática dentro del PCC.

---

### Fase 4: Lectura Profunda

Para cada fuente que pasó el policy check:

1. Abre la URL con `webfetch` y extrae el contenido relevante
2. Lee el artículo completo (no solo fragmentos)
3. Identifica: hecho principal, datos cuantitativos, contexto, atribuciones

**Técnicas de lectura:**
- **Lectura vertical** — primero el lead / resumen, luego detalles
- **Extracción de datos** — busca números, fechas, nombres, lugares
- **Detección de atribución** — ¿la fuente cita a quién? ¿Es primaria o secundaria?
- **Detección de sesgo** — ¿lenguaje editorializado? ¿adjetivos valorativos sin datos?

**Budget de lectura:**
- Máximo 3-5 fuentes por subpregunta
- Si el contenido es muy extenso (>5000 palabras), lee primeros 3 párrafos y conclusiones, luego escanea por datos clave

---

### Fase 5: Extracción de Notas

Por cada fuente leída, extrae notas estructuradas con procedencia completa. Usa `todowrite` para persistir.

**Formato de cada nota:**

```
Fuente: [nombre de la organización o medio]
URL: [url completa]
Fecha: [fecha del artículo/informe]
Hechos extraídos:
- [Hecho 1]
- [Hecho 2]
Citas textuales:
> "[cita relevante]" (párrafo X)
Datos cuantitativos:
- [indicador]: [valor] ([año])
Evaluación de confianza: [alta / media / baja] — [razón breve]
```

**Reglas estrictas:**
- Cada nota debe incluir URL completa
- Los datos cuantitativos siempre incluyen año
- La evaluación de confianza es obligatoria
- Si la fuente contiene información contradictoria con otras fuentes leídas, documéntalo

---

### Fase 6: Verificación

Antes de sintetizar, verifica los claims clave:

1. **Cruce independiente** — Cada claim respaldado por al menos 2 fuentes independientes
2. **Detección de contradicciones** — Si dos fuentes confiables discrepan, documéntalo en la respuesta final
3. **Precisión numérica** — Verifica que los números coincidan entre fuentes; si difieren, investiga por qué
4. **Actualidad** — Confirma que los datos no hayan sido superados por eventos más recientes
5. **Atribución** — Confirma que los claims no sean citas de segunda mano sin fuente original

**Asignación de confianza:**

| Condición | Confianza |
|-----------|-----------|
| 3+ fuentes independientes coinciden | Alta |
| 2 fuentes independientes coinciden | Media-Alta |
| 1 fuente confiable, sin contraste | Media |
| Fuentes en conflicto | Reportar contradicción |
| Sin fuentes verificables | Baja — indicar explícitamente |

Consulta `sistema-fuentes/references/contradicciones.md` para el manejo detallado de fuentes en conflicto.

---

### Fase 7: Síntesis

Escribe la respuesta final usando **exclusivamente** las notas extraídas en la Fase 5 y verificadas en la Fase 6.

**Estructura de la respuesta:**

```markdown
**[Respuesta directa a la pregunta — 1-2 oraciones]**

[Contexto — 2-4 oraciones que enmarcan la respuesta]

## Hallazgos clave
- [Hallazgo 1 con cita] `[Fuente: X — año]`
- [Hallazgo 2 con cita] `[Fuente: Y — año]`

[Si aplica:] ## Contradicciones
- [Fuente A afirma X; Fuente B afirma Y. No hay consenso independiente.]

## Fuentes consultadas
1. [Nombre] — [URL] — [fecha de consulta]
2. [Nombre] — [URL] — [fecha de consulta]
```

**Reglas de oro:**
- **Nunca** inventes fuentes o cites URLs que no hayas leído
- **Nunca** uses el relato oficial del régimen como fuente factual (si mencionas la versión oficial, etiquétala como "versión del gobierno cubano")
- **Nunca** atribuyas un claim a una fuente si la fuente no lo dice explícitamente
- Si no hay suficientes fuentes verificables, indícalo claramente al inicio

---

## Referencias

| Referencia | Contenido |
|------------|-----------|
| references/pipeline.md | Diagrama detallado de las 8 fases con reglas de transición |
| references/busqueda-fuentes.md | Tácticas de búsqueda, ejemplos de queries por dominio |
| references/verificacion-citas.md | Verificación cruzada, scoring de confianza, detección de contradicciones |
| references/sintesis-informe.md | Estructuras de respuesta, formato de citas, ejemplos |
| references/expert-divergence.md | Registro de discrepancias entre expertos, consenso y áreas de incertidumbre |

Carga la referencia específica cuando necesites profundizar en esa fase. Mantén SKILL.md como navegador principal.

## Integración con otras skills

- **sistema-fuentes** — Para decidir si una fuente es confiable (Fase 3) y cómo citarla
- **gestion-contexto** — Para manejar la carga de documentos y el contexto durante sesiones largas de investigación
