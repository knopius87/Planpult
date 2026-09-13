# Unterrichts-Cockpit V16

V16 ist ein Neuaufbau mit zwei klaren Einstiegen: **Mein Tag** und **Planen**.

## Kernlogik

- **Mein Tag**: Stundenplan → Unterricht/Orga → Material-Packliste → konkrete Stunde.
- **Planen**: Fächer/Lerngruppen → Reihe → Kompetenzpfad → konkrete Stunde.
- Der **aktuelle Kompetenzstand** ist vom Kalender getrennt und kann jederzeit verschoben werden. Fällt Unterricht aus, bleibt der Stand einfach stehen.
- Ein doppelter Unterrichtsblock wird stundenweise prognostiziert; nach einer nicht geschafften Stunde wird der nächste Slot automatisch mit dem unveränderten tatsächlichen Stand berechnet.
- Der Timer warnt in den letzten 20 % orange und in den letzten 5 % rot.
- Die App ist fachoffen. Fächer und Lerngruppen sind frei anlegbar und farblich markiert.
- Der **Reihen-Check** ist sichtbar in die Planung eingebunden: Kontext exportieren → Auftrag kopieren → ChatGPT → V16-Ergebnis importieren.

## Datenschutz / Speicherung

Die App ist statisch. Unterrichtsdaten liegen lokal im Browser. Für wichtige Daten regelmäßig **Backup** exportieren. Keine personenbezogenen Schülerdaten eintragen.

## GitHub Pages

Inhalt des Ordners in ein Repository laden → Settings → Pages → Deploy from a branch → `main` / `/ (root)`.

## Beispiele

Im Ordner `examples/` liegen drei ältere Cockpit-Reihen, die V16 über **Import** automatisch in das neue Kompetenzpfad-Modell migriert.

Die generische GitHub-Fassung enthält bewusst keinen persönlichen Stundenplan.


## Persönliche Pilotfassung

Diese ZIP-Fassung startet auf einem neuen Browserprofil mit den drei bereits erarbeiteten Reihen und dem übertragenen Stundenplan 2026/27. Sie ist daher für den eigenen Praxistest gedacht und sollte nicht unverändert öffentlich an Kolleg*innen weitergegeben werden. Für die Weitergabe die generische V16-Fassung verwenden.


## App-Icon / Startbildschirm

Dieses Paket enthält das neue App-Icon auf Basis des ausgewählten Motivs **„Kompass und offenes Buch“**.

Enthalten sind:
- `icons/icon-192.png`
- `icons/icon-512.png`
- `icons/icon-512-maskable.png`
- `icons/apple-touch-icon.png`
- `icons/favicon-32.png`
- `icons/favicon-16.png`
- `favicon.ico`
- `manifest.webmanifest`
- `sw.js`

### Für GitHub Pages
1. Alle Dateien dieses Pakets in das Repository kopieren.
2. GitHub Pages aktivieren bzw. neu deployen.
3. Auf dem Smartphone die Seite neu öffnen.
4. Falls ein altes Icon zwischengespeichert ist: alte Verknüpfung löschen und die App erneut **Zum Startbildschirm hinzufügen**.
