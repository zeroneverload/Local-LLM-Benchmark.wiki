# Tests, Analyse und Meta-Auswertung

## Tests

Im Tab **Tests** kannst du:

- Einzeltests ausführen
- Batch-Läufe für mehrere Profile/Systeme ausführen
- Läufe live beobachten

Wichtige Messwerte:

- `walltime_ms`
- `ttft_ms`
- `completion_tokens`
- `total_tokens`
- `completion_tokens_per_sec`

## Analyse & Runs

- **Analysis**: Aggregierte Modellvergleiche
- **Runs**: Einzelne Laufdaten, Filter, Export, Löschfunktionen

## Meta-Auswertung

Im Tab **Meta evaluation**:

1. Datensatz aus bestehenden Runs erzeugen
2. Lokal mit Judge-System auswerten
3. Optional Cloud-Freigabe nutzen (inkl. Token-Modus)

Public Endpunkte pro Meta-Job:

- `bundle.json`
- `summary`
- `rows`
- `schema`

## Wichtiger Hinweis

Meta-Auswertung ist experimentell: Ergebnisqualität hängt stark vom gewählten Evaluator-Modell ab.
