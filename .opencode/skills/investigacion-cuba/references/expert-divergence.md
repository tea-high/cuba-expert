# Expert Divergence Tracker — Registro de Discrepancias Expertas

> **Cuándo usar:** Cuando el pronóstico o análisis requiera incorporar opiniones de expertos académicos, think tanks, o analistas independientes. Útil para documentar consenso, discrepancias activas, y áreas de incertidumbre.

## Estructura del Tracker

### 1. Consenso Experto (Alta confianza — 3+ fuentes independientes)

Registra claims donde 3 o más fuentes expertas independientes coinciden. Incluye:

| Claim | Fuentes que coinciden | Confianza |
|-------|----------------------|-----------|
| [Claim consensuado] | [Lista de expertos/instituciones] | Alta |

**Reglas:**
- Las fuentes deben ser genuinamente independientes (no citas de segunda mano de la misma fuente original)
- Preferir académicos con afiliación institucional verificable
- Think tanks deben tener reputación establecida (CSIS, Brookings, Wilson Center, FIU, etc.)
- Incluir año de la opinión/experimento

### 2. Discrepancias Activas (2+ fuentes en conflicto)

Registra temas donde expertos de igual credibilidad llegan a conclusiones diferentes.

| Tema | Posición A | Posición B | Evaluación del agente |
|------|-----------|-----------|----------------------|
| [Tema controvertido] | [Claim A + fuente] | [Claim B + fuente] | [Tendencia o incertidumbre] |

**Reglas:**
- No resolver la discrepancia artificialmente — documentarla
- Si hay tendencia clara hacia una posición, indicar por qué (evidencia más reciente, mayor cantidad de fuentes, etc.)
- Si no hay tendencia clara, etiquetar como "Incertidumbre genuina"

### 3. Citas Textuales de Expertos

Formato estándar para citas:

> **[Nombre]** (Institución): "[Cita textual exacta o paráfrasis muy cercana]." — *[Contexto: entrevista, informe, análisis]* [Fecha]

**Reglas:**
- Siempre incluir institución y fecha
- Si la cita es paráfrasis, indicar "(parafraseado)"
- Si la cita es traducción, indicar "(traducción del agente)"
- Nunca inventar citas — solo registrar las leídas en fuentes verificadas

### 4. Áreas de Incertidumbre Experta (Sin consenso)

Registra temas donde no hay suficiente evidencia experta para formar consenso o discrepancia.

| Tema | ¿Por qué es incierto? |
|------|----------------------|
| [Tema] | [Explicación de la laguna] |

**Reglas:**
- Ser explícito sobre lo que NO se sabe
- No rellenar lagunas con especulación
- Indicar si la laguna es crítica para el pronóstico

---

## Ejemplo de Aplicación (Cuba H2 2026)

Ver `docs/pronostico-h2-2026.md` — Sección 12 (Expert Divergence Tracker) para un ejemplo completo aplicado a Cuba.

---

## Integración con el Pipeline

El Expert Divergence Tracker aplica principalmente en:

- **Fase 2 (Búsqueda):** Buscar opiniones de expertos como fuentes adicionales
- **Fase 4 (Lectura):** Extraer citas textuales de expertos
- **Fase 6 (Verificación):** Cruzar claims de expertos contra datos primarios
- **Fase 7 (Síntesis):** Documentar consenso/discrepancias en la respuesta final

**No aplica en:**
- Análisis puramente histórico pre-1959 (fuentes primarias son documentos, no expertos)
- Análisis de derechos humanos con evidencia directa (reportes HRW/RSF son primarios)
