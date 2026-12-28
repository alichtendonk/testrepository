# Analyse: Vereins- und Mannschaftsverwaltung

Quelle: `Vereinsverwaltung` (ohne `.txt`-Endung), gefunden unter `/home/albert/Schreibtisch/Vereinsverwaltung` und `/home/albert/test/Vereinsverwaltung`.

## Anforderungen aus der Datei

- Implementierung in Python mit Flask-Frontend und -Backend
- Namensliste mit Funktion: Spieler, Trainer, Betreuer, Verantwortlicher
- Einheiten: Spiel, Training, Sonstige Treffen
- Anwesenheit pro Datum erfassen; bei Abwesenheit Grund: Verhindert oder Krank
- Spielplan im Vorfeld erfassen mit Vermerk: Test, Punkt oder Pokal; ebenfalls Anwesenheitserfassung
- Trainingspläne erstellen mit grafischer Darstellung von Übungen
- Bibliothek mit Trainingsübungen, aus der Übungen in einen Trainingsplan ausgewählt werden; mit Dauer und grafischer Darstellung

## Bewertung

Grundsätzlich umsetzbar. Die Datenmodellierung ist überschaubar:

- Personen (Name, Funktion)
- Einheiten (Datum, Typ: Spiel/Training/Sonstige, ggf. Spielplan-Typ Test/Punkt/Pokal)
- Anwesenheit (Einheit, Person, anwesend ja/nein, Grund bei Abwesenheit)
- Übungen (Name, Dauer, grafische Darstellung, Beschreibung)
- Trainingsplan und Zuordnung von Übungen inkl. Reihenfolge/Dauer

Geeigneter Stack: Flask, SQLite (persistente Speicherung ohne Datenbankserver), Jinja2-Templates, einfaches CSS/JS.

## Offene Punkte / Rückfragen

1. Grafische Darstellung der Übungen: Spielfeld-Skizze mit Spieler-/Ballpositionen (z. B. SVG oder Canvas, interaktiv editierbar) oder Bild-Upload pro Übung?
2. Soll es Benutzerkonten/Rollen geben (z. B. nur Verantwortliche dürfen bearbeiten)?
3. Gewünschte Extra-Funktionen wie Export (PDF/CSV), Kalenderansicht oder Mehrfach-Mannschaften?

## Umgebung

- Python 3.13.5 vorhanden
- Flask ist derzeit nicht installiert (Installation via pip erforderlich)
- Kein Git-Repository, keine GitHub-Zugangsdaten (kein `gh`, kein SSH-Key, kein Token) auf diesem Rechner konfiguriert
