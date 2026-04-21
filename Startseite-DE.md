# Startseite (DE)

[Deutsch](Startseite-DE) | [English](Home-EN)

Willkommen zur Dokumentation von **Local LLM Benchmark**.

## Schnellstart

1. [Installation](Installation)
2. [Systeme konfigurieren](Systeme-konfigurieren)
3. [Prompts und Profile](Prompts-und-Profile)
4. [Tests, Analyse und Meta-Auswertung](Tests-Analyse-und-Meta-Auswertung)
5. [Datenschutz und Git-Hygiene](Datenschutz-und-Git-Hygiene)
6. [FAQ (DE)](FAQ-DE)

## Was ist das?

Local LLM Benchmark ist ein lokales Benchmark-Tool, um mehrere LLM-Systeme reproduzierbar zu vergleichen:

- Laufzeit-Metriken (Walltime, TTFT, Tokens/s)
- Antwortqualitaet je Prompt
- Vergleich mehrerer Systeme/Modelle
- Meta-Auswertung (lokal oder cloud-freigegeben)

## Wichtige Empfehlungen

- **Default-Prompts nicht als Arbeitsbereich verwenden**: Bitte `data/Default_promt.json` nicht als persoenliche Testsammlung umbauen.
- **Default-Prompts sind App-Testdaten**: Die mitgelieferten Defaults sind fuer interne Vergleichbarkeit und Demonstration gedacht und werden weiter optimiert.
- **Messung vs. Zusatzinfos**: CPU/GPU/RAM/Notizen sind optionale Metadaten und beeinflussen keine Messwerte.
