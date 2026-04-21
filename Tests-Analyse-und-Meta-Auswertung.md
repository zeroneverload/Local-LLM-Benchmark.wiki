# Tests, Analyse und Meta-Auswertung

[Deutsch](Tests-Analyse-und-Meta-Auswertung) | [English](Tests-Analysis-and-Meta-Evaluation)

## Tests

Im Tab **Tests** kannst du:

- **Einzeltests** ausführen (mit dem pro System hinterlegten primären Modell)
- **Profilmessungen** ausführen (mehrere Prompts aus einem Profil)
- **Batch-Matrix** ausführen (mehrere Systeme x mehrere Profile/Modelle)
- Läufe live beobachten

Hinweis: Je System wird das gewählte Modell aus der Systemkonfiguration genutzt.

Wichtige Messwerte:

- `walltime_ms`
- `ttft_ms`
- `completion_tokens`
- `total_tokens`
- `completion_tokens_per_sec`

## Analysis (Analyse-Tab)

In **Analysis** kannst du Ergebnisse filtern nach:

- System
- Modell
- Prompt

Zusätzlich gibt es Detaillisten und Vergleichstabellen, um Ausreißer und Muster schnell zu sehen.

## Detailansichten und Nachbearbeitung

In Detailansichten kannst du optionale Infofelder nachpflegen (z. B. ergänzende Kontextdaten) und Datensätze gezielt prüfen.

## Runs (Läufe-Tab)

Im Tab **Runs** kannst du:

- Laufdaten filtern
- einzelne oder mehrere Läufe löschen
- verschiedene Exporte erzeugen (z. B. selektiert / systembezogen / alle)

Damit eignet sich der Runs-Tab als Rohdaten- und Exportbereich für Nachanalysen.

## Live-Dashboard

Das Live-Dashboard zeigt während laufender Tests u. a.:

- aktuellen Task/Modus
- Fortschritt und Status
- laufende Konsolenereignisse
- visuelle Geschwindigkeitsanzeige ("Tokenomat"/"Tempomat")

Wichtig:

- Die visuelle Anzeige ist bewusst dynamisch und eher "just for fun".
- Sie kann leicht von den finalen Messwerten abweichen.
- Verbindlich für Auswertung sind die gespeicherten Testergebnisse in Runs/Analysis.

## Settings (Einstellungen)

Im Einstellungsbereich kannst du unter anderem konfigurieren:

- Sprache (DE/EN)
- Warmup-Verhalten
- Sound-Benachrichtigung
- Anzeigeoptionen (z. B. Default-Profile ausblenden)
- Passwortschutz
- Komplett-Reset (setzt Messdaten + lokale Konfigurationen zurueck, Default-Prompts bleiben erhalten)

## Meta-Auswertung

Im Tab **Meta evaluation**:

### Mini-Tutorial

1. Filter setzen (Zeitraum, Systeme, Modelle, Profile, Prompts, optional only-success)
2. Datensatz erstellen
3. Local Judge wählen (System + Modell)
4. Lokale Auswertung starten
5. Optional: Cloud-Freigabe öffnen und Links extern auswerten lassen

### Local Judge

- Läuft komplett lokal in deinem Setup
- Ergebnisqualität hängt stark vom Judge-Modell ab
- Sehr kleine/schwache Modelle liefern oft unpräzisere Bewertungsurteile

### Cloud-Freigabe

- Kann mit oder ohne Token-Schutz freigegeben werden
- Liefert strukturierte Endpunkte (`bundle`, `summary`, `rows`, `schema`)
- Für Router/Firewall muss Portweiterleitung auf den Host korrekt eingerichtet sein

### Sicherheits- und Haftungshinweis

- Portfreigaben nur bewusst und zeitlich begrenzt verwenden
- Token-Schutz bevorzugen
- Eigene öffentliche Basis-URL korrekt setzen
- Für Infrastruktur- und Netzwerksicherheit ist der Betreiber selbst verantwortlich

Public Endpunkte pro Meta-Job:

- `bundle.json`
- `summary`
- `rows`
- `schema`

## Wichtiger Hinweis

Meta-Auswertung ist experimentell: Ergebnisqualität hängt stark vom gewählten Evaluator-Modell ab.

Feedback zu Ergebnissen ist ausdrücklich willkommen, um Prompts und Bewertungslogik weiter zu verbessern.

Weitere Hilfe: [FAQ (DE)](FAQ-DE)
