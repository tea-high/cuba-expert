---
name: contradicciones
description: Protocolo completo para detectar, documentar y reportar contradicciones entre fuentes sobre Cuba.
---

# Manejo de Contradicciones entre Fuentes

## Tipos de Contradicción

### 1. Contradicción Numérica
Dos fuentes dan cifras diferentes para el mismo indicador y período.

```
Ejemplo:
- Banco Mundial: PIB per cápita $9,605 (2020)
- CIA Factbook: PIB per cápita $12,300 (2020 estimado)
Posible causa: diferentes metodologías de cálculo (nominal vs. PPP)
Resolución: Especificar qué metodología usa cada fuente
```

### 2. Contradicción Factual
Dos fuentes describen el mismo evento de forma incompatible.

```
Ejemplo:
- Fuente A: "La protesta ocurrió el 11 de julio"
- Fuente B: "La protesta comenzó el 10 de julio"
Resolución: Verificar con fuente primaria o 3+ fuentes independientes
```

### 3. Contradicción de Atribución
Dos fuentes atribuyen el mismo resultado a causas diferentes.

```
Ejemplo:
- Fuente A (gobierno): "El apagón fue por sabotaje"
- Fuente B (independiente): "El apagón fue por falta de mantenimiento y combustible"
Resolución: No tratar como equivalentes. Evaluar credibilidad de cada fuente.
```

### 4. Contradicción Gobierno vs. Independientes
La versión oficial contradice el reporte de fuentes independientes.

```
Regla: NO tratar ambas versiones como igualmente válidas.
- Versión oficial: etiquetar como "versión del gobierno cubano"
- Versión independiente: respaldar con fuentes (HRW, AP, etc.)
```

## Protocolo de Detección

Al leer cada fuente, verifica:

```
1. ¿Los números coinciden con otras fuentes?
   ├── Sí → sin problema
   └── No → documentar discrepancia

2. ¿Las fechas coinciden?
   ├── Sí → sin problema
   └── No → ¿error tipográfico o desacuerdo factual?

3. ¿Las causas atribuidas son las mismas?
   ├── Sí → sin problema
   └── No → ¿diferencia de perspectiva o conflicto real?
```

## Cómo Documentar

Cuando encuentres una contradicción, regístrala con este formato en todowrite:

```
CONTRADICCIÓN: [tema]
Claim A: "[cita textual]" — [Fuente A] — [URL A]
Claim B: "[cita textual]" — [Fuente B] — [URL B]
Tipo: [numérica / factual / atribución / oficial-vs-independiente]
Análisis: [posible causa de la discrepancia]
Resolución: [pendiente / resuelta: explicación]
Confianza en resolución: [alta / media / baja]
```

## Cómo Reportar en la Respuesta Final

### Si la contradicción se puede resolver

```markdown
[Fuente A] reporta [X], mientras que [Fuente B] reporta [Y]. La discrepancia se debe a
[diferencia metodológica / error en Fuente B / datos actualizados]. La cifra más confiable
es [Z] porque [razón].
```

### Si la contradicción NO se puede resolver

```markdown
## Contradicciones
- [Fuente A] afirma [X]. [Fuente B] afirma [Y]. No hay consenso entre las fuentes
  independientes disponibles sobre este punto.
```

### Si es oficial vs. independiente

```markdown
El gobierno cubano afirma [X] [Fuente: Granma — fecha]. Sin embargo, fuentes independientes
reportan [Y] [Fuente: HRW — fecha]. Las cifras oficiales no han sido verificadas de forma
independiente y contrastan con los reportes de organizaciones de derechos humanos.
```

## Reglas de Reporte

1. **Toda contradicción debe aparecer en la respuesta** — nunca ocultes una discrepancia
2. **Si la contradicción es menor** (ej: diferencia de 1% en cifras), menciónala brevemente
3. **Si la contradicción es mayor**, dedica una sección a documentarla
4. **No resuelvas contradicciones especulando** — si no puedes determinar la verdad, preséntalas como tales
5. **Las versiones oficiales y las independientes no tienen el mismo peso** — etiqueta siempre

## Ejemplos de Contradicciones Comunes sobre Cuba

| Tema | Fuente A | Fuente B | Resolución |
|------|----------|----------|------------|
| Desempleo | 1.7% (Banco Mundial 2025) | ~10-30% estimación independiente | BM mide empleo formal; el subempleo y economía informal no se capturan |
| Población | 11,089,511 (censo 2022) | ~10,979,783 (BM 2024) | Diferencia por emigración masiva 2022-2024 |
| PIB per cápita | $9,605 (BM 2020) | Varía por método de cálculo | Especificar PPP vs. nominal |
| Presos políticos | "0" (gobierno) | "X" (HRW/Amnistía) | Contradicción por definición; usar fuentes independientes |
