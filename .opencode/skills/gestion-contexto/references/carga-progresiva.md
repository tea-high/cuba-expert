---
name: carga-progresiva
description: Tabla detallada de qué cargar y cuándo, con estrategias de lectura parcial para documentos grandes.
---

# Carga Progresiva de Documentos

## Mapa de Carga por Tema

| Tema de la pregunta | Documento | Secciones | Prioridad |
|---------------------|-----------|-----------|-----------|
| General / cualquier tema | `docs/resume.md` | 1-2 (ficha + indicadores) | Alta — siempre cargar al inicio |
| Economía | `docs/resume.md` | 2, 9 | Alta |
| Historia pre-1959 | `docs/resume.md` | 4 | Alta |
| Historia 1959-2022 | `docs/resume.md` | 5, 6 | Alta |
| Historia reciente 2023-2026 | `docs/resume.md` + `docs/crisis-2026.md` | 7, 8 de resume + crisis completo | Alta |
| Crisis energética | `docs/crisis-2026.md` | 2 (Bloqueo energético) | Alta |
| Crisis humanitaria | `docs/crisis-2026.md` | 2.4, 4, 9 | Alta |
| Política / régimen | `docs/resume.md` + `docs/crisis-2026.md` | 10 de resume + 5 de crisis | Media |
| Derechos humanos | `docs/resume.md` | Buscar menciones + complementar con websearch | Media |
| Cultura / sociedad | `docs/resume.md` | 11 | Baja — cargar si la pregunta lo requiere |
| Geografía | `docs/resume.md` | 3 | Baja — cargar si la pregunta lo requiere |
| Caídas socialistas comparadas | `docs/caidas-socialistas/` | Según el documento específico | Baja — solo si la pregunta lo menciona explícitamente |

## Estrategias de Lectura Parcial

### Para documentos grandes (>200 líneas)

**Opción 1: Índice primero, luego secciones**
```
1. read(path, offset=1, limit=30)         # Cargar primeras líneas (índice/ficha)
2. read(path, offset=X, limit=Y)          # Cargar sección específica según el tema
```

**Opción 2: Saltar a sección conocida**
```
read(path="docs/resume.md", offset=25, limit=30)  # Indicadores clave (sección 2)
read(path="docs/resume.md", offset=160, limit=50) # Sección de historia
```

**Opción 3: Búsqueda dentro del documento**
```
Usa grep para localizar la sección relevante, luego offset/limit para leerla.
```

### Señales para cargar más

- Si la respuesta requiere datos que no están en las secciones cargadas
- Si el usuario profundiza en un tema que inicialmente parecía secundario
- Si el documento cargado contiene referencias a otras secciones no cargadas

## Reglas

- **No cargues todo al inicio** — Espera a que la pregunta defina qué necesitas
- **Si ya cargaste una sección, no la recargues** — A menos que la hayas comprimido
- **Si comprimiste, puedes recargar** — Después de compress, las secciones previas ya no están disponibles
- **Para datos muy recientes (2026)** — Complementa siempre con websearch aunque los documentos lo cubran
