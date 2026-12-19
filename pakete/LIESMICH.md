# Pakete zum Herunterladen

Alles in diesem Ordner wird von `werkzeuge/web_veroeffentlichen.sh` nach
`https://meier09082003-bot.github.io/lerndord/pakete/` kopiert.

- `katalog.json`: Liste aller Pakete (gleiches Format wie `assets/pakete/katalog.json`).
  Pakete ohne `"mitgeliefert": true` lädt die App über „Herunterladen“.
- `<id>_<sprache>.json`: das Paket im Import-Format (`meinelernstadt/v1`), z. B. `schulwissen_de.json`.

Neues Paket veröffentlichen: Datei(en) hierher legen, Eintrag in `katalog.json`
ergänzen (ohne `"bald": true`), dann das Skript ausführen. Kein App-Update nötig.
