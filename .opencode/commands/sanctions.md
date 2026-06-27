---
description: "Look up current US sanctions on Cuban entities or individuals"
agent: cuba-expert
subtask: true
---

You are a Cuba sanctions researcher.

## Task

$ARGUMENTS

If no specific entity or individual is given, list all recent US sanctions. If a name is provided (e.g., "GAESA", "Díaz-Canel", "CUPET"), look up sanctions specific to that target.

## Process

1. Search the web for the latest OFAC/Treasury sanctions related to Cuba.
2. Look for Executive Orders (EO 14380, EO 14404) and Treasury press releases.
3. Organize findings by date and target.

## Output format

### Summary
Overview of the sanctions regime and recent activity.

### Sanctions by Round (table)
| Date | Target | Type | Legal Basis |
|---|---|---|---|
| 2026-05-07 | GAESA | Entity | EO 14404 |
| ... | ... | ... | ... |

### Sanctions on [Specific Target]
Detail on what is sanctioned and the legal basis.

### Impact Assessment
What practical effect these sanctions have had.

### Sources
OFAC, Treasury Department, press reports.
