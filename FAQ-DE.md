# FAQ (DE)

[Deutsch](FAQ-DE) | [English](FAQ-EN)

## Warum sehe ich bei Check Models keine Modelle?

- Base URL/API-Typ pruefen
- Endpoint ist nicht erreichbar oder liefert anderes API-Format
- API-Key fehlt/falsch (falls noetig)

## Warum ist TTFT manchmal leer?

TTFT braucht korrektes Streaming-Verhalten des Endpoints. Bei nicht kompatiblen Streams kann TTFT leer bleiben.

## Haben CPU/GPU/RAM-Felder Einfluss auf Messungen?

Nein. Diese Felder sind nur optionale Metadaten fuer Kontext/Details.

## Soll ich `Default_promt.json` bearbeiten?

Empfehlung: nein, nicht fuer persoenliche Testsammlungen. Lege besser eigene Profile und Prompts in der UI an.

## Welche Testmodi gibt es?

- Einzeltest
- Profilmessung
- Batch-Matrix (mehrere Systeme x mehrere Profile)

## Was kann ich in Analysis filtern?

Nach System, Modell und Prompt. Detailansichten helfen bei der Nachanalyse.

## Was kann ich im Runs-Tab exportieren?

Einzelne, systembezogene oder alle Laufdaten.

## Ist die Live-Visualisierung exakt?

Die Anzeige ist bewusst dynamisch und kann leicht von Endwerten abweichen. Fuer Auswertung gelten die gespeicherten Run-Metriken.

## Wie nutze ich Meta-Auswertung sicher?

- Token-Schutz bevorzugen
- Portweiterleitung nur bewusst einrichten
- Freigabe nach Nutzung schliessen
- Ergebnisqualitaet haengt stark vom Judge-Modell ab
