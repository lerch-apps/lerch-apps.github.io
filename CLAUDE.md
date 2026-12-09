# Lerch Apps – Hinweise für Claude

Sammlung der Web-Apps von Thomas Lerch. Immer auf Deutsch antworten, Anrede Du.

## Wo die Apps liegen
- **Startseite:** https://lerch-apps.github.io (GitHub Pages, Organisation `lerch-apps`, Branch `main`, ca. 1–2 Min. nach jedem Push online). Datei `index.html` listet alle Apps.
- Jede App liegt in einem **eigenen Unterordner** (z. B. `chaoten-cash/`) und bekommt auf der Startseite eine Karte.
- Neue App: Unterordner anlegen, `manifest.json` + `icon-180/192/512.png`, Karte in `index.html` ergänzen.

## Apps
### Chaoten Cash (`chaoten-cash/`)
- Rechnungen der Freundesgruppe scannen (KI), Positionen aufteilen, Zahlungen rot/grün, Archiv. Live: https://lerch-apps.github.io/chaoten-cash/
- Ganze App in `chaoten-cash/index.html`. Ohne Eintrag in `CONFIG` (Supabase-URL/Key) läuft sie im Demo-Modus (Daten nur im Browser); `?demo` erzwingt die Demo.
- Datenbank: eigenes Supabase-Projekt. SQL, KI-Scan-Funktion (Edge Function `scan`, Anthropic-API) und Anleitung liegen in Thomas' Ordner „KI Claude Anthropixs/Rechnungen Freunde“, nicht im Repo.
- Thomas = Administrator. Login: Name wählen + PIN; erster Login mit Startcode, dann eigene PIN + IBAN.

## Arbeitsweise und Regeln
- Mobile first (Handy), Design hell mit Gold, schmale feine Linien, Cormorant Garamond + Inter.
- Lokal mit Playwright testen (390 px), dann committen und auf `main` pushen. Zum Anschauen die Live-Adresse im eingebauten Browser öffnen.
- Das Repository ist öffentlich: **niemals IBANs, PINs, Startcodes, Passwörter, E-Mail-Adressen oder Belegfotos** ins Repo schreiben.

- Chaoten Cash aktualisiert sich am Handy selbst: Bei jeder Änderung in `chaoten-cash/index.html` die Zeile `const BUILD="…"` auf einen neuen Wert setzen (z. B. `b-JJJJMMTT-HHMMSS`), sonst sehen installierte Apps die neue Version erst nach bis zu 10 Minuten.
- Admin-Dokumentation (Zugänge, Abläufe) liegt in Supabase in der Tabelle `cc_docs`, nicht im Repo. Bei Änderungen an Supabase/Console/GitHub dort mitpflegen.
