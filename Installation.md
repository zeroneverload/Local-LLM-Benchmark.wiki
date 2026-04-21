# Installation

[Deutsch](Installation) | [English](Installation-EN)

## Voraussetzungen

- Node.js 18+ (empfohlen 20+)
- Git
- Mindestens ein lokaler oder remote erreichbarer LLM-Endpoint (z. B. Ollama, LM Studio, OpenAI-kompatibel)

## Setup

```bash
npm install
npm start
```

Standardmäßig läuft die App auf `http://localhost:3005`.

## Erststart

Beim ersten Start werden lokale Daten-Dateien unter `data/` automatisch angelegt.

- `data/systems.json`
- `data/prompts.json`
- `data/prompt_profiles.json`
- `data/runs.json`
- `data/meta/`
- `data/Config.cfg`

## Frische Installation für andere Nutzer

Die App ist so vorbereitet, dass lokale Lauf-/Nutzerdaten nicht ins Git sollen.
Siehe dazu: [Datenschutz und Git-Hygiene](Datenschutz-und-Git-Hygiene)

Weitere Hilfe: [FAQ (DE)](FAQ-DE)
