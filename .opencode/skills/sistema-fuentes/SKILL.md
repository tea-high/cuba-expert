---
name: sistema-fuentes
description: >-
  Sistema de puntuación y verificación de fuentes sobre Cuba. Úsala cuando necesites evaluar la credibilidad de una fuente, decidir si un dominio es confiable,
  aplicar el método SIFT para verificar información, o manejar contradicciones entre fuentes. Referencia rápida para las reglas de fuente de AGENTS.md.
metadata:
  patron: source-evaluation
  metodo: sift
  dominio: cuba
---

# Sistema de Puntuación y Verificación de Fuentes

Referencia para evaluar la credibilidad de fuentes sobre Cuba, aplicar el método SIFT, y manejar contradicciones. Esta skill implementa las reglas de verificación de fuentes definidas en AGENTS.md como un sistema práctico y ejecutable.

## Cuándo usar esta skill

- Necesitas determinar si una fuente es confiable para un tema sobre Cuba
- Encontraste una fuente nueva y no sabes si cumple las reglas de política de fuentes
- Dos fuentes confiables contradicen y necesitas saber cómo manejarlo
- Debes asignar un nivel de confianza a un claim
- El usuario pide que verifiques la credibilidad de una fuente específica

---

## Método SIFT para Agentes (Adaptación LLM)

El método SIFT (Stop, Investigate, Find, Trace) de Mike Caulfield, adaptado para ejecución por agentes:

### 1. Stop — Detente antes de confiar

No aceptes una fuente al valor nominal. Antes de extraer información de ella:

```
❌ Error común: leer la fuente y extraer hechos sin evaluar su credibilidad primero
✅ Correcto: evaluar la fuente ANTES de extraer hechos
```

### 2. Investigate the Source — Investiga la fuente

Determina quién está detrás de la información:

```
Preguntas:
- ¿Es un medio estatal? (*.granma.cu, *.cubadebate.cu) → No usar como fuente factual
- ¿Es una agencia independiente? (AP, Reuters) → Alta confianza
- ¿Es una ONG con metodología conocida? (HRW, RSF) → Alta confianza
- ¿Es un organismo multilateral? (Banco Mundial, ONU) → Alta confianza
- ¿Es un blog sin referencias? → Baja confianza, corroborar
```

### 3. Find Better Coverage — Busca mejor cobertura

No te quedes con la primera fuente. Busca:

```
- La misma información en 2+ fuentes independientes
- La fuente original si tu fuente es secundaria
- Cobertura de una organización con mayor autoridad en el tema
```

### 4. Trace the Evidence — Rastrea la evidencia

Verifica que los claims estén respaldados:

```
- ¿La fuente cita datos específicos o dice "según estudios" sin nombrarlos?
- ¿Los números son consistentes entre fuentes?
- ¿Puedes llegar a la fuente primaria de un dato?
- ¿La fecha del dato es la correcta?
```

---

## Scoring de Fuentes para Cuba

| Puntaje | Tipo | Ejemplos | Uso |
|---------|------|----------|-----|
| **A (95-100)** | Organismos internacionales | Banco Mundial, CIA Factbook, ONU | Económico, demográfico, geográfico |
| **A- (85-94)** | ONGs de derechos humanos | HRW, RSF, Amnistía Internacional | Derechos humanos, libertad de prensa |
| **B+ (80-84)** | Agencias de noticias | AP, Reuters | Actualidad, reportes factuales |
| **B (75-79)** | Servicios públicos de radio/TV | BBC, DW | Actualidad, contexto |
| **B- (70-74)** | Prensa internacional | NYT, El País, The Guardian | Análisis, reportajes |
| **C+ (65-69)** | Think tanks académicos | CFR, Brookings, Wilson Center | Análisis político/económico |
| **C (60-64)** | Journals académicos | Peer-reviewed journals | Investigación especializada |
| **C- (55-59)** | Prensa independiente cubana | 14ymedio, CiberCuba, ADN Cuba, Cubanet | Testimonios, situación local |
| **D (40-54)** | Blogs, medios no verificados | — | No usar como fuente primaria |
| **F (0-39)** | Medios estatales cubanos | Granma, Cubadebate, Prensa Latina | **No usar para hechos** |

### Reglas de Uso por Puntaje

| Rango | Puedes |
|-------|--------|
| A- a A | Usar como fuente principal para el tema |
| B a B+ | Usar con corroboración de otra fuente independiente |
| C a C- | Usar con cautela; prefiere corroborar con fuente de mayor rango |
| D | Solo como contexto, no como fuente de claims factuales |
| F | No usar bajo ninguna circunstancia (etiquetar como "versión oficial" si se menciona) |

---

## Reglas Rápidas de Verificación

### ✅ Fuentes aceptables (post-1959)
```
Banco Mundial → economía, desarrollo
CIA Factbook → geografía, gobierno, economía (datos básicos)
Human Rights Watch → derechos humanos, represión
Reporters Without Borders → libertad de prensa
Amnistía Internacional → derechos humanos, presos políticos
Associated Press → actualidad
Reuters → actualidad
BBC News → actualidad, contexto
14ymedio → situación local en Cuba
```

### ❌ Fuentes bloqueadas
```
Granma → propaganda del PCC, no usar como fuente factual
Cubadebate → propaganda del PCC, no usar como fuente factual
Prensa Latina → agencia estatal, no usar
ONEI (estadísticas oficiales) → no fiables post-2016
Cubavisión / Radio Rebelde → medios estatales
```

### ⚠️ Fuentes condicionales (con etiqueta)
```
Cualquier fuente que cite al gobierno cubano → etiquetar como "según el gobierno cubano"
Cualquier fuente que cite ONEI → indicar "no verificado independientemente"
Redes sociales → solo para testimonios, no para datos factuales
```

---

## Integración con otras skills

- **investigacion-cuba** — Esta skill provee las reglas de policy check (Fase 3) y verificación (Fase 6)
- **gestion-contexto** — Las evaluaciones de fuentes pueden persistirse en todowrite

## Referencias

| Referencia | Contenido |
|------------|-----------|
| references/metodo-sift.md | Aplicación detallada del método SIFT con ejemplos concretos para Cuba |
| references/dominios-cuba.md | Scoring detallado por dominio, incluyendo captadores de medios estatales y falsos independientes |
| references/contradicciones.md | Protocolo completo para detectar, documentar y reportar contradicciones entre fuentes |
