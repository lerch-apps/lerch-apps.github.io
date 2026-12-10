# Lerch Apps – Hinweise für Claude

Sammlung der Web-Apps von Thomas Lerch. Immer auf Deutsch antworten, Anrede Du.

## Wo die Apps liegen
- **Startseite:** https://lerch-apps.github.io (GitHub Pages, Organisation `lerch-apps`, Branch `main`, ca. 1–2 Min. nach jedem Push online). Datei `index.html` listet alle Apps.
- Jede App liegt in einem **eigenen Unterordner** (z. B. `chaoten-cash/`) und bekommt auf der Startseite eine Karte.
- Neue App: Unterordner anlegen, `manifest.json` + `icon-180/192/512.png`, Karte in `index.html` ergänzen.

## Startseite als App
- Die Startseite selbst ist installierbar („Lerch Apps“): `manifest.json` im Hauptordner, Symbole `icon-180/192/512.png`, `apple-touch-icon.png`, `favicon.png`.
- **Logo (gewählt 10.12.2026, Vorschlag 10):** zweizeilig, Playfair Display 800 kursiv – „Lerch“ in Goldverlauf, „Apps“ in hellblauer Neonschrift (#29E6F0, Kern #E9FDFF) – auf Anthrazit-Verlauf mit feinem Goldrahmen. Schriftzug als `logo.png`, App-Symbol in `icon-*.png`. Vorschläge: Claude-Artifact „Lerch Apps – 25 Logo-Vorschläge“ (https://claude.ai/artifact/CtYpcr6J53gywRrHjEJRw9).
- **Startseite im Logo-Design:** dunkler Anthrazit-Verlauf, Logo oben, Gruppentitel in Gold, Karten dunkel mit feinem Goldrand, Titel Playfair kursiv in Gold, Pfeile in Neon-Cyan. (Die einzelnen Apps wie Chaoten Cash bleiben hell mit Gold.)
- Gruppen auf der Startseite: **Hotel Vienna** und **Privat**.
- **Hotel Vienna** verlinkt auf Claude-Artifacts (laufen auf claude.ai, brauchen Thomas' Claude-Anmeldung; Links sind privat, enthalten aber keine Daten):
  - Hotel Vienna Finanz → https://claude.ai/artifact/HSiBMqAjiwTuUvUbfe9JJz (Symbol `icons/hv-finanz.png`, rotes Logo mit Bordeaux-Verlauf)
  - Hotel Vienna – Umsatz & Auslastung → https://claude.ai/artifact/NfRH85SZFnQLztg5gG8shU (Symbol `icons/hv-umsatz.png`, schwarzes Logo mit Gold)
  - Hotel Vienna Intern (Haus-App fürs Team) → https://claude.ai/artifact/Jdnxkt5qkpF6vcv8JSFLf9 (Symbol `icons/hv-intern.png`, Gold-Logo auf Anthrazit-Grau-Verlauf)
- Weitere Dashboards als Karte mit `target="_blank"` ergänzen; Symbol nach `icons/`.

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
