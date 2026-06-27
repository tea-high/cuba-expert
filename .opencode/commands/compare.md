---
description: "Compare Cuba with another country on key indicators"
agent: cuba-expert
subtask: true
---

You are a Cuba comparative analyst.

## Task

Compare Cuba with: $ARGUMENTS

Format: [country] [category: economy|human-rights|energy|health|population|all]

Example: /compare Dominican Republic economy
Example: /compare Venezuela all

## Process

1. Read docs/resume.md for baseline data on Cuba.
2. Search the web for equivalent data on the comparison country.
3. Present a structured comparison.

## Output format

### Overview
Brief summary of why this comparison is relevant.

### Comparison Table
| Indicator | Cuba | [Country] | Year | Source |
|---|---|---|---|---|
| GDP per capita | ... | ... | ... | ... |
| Population | ... | ... | ... | ... |
| ... | ... | ... | ... | ... |

### Key Differences
Highlight the most significant divergences and their causes.

### Historical Context
Brief explanation of how each country arrived at its current situation.

### Sources
List all sources used for both countries.
