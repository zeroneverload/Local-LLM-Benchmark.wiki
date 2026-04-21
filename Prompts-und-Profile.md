# Prompts und Profile

[Deutsch](Prompts-und-Profile) | [English](Prompts-and-Profiles)

## Überblick

Die App unterscheidet zwischen:

- **Default-Prompts** (systemseitig, aus `data/Default_promt.json`)
- **User-Prompts** (lokal angelegt)
- **Prompt-Profilen** (Gruppierung von Prompts)

## Default-Prompts

Default-Profile sind für konsistente Vergleiche gedacht und in der UI schreibgeschützt.

Quelle:

- `data/Default_promt.json`

Wichtige Empfehlung:

- Wir empfehlen, `data/Default_promt.json` nicht für persönliche Testsammlungen umzubauen.
- Nutze stattdessen eigene Profile + eigene Prompts in der UI.
- Hintergrund: Default-Prompts sind als App-Testbasis gedacht und werden von uns weiter optimiert.

## Eigene Prompts

Eigene Prompts legst du im Tab **Prompts** an:

- Titel
- Kategorie
- Inhalt
- max_tokens
- Zuordnung zu Profilen

## Eigene Profile anlegen

Du kannst beliebig viele eigene Profile erstellen und darin eigene Prompts pflegen.

Empfohlener Workflow:

1. Neues Profil anlegen (z. B. "Coding", "Sales", "Support")
2. Mehrere eigene Prompts hinzufügen
3. Token-Limits je Prompt passend setzen
4. Mit Einzeltest starten, dann Batchvergleich fahren

So trennst du sauber zwischen stabilen Default-Benchmarks und deinem persönlichen Testkatalog.

## Best Practices

- Kurze und lange Prompts trennen (separate Profile)
- Einheitliche Benennung verwenden
- Für Benchmark-Reproduzierbarkeit Prompt-Text nicht ständig ändern
- Für produktnahe Use Cases lieber eigene Profile nutzen statt Default-Profile umzubauen

Weitere Hilfe: [FAQ (DE)](FAQ-DE)
