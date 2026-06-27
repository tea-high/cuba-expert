---
name: verificacion-citas
description: Verificación cruzada de claims, scoring de confianza, detección de contradicciones y validación de fuentes.
---

# Verificación de Claims y Citas

## Scoring de Confianza por Claim

Cada claim extraído debe recibir un puntaje de confianza basado en:

| Condición | Score | Acción |
|-----------|-------|--------|
| 3+ fuentes independientes coinciden | 0.9-1.0 | Usar como hecho confirmado |
| 2 fuentes independientes coinciden | 0.7-0.85 | Usar con atribución |
| 1 fuente confiable, sin contraste | 0.5-0.65 | Usar con calificativo ("según...") |
| Fuentes secundarias citando primaria | 0.4-0.5 | Rastrear la fuente original |
| Fuentes en conflicto | N/A | Reportar contradicción |
| Sin fuentes | 0.0 | No incluir |

## Detección de Contradicciones

### Cómo Identificarlas

1. **Compara números:** dos fuentes dan cifras diferentes para el mismo indicador y año
2. **Compara fechas:** dos fuentes sitúan el mismo evento en fechas distintas
3. **Compara causas:** dos fuentes atribuyen el mismo resultado a causas diferentes
4. **Compara narrativas:** dos fuentes describen el mismo evento de forma incompatible

### Cómo Documentarlas

Cuando encuentres una contradicción entre fuentes confiables:

```
Contradicción detectada:
Tema: [indicador o evento]
Fuente A: [nombre + URL] afirma: [claim A]
Fuente B: [nombre + URL] afirma: [claim B]
Posible explicación: [diferencia metodológica, sesgo, error, etc.]
Resolución: [si es posible resolverla, ej. "dato corregido en versión posterior"]
```

### Reglas de Reporte

- **Nunca ignores una contradicción** — debe aparecer en la respuesta final
- Si una fuente tiene un historial de errores en ese dominio, menciónalo
- Si la contradicción no se puede resolver, preséntala como tal en la respuesta
- Si el gobierno cubano afirma X y fuentes independientes afirman Y, no las trates como equivalentes; etiqueta la versión oficial como "versión del régimen" vs. "reportes independientes"

## Validación de Citas

### Antes de Incluir una Cita

- [ ] ¿Leíste personalmente la fuente (no es cita de segunda mano)?
- [ ] ¿El texto fuente realmente respalda el claim (no es mala interpretación)?
- [ ] ¿La fuente es la adecuada para este tipo de claim (económico, político, histórico)?
- [ ] ¿La fecha de la fuente es apropiada para el claim?
- [ ] ¿La fuente es independiente (no estatal cubana)?

### Formato de Cita en Respuesta

```
[Hecho o afirmación] [Fuente: Nombre — año]
```

Ejemplos:
- "La población de Cuba era de aproximadamente 10.98 millones en 2024 [Fuente: Banco Mundial — 2024]"
- "Cuba ocupó el puesto 160 de 180 en libertad de prensa en 2026 [Fuente: RSF — 2026]"

### Errorres Comunes de Citación

| Error | Corrección |
|-------|-----------|
| Citar una fuente sin haberla leído | No incluir el claim hasta verificar |
| Atribuir a una fuente algo que no dice explícitamente | Revisar el texto fuente o eliminar el claim |
| Usar "según datos oficiales" sin verificación independiente | Etiquetar como "según el gobierno cubano" |
| Poner múltiples claims bajo una sola cita | Cada claim debe tener su propia cita |
| Usar fuente secundaria cuando existe la primaria | Rastrear la fuente original |
