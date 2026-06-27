---
name: toma-notas
description: Uso de todowrite como memoria externa agéntica. Estructuras de notas, workflow de actualización, y ejemplos.
---

# Toma de Notas con todowrite

## Propósito

`todowrite` funciona como memoria externa persistente. A diferencia del contexto conversacional, las notas en todowrite sobreviven a las compresiones y permiten al agente mantener coherencia entre turnos.

## Cuándo Escribir Notas

| Momento | Acción |
|---------|--------|
| Al iniciar una investigación | Crear nota con la pregunta original y subpreguntas |
| Después de leer cada fuente | Añadir claims extraídos con procedencia |
| Al detectar una contradicción | Registrar las fuentes en conflicto |
| Antes de comprimir | Volcar hallazgos, estado y fuentes pendientes |
| Después de responder | Marcar como completada o registrar seguimiento |
| Al cambiar de tema | Crear nueva nota para el nuevo tema |

## Estructuras Recomendadas

### Nota de investigación activa

Usa `todowrite` con prioridad alta para la investigación en curso:

```json
{
  "content": "INVESTIGACIÓN ACTIVA: [tema] — [pregunta original]",
  "status": "in_progress",
  "priority": "high"
}
```

Luego actualiza la descripción para incluir hallazgos:

```json
{
  "content": "INVESTIGACIÓN ACTIVA: Crisis energética Cuba 2026 — ¿Cuántos apagones hubo en abril? | Subpreguntas: (1) frecuencia de apagones, (2) duración, (3) causas inmediatas | Hallazgos: 20h/día en provincias [Fuente: HRW 2026], colapso total red nacional [Fuente: AP 2026] | Contradicciones: ninguna | Fuentes pendientes: verificar dato de 60-80k bpd venezolanos",
  "status": "in_progress",
  "priority": "high"
}
```

### Nota de fuente pendiente

```json
{
  "content": "FUENTE PENDIENTE: Verificar claim de [X] en [URL]",
  "status": "pending",
  "priority": "medium"
}
```

### Nota de contradicción

```json
{
  "content": "CONTRADICCIÓN: [Tema] — Fuente A afirma [X], Fuente B afirma [Y]. Resolución: [pendiente / resuelta: ...]",
  "status": "pending",
  "priority": "high"
}
```

### Nota de investigación completada

```json
{
  "content": "COMPLETADA: [tema] — Respuesta entregada con [N] fuentes. Contradicciones: [ninguna / documentadas]. Seguimiento necesario: [sí/no]",
  "status": "completed",
  "priority": "low"
}
```

## Workflow de Actualización

```
1. [INICIO] Crear nota "INVESTIGACIÓN ACTIVA: [tema]" → status: in_progress
2. [LECTURA] Por cada fuente leída, añadir claim a la descripción de la nota activa
3. [CONTRADICCIÓN] Si aparece, crear nota "CONTRADICCIÓN: [tema]" → status: pending
4. [COMPRESIÓN] Antes de comprimir, asegurar que la nota activa tiene todos los hallazgos
5. [RESPUESTA] Después de responder, marcar nota activa como completed
6. [SEGUIMIENTO] Si quedan fuentes pendientes, mantener notas "FUENTE PENDIENTE" activas
```

## Reglas

- **Una nota activa por investigación** — No crees múltiples notas para el mismo tema
- **Actualiza en vez de reemplazar** — Modifica la descripción de la nota existente
- **Las notas sobreviven a compress** — Usa todowrite ANTES de comprimir
- **Revisa las notas al retomar** — Después de comprimir, lee las notas con `todoread` para retomar el hilo
- **Limpia al completar** — Marca como completed; no elimines notas (pueden ser útiles como histórico)
