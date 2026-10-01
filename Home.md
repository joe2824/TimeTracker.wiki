# TimeTracker

Zeiterfassung für Projektzeiten mit Monatsbericht per E-Mail.

Diese Seiten sind das Nachschlagewerk. Für Einstieg, Download und Entwicklungsbefehle
siehe die [README im Repo](https://github.com/joe2824/TimeTracker#readme).

## Seiten

| Seite | Inhalt |
|---|---|
| [Arbeitszeit-Check](Arbeitszeit-Check) | § 3 ArbZG, 24-Wochen-Prognose, Umkehrpunkt, Warnstufen, Grenzen |
| [Pausen und Regeln](Pausen-und-Regeln) | Automatischer Pausenabzug (4 h / 6 h), Abwesenheitsregeln |
| [Zeitwächter-Abgleich](Zeitwaechter-Abgleich) | LOGA-Report einlesen, Nachträge planen, Sonderfälle |
| [Vorgesetzten-Modus](Vorgesetzten-Modus) | Teams anlegen, per Link einladen, Abgabe der Monatsberichte sehen |
| [Server betreiben](Server-betreiben) | Container, Umgebungsvariablen, Signatur prüfen, DEFAULT_SERVER |
| [Releases](Releases) | Release-Skript, stabiler Kanal und Beta-Kanal |
| [Datenablage](Datenablage) | Welche Datei wo liegt, Jahre löschen |

## Wo was liegt

| Ort | Inhalt |
|---|---|
| `src/lib/` | Oberfläche und Logik, Svelte 5 Runes |
| `src-tauri/` | Rust: Tray, Idle-Query, Outlook COM, Plugins |
| `server/` | Sync-Server, SvelteKit adapter-node + SQLite |
| `.github/workflows/` | CI, Release (Windows), Docker (Server-Abbild) |
