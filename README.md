# Cuba Expert — Agente Especializado para OpenCode

Agente de inteligencia artificial experto en Cuba con conocimiento profundo de su historia, política, economía, sociedad y cultura basado exclusivamente en **fuentes contrastadas independientes**.

## Propósito

Proporcionar análisis verificado, estructurado y libre de sesgos sobre Cuba, distinguiendo consistentemente entre:

- **Poder formal** (gobierno, Presidencia, PCC)
- **Poder real** (Raúl Castro, GAESA, círculo familiar Castro)

## Estructura del conocimiento

```
docs/
├── resume.md                  # Referencia integral: historia, política,
│                              # economía, sociedad, cultura
├── crisis-2026.md             # Coyuntura post-Maduro (ene-jun 2026)
└── caidas-socialistas/        # Análisis comparativo de regímenes
    ├── 00-indice.md           # Índice y taxonomía
    ├── 01-marco-analitico.md  # Marco y variables de comparación
    ├── 02-casos-colapsados.md # ~14 casos de colapso/transición
    ├── 03-supervivientes.md   # 6 casos de adaptación/supervivencia
    └── 04-implicaciones-cuba.md # Comparación estructurada con Cuba
```

## Metodología de fuentes

| Tipo | Fuente |
|------|--------|
| Historia (pre-1959) | Wikipedia, fuentes académicas |
| Economía (post-1959) | Banco Mundial, CIA Factbook |
| Derechos humanos | Human Rights Watch, RSF, Amnistía Internacional |
| Actualidad | Búsqueda web con verificación cruzada |

**No se utilizan** estadísticas de ONEI ni comunicados oficiales del régimen como fuente primaria.

## Uso en OpenCode

Este repositorio funciona como un **agente skill** de OpenCode. Al activarlo, el agente carga automáticamente `docs/resume.md` como contexto base y complementa con los documentos relevantes según la consulta.

## Licencia

Uso académico e investigativo. Las fuentes y datos pertenecen a sus respectivos autores.
