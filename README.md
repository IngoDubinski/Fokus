# Fokus

**Fokus** hilft dir, konzentriert an deiner Arbeit zu bleiben, Aufgaben voranzubringen und Projekte im Blick zu behalten.

## Funktionen

- Pomodoro-Timer mit Fokus-, Kurzpausen- und Langpausenmodus
- Einstellbare Zeitlängen und akustisches Signal
- Fokusblöcke mit automatischem Wechsel zur Pause
- Tagesziel, Fokuszeit, abgeschlossene Fokusblöcke und aktuelle Serie
- Aktivitätskalender, Wochen- und Monatsübersicht
- Verlauf der abgeschlossenen Fokusblöcke
- Projekt- und Aufgabenliste mit Fälligkeit und Priorität
- Erledigte Aufgaben und frei definierbare Arbeitszeiträume
- Dunkles, helles und systemabhängiges Farbschema
- Tastatursteuerung: Leertaste = Start/Pause, R = zurücksetzen, 1–3 = Bereiche
- JSON-Backup und -Wiederherstellung sowie CSV-Export des Fokusverlaufs

## Direkt starten

Die Anwendung läuft als statische GitHub-Pages-Website. Es sind weder Docker noch ein Server, ein Build-Schritt oder externe JavaScript-Bibliotheken erforderlich.

## Speicherung und Datenschutz

Alle Daten werden ausschließlich lokal in diesem Browser über `localStorage` gespeichert. Es wird kein Konto benötigt und es werden keine Daten an einen Server übertragen.

**Wichtig:** Die GitHub-Pages-Version synchronisiert Daten nicht zwischen Geräten. Für einen Gerätewechsel kann unter „Einstellungen“ ein JSON-Backup exportiert und auf dem anderen Gerät importiert werden. Browserdaten können beim Löschen der Website-Daten verloren gehen – daher gelegentlich ein Backup herunterladen.

## Technischer Aufbau

Die komplette Anwendung liegt in `index.html` und verwendet HTML, CSS und JavaScript ohne externe Abhängigkeiten. GitHub Pages kann sie direkt aus dem Repository-Stammverzeichnis ausliefern.

## Hinweis

Fokus ist ein schlanker Arbeitsbereich für konzentrierte Zeit und Projektfortschritt. Die Einträge unter „Projekte“ sind Aufgaben mit Termin und Priorität; umfangreiche Projektverwaltung, Teamfunktionen und geräteübergreifende Synchronisierung sind in dieser Pages-Version nicht enthalten.
