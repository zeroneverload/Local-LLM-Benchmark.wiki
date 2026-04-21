# Datenschutz und Git-Hygiene

[Deutsch](Datenschutz-und-Git-Hygiene) | [English](Privacy-and-Git-Hygiene)

## Ziel

Lokale Nutzerdaten, Endpoints und Messergebnisse sollen **nicht** ins Repository gepusht werden.

Zusätzlich: Bei externer Meta-Portfreigabe entstehen potenzielle Angriffsflächen. Nutze Freigaben nur bewusst.

## Lokal erzeugte Daten (sensibel)

- `data/systems.json` (System-Endpoints, API-Key-Felder)
- `data/prompts.json` (eigene Prompts)
- `data/prompt_profiles.json` (eigene Profile)
- `data/runs.json` (Messhistorie)
- `data/meta/` (Meta-Jobs, Evaluationsdaten)
- `data/Config.cfg` (lokale Settings)

## Empfohlene .gitignore-Strategie

`data/*` ignorieren und nur gewünschte Seed-Dateien explizit erlauben.

Beispiel:

```gitignore
data/*
!data/Default_promt.json
!data/Default_promt-orig.json
!data/Default_promt_.json
```

## Bereits getrackte Dateien entfernen (einmalig)

Wenn sensible Dateien schon getrackt waren:

```bash
git rm --cached data/systems.json data/prompts.json data/prompt_profiles.json
```

Danach committen und pushen.

## Quick Checks vor Push

```bash
git ls-files data/*
git status
```

Nur die gewollten Seed-Dateien sollten unter `data/` getrackt sein.

## Zusätzlicher Sicherheitshinweis zur Meta-Cloud-Freigabe

- Trage eine korrekte öffentliche Basis-URL ein.
- Richte Portweiterleitung nur auf den notwendigen Host ein.
- Nutze bevorzugt Token-Schutz.
- Schließe die Freigabe nach Nutzung wieder.
- Wir übernehmen keine Verantwortung für fehlerhafte Netzwerkfreigaben oder daraus entstehende Sicherheitslücken.

Weitere Hilfe: [FAQ (DE)](FAQ-DE)
