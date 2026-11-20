# Aufbau von note-cli

note-cli ist ein einzelnes Bash-Skript (`note`). Es speichert Notizen als Textdateien im aktuellen Arbeitsverzeichnis.

## Dateien im Repository

| Datei | Zweck |
|---|---|
| `note` | das Programm (Bash-Skript) |
| `README.md` | Beschreibung und Verwendung |
| `.gitignore` | hält `.notes/` und `.DS_Store` aus Git heraus |

## Zweige

| Zweig | Inhalt |
|---|---|
| `main` | Bash-Version für macOS und Linux |
| `mac-linux` | Bash-Version mit Tests und GitHub Actions |
| `windows-support` | Bash- und Windows-Version (PowerShell) |
| `windows` | nur Windows-Version |
| `gh-pages` | Landingpage für GitHub Pages |

## Aufbau des Skripts

| Teil | Aufgabe |
|---|---|
| `NOTES_DIR=".notes/db"` | Speicherort der Notizen |
| `usage()` | Hilfetext ausgeben, Exitcode 1 |
| `hash_content()` | SHA-256-Hash des Textes berechnen (`shasum -a 256`) |
| `cmd_add()`, `cmd_list()`, `cmd_delete()` | die drei Befehle |
| `main()` | liest das erste Argument und ruft den passenden Befehl auf |

## So liegen die Daten

```
.notes/
└── db/
    └── <hash>    ← Inhalt der Notiz, ohne Titel, ohne Endung
```

- Der Dateiname ist der SHA-256-Hash des Inhalts: gleicher Text, gleiche Datei.
- `.notes/` steht in der `.gitignore`: Notizen bleiben lokal und kommen nie ins Repository.

## Ablauf der Befehle

| Befehl | Ablauf |
|---|---|
| `note add <text>` | Hash des Textes berechnen → Datei `.notes/db/<hash>` schreiben → Hash ausgeben |
| `note list` | für jede Datei in `.notes/db/` eine Zeile: Hash, Tabulator, Inhalt |
| `note delete <hash>` | Datei `.notes/db/<hash>` löschen; gibt es sie nicht: Fehlermeldung, Exitcode 1 |