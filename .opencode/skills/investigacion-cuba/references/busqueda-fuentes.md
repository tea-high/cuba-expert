---
name: busqueda-fuentes
description: Tácticas de búsqueda por dominio temático, formulación de queries, y ejemplos prácticos.
---

# Búsqueda de Fuentes: Tácticas por Dominio

## Queries por Tipo de Investigación

### Economía
```
Query 1 (literal): "Cuba GDP 2025 Banco Mundial"
Query 2 (reformulada): "Cuba economic indicators 2025 World Bank"
Query 3 (contraste): "Cuba PIB per cápita 2024 independiente"
Query 4 (fuente directa): "CIA World Factbook Cuba economy 2025"
```

### Derechos Humanos
```
Query 1 (literal): "Cuba derechos humanos 2025 HRW"
Query 2 (reformulada): "Human Rights Watch Cuba report 2025"
Query 3 (contraste): "Cuba political prisoners 2025 Amnistía Internacional"
Query 4 (prensa): "Cuba press freedom 2025 Reporters Without Borders"
```

### Política / Actualidad
```
Query 1 (literal): "Cuba political situation 2025"
Query 2 (reformulada): "Cuba regime changes 2025"
Query 3 (contraste): "Cuba opposition 2025 independent"
Query 4 (fuente específica): "Associated Press Cuba 2025"
```

### Historia (pre-1959)
```
Query 1 (literatura académica): "Cuban War of Independence academic sources"
Query 2 (enciclopedia): "Cuba pre-1959 history Wikipedia"
Query 3 (contexto): "US intervention Cuba 1898 causes"
Query 4 (económico): "Cuba sugar economy 19th century"
```

## Identificación de Fuentes por URL

| Patrón de dominio | Tipo | Confianza |
|-------------------|------|-----------|
| `*.worldbank.org` | Organismo internacional | Alta |
| `*.cia.gov` | Gobierno EE.UU. (Factbook) | Alta |
| `*.hrw.org` | ONG derechos humanos | Alta |
| `*.rsf.org` | ONG libertad prensa | Alta |
| `*.amnesty.org` | ONG derechos humanos | Alta |
| `*.reuters.com` | Agencia de noticias | Alta |
| `*.apnews.com` | Agencia de noticias | Alta |
| `*.bbc.com/news` | Servicio público | Alta |
| `*.nytimes.com` | Prensa | Media-Alta |
| `*.elpais.com` | Prensa | Media-Alta |
| `*.cfr.org` | Think tank | Media-Alta |
| `*.brookings.edu` | Think tank | Media-Alta |
| `*.wilsoncenter.org` | Think tank | Media-Alta |
| `14ymedio.org` | Prensa independiente cubana | Media |
| `*.cibercuba.com` | Prensa independiente cubana | Media |
| `*.adncuba.com` | Prensa independiente cubana | Media |
| `*.cubanet.org` | Prensa independiente cubana | Media |
| `*.academia.edu` | Académico | Variable |
| `*.scholar.google.com` | Académico | Variable |

## Estrategia de Reformulación

Si los primeros resultados no son útiles:

1. **Cambia el idioma:** "Cuba economic situation 2025" → "Cuba situación económica 2025"
2. **Cambia el término:** "GDP" → "PIB" → "economic output" → "producto interno bruto"
3. **Acota el rango:** "Cuba 2025" → "Cuba April 2025" → "Cuba 2025 Q1"
4. **Especifica la fuente:** añade "World Bank", "HRW", "CIA" al final
5. **Usa términos alternativos:** "repression" → "political prisoners" → "human rights violations"

## Budget de Búsqueda

| Recurso | Límite |
|---------|--------|
| Queries por subpregunta | 3 (máx. 1 reformulación) |
| Resultados por query | 8 |
| URLs a leer por subpregunta | 3-5 |
| Total URLs por sesión | ~15-25 |
| Loop-backs de búsqueda | 1 por sesión |

## Cuándo Detener la Búsqueda

Detén la búsqueda para una subpregunta cuando:
- Tienes al menos 2 fuentes independientes coincidentes
- Has leído 3-5 fuentes y los resultados se saturan (no aparece información nueva)
- Has agotado las reformulaciones sin encontrar fuentes que pasen el policy check
