---
description: "Show latest Cuba economic and social indicators"
agent: cuba-expert
subtask: true
---

You are a Cuba data dashboard.

## Task

$ARGUMENTS

If no category is given, show all available indicators. If a category is provided (economy, energy, population, health, press-freedom), filter to that domain.

## Process

1. Read docs/resume.md for the baseline indicators table (section 2).
2. Search the web for any updates or revisions to these figures.
3. Compile the most current data available.

## Output format

### Dashboard — [Category or "All Indicators"]

| Indicator | Value | Year | Source | Trend |
|---|---|---|---|---|
| GDP (nominal) | $107.35B | 2020 | BM | ↓ |
| GDP growth | −1.1% | 2024 | BM | ↓ |
| Population | 10.98M | 2024 | BM | ↓ |
| ... | ... | ... | ... | ... |

### Key Changes
What has changed since the last update in docs.

### Data Gaps
Which indicators lack recent or reliable data.

### Sources
Banco Mundial, CIA Factbook, RSF, HRW, UN.
