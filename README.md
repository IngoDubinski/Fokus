# Fokus – Dyntick Pages

Eine eigenständige, statische Lernoberfläche nach der verfügbaren Dyntick-Funktionsbeschreibung.

## Direkt starten

Die Anwendung läuft als GitHub Pages Website. Es sind weder Docker noch ein Server, ein Build-Schritt oder externe JavaScript-Bibliotheken erforderlich.

## Funktionen

- Pomodoro-Timer mit Fokus-, Kurzpausen- und Langpausenmodus
- Einstellbare Zeitlängen und akustisches Signal
- Lernzyklus nach vier Fokus-Einheiten
- Tagesziel, Fokuszeit, Sitzungszähler und Lernserie
- Aktivitätskalender im GitHub-Stil, Monatsübersicht und Verlauf
- Prüfungsplanung mit Termin, Countdown und Credits/Gewichtung
- Semester- bzw. Lernzeitraum
- Dunkles, helles und systemabhängiges Farbschema
- Tastatursteuerung: Leertaste = Start/Pause, R = zurücksetzen, 1–3 = Bereiche
- JSON-Backup und -Wiederherstellung sowie CSV-Export des Verlaufs

## Speicherung und Datenschutz

Alle Daten werden lokal im Browser über `localStorage` gespeichert. Es wird kein Konto benötigt und es werden keine Daten an einen Server übertragen.

**Wichtig:** Die GitHub-Pages-Ausgabe synchronisiert Daten nicht zwischen Geräten. Für einen Gerätewechsel kann unter „Einstellungen“ ein JSON-Backup exportiert und auf dem anderen Gerät wieder importiert werden. Browserdaten können beim Löschen der Website-Daten verloren gehen – daher gelegentlich ein Backup herunterladen.

## Technischer Aufbau

Die komplette Anwendung liegt in `index.html` und verwendet HTML, CSS und JavaScript ohne externe Abhängigkeiten. Dadurch kann GitHub Pages sie direkt aus dem Repository-Stammverzeichnis ausliefern.

## Hinweis zum Funktionsumfang

Dies ist ein kompakter, eigenständiger Pages-Nachbau auf Basis der verfügbaren Projektbeschreibung. Serverfunktionen des ursprünglichen Dyntick-Projekts – insbesondere SQLite-Persistenz und Netzwerk-Synchronisierung – sind nicht Bestandteil dieser statischen Version.
