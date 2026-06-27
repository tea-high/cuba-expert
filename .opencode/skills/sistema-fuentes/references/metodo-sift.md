---
name: metodo-sift
description: Aplicación detallada del método SIFT (Stop, Investigate, Find, Trace) adaptado para agentes que investigan sobre Cuba.
---

# Método SIFT para Agentes de Investigación sobre Cuba

## Paso 1: Stop

**Cuándo detenerte:**
- Cuando una fuente confirma exactamente lo que esperabas (sesgo de confirmación)
- Cuando una fuente contradice otras fuentes que ya consideras confiables
- Cuando la fuente usa lenguaje emocional o editorializado
- Cuando el claim es muy conveniente para una narrativa particular

**Qué hacer en Stop:**
```
Pregúntate:
1. ¿He evaluado esta fuente o asumí que es confiable?
2. ¿Tengo otras fuentes que confirmen este claim?
3. ¿Estoy citando la fuente original o un resumen de terceros?
```

## Paso 2: Investigate the Source

### Para medios cubanos

| Medio | Naturaleza | ¿Usar? |
|-------|------------|--------|
| Granma | Órgano oficial del PCC | ❌ No — solo si se etiqueta como "versión oficial" |
| Cubadebate | Medio oficial del PCC | ❌ No |
| Prensa Latina | Agencia estatal | ❌ No |
| TV Cubana / Radio Rebelde | Medios estatales | ❌ No |
| 14ymedio | Independiente crítico | ✅ Sí, con cautela |
| CiberCuba | Independiente | ✅ Sí, con cautela |
| ADN Cuba | Independiente | ✅ Sí, con cautela |
| Cubanet | Independiente | ✅ Sí, con cautela |
| El Toque | Independiente | ✅ Sí, con cautela |

### Para medios internacionales

| Medio | Sesgo conocido | Fiabilidad para datos |
|-------|---------------|----------------------|
| AP | Bajo (factual) | Alta |
| Reuters | Bajo (factual) | Alta |
| BBC | Bajo-moderado | Alta |
| The Guardian | Centro-izquierda | Media-Alta |
| NYT | Centro-izquierda | Media-Alta |
| El País | Centro-izquierda | Media-Alta |
| Fox News | Derecha | Media-Baja para temas políticos |
| RT / Sputnik | Propaganda rusa | ❌ No usar |

### Para organismos y ONGs

| Organización | Especialidad | Fiabilidad |
|-------------|-------------|------------|
| Banco Mundial | Datos económicos | Muy alta |
| FMI | Datos económicos | Muy alta |
| CIA Factbook | Datos generales | Alta |
| Human Rights Watch | Derechos humanos | Muy alta |
| RSF | Libertad de prensa | Muy alta |
| Amnistía Internacional | Derechos humanos | Muy alta |
| ONU (UNDP, etc.) | Desarrollo humano | Alta |
| OEA | Política regional | Alta |

## Paso 3: Find Better Coverage

### Estrategia de búsqueda de cobertura mejor

1. **Busca la fuente original** — Si leíste un artículo de prensa que cita un informe del Banco Mundial, busca el informe original
2. **Busca cobertura de otra organización** — Si leíste en HRW, busca confirmación en Amnistía Internacional
3. **Busca una fuente con mayor autoridad** — Prefiere datos del Banco Mundial sobre datos de un diario
4. **Busca datos numéricos en múltiples fuentes** — Los números consistentes en fuentes independientes son más confiables

### Árbol de decisión para "mejor cobertura"

```
¿La fuente es la primaria?
├── Sí → ¿Es confiable? (ver Paso 2)
│   ├── Sí → Úsala como fuente principal
│   └── No → Busca fuente alternativa
└── No → ¿Puedes llegar a la fuente primaria?
    ├── Sí → Busca la fuente primaria
    └── No → Busca 2+ fuentes secundarias independientes que coincidan
```

## Paso 4: Trace the Evidence

### Cómo rastrear claims al origen

**Para claims numéricos:**
```
Claim: "Cuba tiene 11 millones de habitantes"
→ ¿De dónde viene? → Censo 2022 vs estimación Banco Mundial 2024
→ ¿Es consistente? → Banco Mundial dice ~10.98M (2024)
→ Veredicto: Confirmado, con año específico
```

**Para claims políticos:**
```
Claim: "El gobierno cubano arrestó a X disidentes en 2025"
→ ¿Quién lo reporta? → ¿HRW (confiable)? ¿Granma (no confiable)?
→ ¿Cuántas fuentes independientes lo confirman?
→ Veredicto: Asignar confianza según cantidad y calidad de fuentes
```

### Señales de alerta

| Señal | Significa |
|-------|-----------|
| "Según estudios..." sin nombrar estudios | Probablemente no verificado |
| Cifras redondas sospechosas ("exactamente 50,000") | Probablemente estimación o inventado |
| Lenguaje emocional intenso | El autor tiene un sesgo o agenda |
| Afirmación sin fecha | Difícil de verificar |
| Cita a otro medio que a su vez cita a otro | Juego de citas de segunda mano |
| Única fuente para un claim importante | Insuficiente para alta confianza |
