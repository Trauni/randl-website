# Patchnotes – DR Website & SEO

Neueste zuerst. Liegt unter `tools/`, damit der Webroot-Sync die Datei nicht löscht.

## Patchnotes 02.12.2026 – DR Website & SEO

- **Messe 2026 abgeschlossen**
  - Startseite: Messe-Sektion, CSS und Lightbox-Script (MESSE-2026-v1) per `tools/aktuelles/deploy.py` zurückgebaut (−310 Zeilen)
  - Kachel und Teaser waren schon per Cron abgelaufen, `/messe/` bleibt stehen
- **Blog**
  - Beitrag umbenannt in „Das war die Hochzeitsmesse Rosenheim 2026“
  - Neuer Abschnitt „Dankeschön“ mit Rückblick und neuen Bildern (Fotobox, Hochzeitstisch Burgunder), Ankündigung bleibt darunter als Archiv
- **Sicherheit/SEO**
  - 27 öffentlich abrufbare `.bak`-Dateien aus dem Webroot ins Backup-Verzeichnis verschoben
- **Sync**
  - Webroot-Sync 92c53ee (12 Dateien, u. a. `index.html`, `news/`, `site-banner.json`, `zelt/`)

**Offen:** #581 in OpenProject schließen, nginx-Sperre für `*.bak*` auf randl.group.

