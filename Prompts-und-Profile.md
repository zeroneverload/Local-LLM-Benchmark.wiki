# Prompts und Profile

## Überblick

Die App unterscheidet zwischen:

- **Default-Prompts** (systemseitig, aus `data/Default_promt.json`)
- **User-Prompts** (lokal angelegt)
- **Prompt-Profilen** (Gruppierung von Prompts)

## Default-Prompts

Default-Profile sind für konsistente Vergleiche gedacht und in der UI schreibgeschützt.

Quelle:

- `data/Default_promt.json`

## Eigene Prompts

Eigene Prompts legst du im Tab **Prompts** an:

- Titel
- Kategorie
- Inhalt
- max_tokens
- Zuordnung zu Profilen

## Best Practices

- Kurze und lange Prompts trennen (separate Profile)
- Einheitliche Benennung verwenden
- Für Benchmark-Reproduzierbarkeit Prompt-Text nicht ständig ändern
