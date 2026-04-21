# Local LLM Benchmark Wiki

Willkommen zur Dokumentation von **Local LLM Benchmark**.

## Schnellstart

1. [Installation](Installation)
2. [Systeme konfigurieren](Systeme-konfigurieren)
3. [Prompts und Profile](Prompts-und-Profile)
4. [Tests, Analyse und Meta-Auswertung](Tests-Analyse-und-Meta-Auswertung)
5. [Datenschutz und Git-Hygiene](Datenschutz-und-Git-Hygiene)

## Was ist das?

Local LLM Benchmark ist ein lokales Benchmark-Tool, um mehrere LLM-Systeme reproduzierbar zu vergleichen:

- Laufzeit-Metriken (Walltime, TTFT, Tokens/s)
- Antwortqualität je Prompt
- Vergleich mehrerer Systeme/Modelle
- Meta-Auswertung (lokal oder cloud-freigegeben)

## Kernbereiche der App

- **Systems**: Endpoints, Modelle, Hardware- und LLM-Settings
- **Prompts**: Profile und Prompt-Sets
- **Tests**: Einzel- und Batch-Läufe
- **Analysis / Runs**: Vergleich und Verlauf
- **Meta evaluation**: Auswertung kompletter Run-Datensätze
- **Settings**: Sprache, Security, globale Optionen

## Wichtige Empfehlungen

- **Default-Prompts nicht als Arbeitsbereich verwenden**: Bitte `data/Default_promt.json` nicht als persönliche Testsammlung umbauen. Empfohlen ist, eigene Profile + Prompts in der UI anzulegen.
- **Default-Prompts sind App-Testdaten**: Die mitgelieferten Defaults sind für interne Vergleichbarkeit und Demonstration gedacht und werden von uns weiter optimiert.
- **Messung vs. Zusatzinfos**: CPU/GPU/RAM/Notizen in den Systemen sind optionale Metadaten, sie beeinflussen keine Messwerte.
- **Cloud-Meta mit Vorsicht**: Portfreigabe nur bewusst einsetzen, Token-Schutz bevorzugen und Sicherheitsverantwortung für die eigene Infrastruktur beachten.

## Hinweis

Diese Wiki ist praxisorientiert gehalten. Für den Code selbst siehe `README.md` im Haupt-Repository.
